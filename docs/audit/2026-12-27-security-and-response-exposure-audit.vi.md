# Báo cáo Đánh giá Bảo mật & Rò rỉ Dữ liệu Response Body — Vietnam Job Platform (`pbl6`)

> [!IMPORTANT]
> **Ngôn ngữ / Language:** Bản Tiếng Việt · Xem thêm bản Tiếng Anh đồng bộ tại [security_audit_report_en.md](file:///C:/Users/ASUS-PRO/.gemini/antigravity/brain/04c8cafc-cabe-47bb-8a43-8b0cd884e01c/security_audit_report_en.md) (`job-platform-docs/docs/audit/2026-12-27-security-and-response-exposure-audit.en.md`).
>
> Đây là **báo cáo đánh giá bảo mật tĩnh theo hướng phòng thủ (Defensive Static Security Review)** thực hiện trực tiếp trên mã nguồn `origin/main` mới nhất của toàn bộ 14 repository tại `d:\dut-pbl6-2026` ngày `2026-12-27`. Không tạo GitHub Issue và không chỉnh sửa mã nguồn dịch vụ.

---

## 1. Tổng quan & Phạm vi Kiểm tra

### 1.1 Trạng thái đồng bộ mã nguồn
- **12 repository sạch trên `main` (đã `git pull --ff-only origin main`):**
  `job-platform-ai-svc` (`1b12d7d`), `job-platform-app-svc` (`3276ab0`), `job-platform-auth-svc` (`de03c25`), `job-platform-crawler` (`6a83be2`), `job-platform-docs` (`d2d2e2f`), `job-platform-gateway` (`e9f221d`), `job-platform-job-svc` (`3bbb255`), `job-platform-notif-svc` (`0dbf897`), `job-platform-profile-svc` (`c8250f2`), `job-platform-search-svc` (`de5f203`), `job-platform-shared` (`dfc9052`), `job-platform-web` (`6cd0619`).
- **2 repository đang ở nhánh phụ và có thay đổi cục bộ (được giữ nguyên working tree; kiểm chứng trực tiếp qua `git fetch origin main` + `git show origin/main:...`):**
  - `job-platform-infra` (nhánh cục bộ `fix/dev-internal-tokens` tại `0fd15a6`; kiểm chứng `origin/main` tại `4babcb4`).
  - `job-platform-mobile` (nhánh cục bộ `fix/block-admin-login-and-application-flow` tại `1a5358c`; kiểm chứng `origin/main` tại `a6bcefd`).

### 1.2 Các hạng mục cũ ĐÃ ĐƯỢC KHẮC PHỤC trên `origin/main` (5 hạng mục)

| # | Hạng mục đã cảnh báo trước đó | Kết quả kiểm chứng trên `origin/main` |
|---:|:---|:---|
| 1 | `sync-env.sh` phát tán toàn bộ secret sang cả 14 repo | `job-platform-infra` (`origin/main:scripts/dev/sync-env.sh`) đã phát biến theo từng repo (chỉ `auth-svc` nhận `Jwt__SigningKeyPem`), bỏ Infisical, lưu sao lưu vào `envs/backup/` (gitignored) và từ chối phân phối môi trường `prod`. |
| 2 | `/health` lộ URL nội bộ và thiếu cache | [Program.cs](file:///d:/dut-pbl6-2026/job-platform-gateway/src/Gateway.Api/Program.cs#L307-L341): `/health` chỉ trả trạng thái tổng quan; `/api/health` yêu cầu `RequireAuthorization("Admin")` và bỏ địa chỉ URL upstream; cả hai dùng chung bộ đệm qua `UpstreamHealth`. |
| 3 | Web SPA lưu JWT dài hạn trong `localStorage` | [api.ts](file:///d:/dut-pbl6-2026/job-platform-web/src/lib/api.ts#L16-L31), [AuthCookies.cs](file:///d:/dut-pbl6-2026/job-platform-auth-svc/src/Auth.Api/Security/AuthCookies.cs#L19-L77) và [AccessTokenCookie.cs](file:///d:/dut-pbl6-2026/job-platform-gateway/src/Gateway.Api/Auth/AccessTokenCookie.cs#L1-L26): đã chuyển sang cookie `HttpOnly; Secure; SameSite=Strict` (`__Host-jp_at` / `__Secure-jp_rt`) kèm header chống CSRF `X-Auth-Transport: cookie`; `localStorage` chỉ giữ cờ phiên không chứa secret (`jp.session`, `jp.session.gen`). |
| 4 | `notif-svc` thiếu xác thực JWT, chạy quyền `root`, CI của `infra` chạy `curl \| bash` | [Program.cs](file:///d:/dut-pbl6-2026/job-platform-notif-svc/src/Notif.Api/Program.cs#L58-L70) & dòng 162–164 đã xác thực RS256 JWT qua JWKS và giới hạn `GatewayIdentityMiddleware` sau `UseDevAuthIfEnabled()`; [Dockerfile](file:///d:/dut-pbl6-2026/job-platform-notif-svc/Dockerfile#L15-L20) đã chuyển sang `USER app`; `job-platform-infra` (`origin/main:.github/workflows/ci.yml`) đã bỏ `curl \| bash` và đặt `permissions: contents: read`. |
| 5 | Thiếu `ForwardedHeaders__KnownNetworks` trên `gateway` | `job-platform-infra` (`origin/main:docker-compose.prod.yml` dòng 500) đã cấu hình `ForwardedHeaders__KnownNetworks: ${TRUSTED_PROXIES:-172.16.0.0/12}` cho `gateway`. |

### 1.3 Tổng hợp các phát hiện còn mở

| Nhóm phát hiện | High | Medium | Low–Medium | Low | Tổng |
|:---|---:|---:|---:|---:|---:|
| Response Body mã hóa / encode / serialize (`RB-1`–`RB-5`) | 0 | 3 | 2 | 0 | **5** |
| Hạ tầng, Xác thực, Phân quyền & Sẵn sàng (`SEC-1`–`SEC-15`) | 4 | 8 | 0 | 3 | **15** |
| **Tổng cộng đang mở** | **4** | **11** | **2** | **3** | **20** |

---

## 2. Kiểm tra Response Body được Mã hóa, Encode & Serialize (Phân tích Rò rỉ Dữ liệu)

### 2.1 Các chốt kiểm soát đã xác minh an toàn
- **Mã hóa trường nhạy cảm `AES-256-GCM` tại `profile-svc`:** [AesGcmEncryptionService.cs](file:///d:/dut-pbl6-2026/job-platform-profile-svc/src/Profile.Infrastructure/Services/AesGcmEncryptionService.cs#L9-L176) lưu `Phone`, `Address`, `DateOfBirth` dưới định dạng có phiên bản `Base64(KeyId[1] + Nonce[12] + Tag[16] + Ciphertext[N])` với nonce ngẫu nhiên 12 byte cho mỗi lần ghi và hỗ trợ xoay khóa (`PROFILE_ENCRYPTION_KEYS_RETIRED`). Bản mã, nonce, tag hay khóa gốc không bao giờ được xuất ra response API. `GET /api/profiles/{userId}` trả về `PublicProfileDto` không chứa PII; `GET /api/profiles/me` và `/api/cv*` chỉ giải mã cho đúng chủ sở hữu đã xác thực ([ProfileEndpoints.cs](file:///d:/dut-pbl6-2026/job-platform-profile-svc/src/Profile.Api/Endpoints/ProfileEndpoints.cs#L100-L216), [CvEndpoints.cs](file:///d:/dut-pbl6-2026/job-platform-profile-svc/src/Profile.Api/Endpoints/CvEndpoints.cs#L506-L556)).
- **Loại bỏ Token khỏi JSON body ở chế độ Cookie:** Trong [AuthCookies.cs](file:///d:/dut-pbl6-2026/job-platform-auth-svc/src/Auth.Api/Security/AuthCookies.cs#L49-L57), khi có header `X-Auth-Transport: cookie`, response JSON đặt rõ `AccessToken = null, RefreshToken = null` và cấp token qua cookie `HttpOnly; Secure; SameSite=Strict`. Client di động không gửi header này vẫn nhận token qua TLS.
- **Lọc trường nội bộ ở `search-svc` và `job-svc`:** [ElasticsearchService.cs](file:///d:/dut-pbl6-2026/job-platform-search-svc/src/Search.Infrastructure/Services/ElasticsearchService.cs#L385-L386) loại trường vector `embedding` bằng `SourceFilter`; [JobResponseDto.cs](file:///d:/dut-pbl6-2026/job-platform-search-svc/src/Search.Api/DTOs/JobResponseDto.cs#L5-L32), `CompanyDetailDto.cs`, `CompanyMineDto.cs` và `PublicJobSummaryDto.cs` ẩn hoàn toàn `recruiterId` và `Company.CreatedBy`.
- **Tách DTO Ứng viên vs. Nhà tuyển dụng ở `app-svc`:** [ApplicationEndpoints.cs](file:///d:/dut-pbl6-2026/job-platform-app-svc/src/App.Api/Endpoints/ApplicationEndpoints.cs#L366-L407) tách riêng `ApplicantApplicationDetailDto` và `RecruiterApplicationDetailDto` (ẩn `RecruiterNotes` và `ScoringJob` khỏi ứng viên ngay cả khi người đó cũng có quyền `Recruiter`). [InterviewFeedbackEndpoints.cs](file:///d:/dut-pbl6-2026/job-platform-app-svc/src/App.Api/Endpoints/InterviewFeedbackEndpoints.cs#L106-L108) chặn `interview.ApplicantId == userId` để nhà tuyển dụng ứng tuyển không thể đọc phiếu chấm điểm của chính mình.

### 2.2 Các phát hiện rò rỉ tiềm ẩn trong Response Body & Payload Encode (`RB-1`–`RB-5`)

#### `[Medium]` `RB-1` — JWT `consent_token` chỉ ký không mã hóa, cho phép replay & nén HTTP trên `/oauth/*`
- **Repository / Tệp:**
  - `job-platform-auth-svc`: [OAuthConsentTokenService.cs](file:///d:/dut-pbl6-2026/job-platform-auth-svc/src/Auth.Api/OAuth/OAuthConsentTokenService.cs#L11-L40), [OAuthEndpoints.cs](file:///d:/dut-pbl6-2026/job-platform-auth-svc/src/Auth.Api/Endpoints/OAuthEndpoints.cs#L138-L228)
  - `job-platform-infra`: `origin/main:docker/caddy/Caddyfile` (dòng 22–48)
- **Phân tích rủi ro:**
  1. `OAuthConsentTokenService.Create` đóng gói `{ UserId, ClientId, RedirectUri, Scopes, State, CodeChallenge, Resource, IssuedAt }` dưới dạng **JSON encode Base64URL không mã hóa** bên trong JWT ký RS256 (`consent_token`) nhúng trực tiếp vào form HTML trang consent. Bất kỳ proxy trung gian, extension trình duyệt hoặc log nào ghi lại body form đều có thể giải mã để đọc `UserId` nội bộ và tham số PKCE.
  2. Dù token có sinh claim `jti` (dòng 34), endpoint `POST /oauth/authorize/decision` **chưa đánh dấu tiêu thụ `jti`**. Cùng một `consent_token` có thể được **dùng lại (replay) trong vòng 5 phút** — ngay cả sau khi người dùng đã nhấn **Từ chối (Deny)** (`decision != "allow"`).
  3. Quy tắc `@compressible not path /mcp*` trong `Caddyfile` bật nén `zstd`/`gzip` cho cả các phản hồi HTML `/oauth/*` chứa đồng thời tham số query phản chiếu từ người dùng và `consent_token` nhạy cảm, làm tăng rủi ro tấn công kênh kề qua nén HTTP (mẫu BREACH).
- **Khắc phục:**
  1. Ghi nhận và tiêu thụ nguyên tử `jti` dùng một lần trên Redis/PostgreSQL (TTL 5 phút) ngay khi nhận `POST /oauth/authorize/decision` (cả nhánh `allow` lẫn `deny`).
  2. Thay payload JSON phía client bằng mã tham chiếu ngẫu nhiên (opaque handle) lưu ở server (hoặc mã hóa JWE) để không đưa `UserId` và dữ liệu PKCE ra HTML.
  3. Loại `/oauth/*` khỏi nén HTTP trong `Caddyfile`: `@compressible not path /mcp* /oauth/*`.

#### `[Medium]` `RB-2` — Response luồng email lộ toàn bộ địa chỉ email nội bộ của đội tuyển dụng & nội dung email đã hết hạn
- **Repository / Tệp:** `job-platform-notif-svc` — [EmailInboxEndpoint.cs](file:///d:/dut-pbl6-2026/job-platform-notif-svc/src/Notif.Api/Endpoints/EmailInboxEndpoint.cs#L82-L105), dòng 125–156, dòng 175–181
- **Phân tích rủi ro:**
  1. `ListThreads` và `GetThread` trả thẳng `FromAddress`, `ToAddress`, `ToAddresses` cho mọi người tham gia luồng, bao gồm **ứng viên**. Khi nhiều nhà tuyển dụng trong hiring team được thêm vào luồng (`OutboundEmailQueue.cs` dòng 144–150), ứng viên nhìn thấy toàn bộ email công việc riêng tư của từng thành viên nội bộ, làm vô hiệu hóa ranh giới alias `<thread>@EMAIL_REPLY_DOMAIN`.
  2. Khác với `DownloadAttachment` (có lọc `candidate.Message.BodyExpiresAtUtc > now` ở dòng 180), `ListThreads` và `GetThread` trả nguyên `message.Body` mà không kiểm tra `BodyExpiresAtUtc`. Nội dung email đã quá hạn vẫn đọc được qua API cho tới khi `EmailRetentionWorker` chạy dọn dẹp.
- **Khắc phục:**
  1. Với caller là ứng viên, ẩn/che địa chỉ email cá nhân của từng nhà tuyển dụng sau tên công ty hoặc `thread.ReplyAlias`.
  2. Kiểm tra thời hạn lưu trữ ngay lúc đọc ở cả `ListThreads` và `GetThread`: `message.BodyExpiresAtUtc <= now ? "[redacted]" : message.Body`.

#### `[Medium]` `RB-3` — `InterviewDto` dùng chung làm lộ thông tin nội bộ của nhà tuyển dụng & trạng thái gửi thư cho ứng viên
- **Repository / Tệp:** `job-platform-app-svc` — [EngagementDtos.cs](file:///d:/dut-pbl6-2026/job-platform-app-svc/src/App.Core/DTOs/EngagementDtos.cs#L37-L60), dòng 88–114; [EngagementEndpoints.cs](file:///d:/dut-pbl6-2026/job-platform-app-svc/src/App.Api/Endpoints/EngagementEndpoints.cs#L325-L346)
- **Phân tích rủi ro:**
  Khác với `ApplicationEndpoints` (đã tách DTO riêng cho ứng viên/nhà tuyển dụng), `GET /api/interviews` và `GET /api/interviews/{id}` trả cùng một `InterviewDto` cho cả hai vai trò. Ứng viên nhận được `RecruiterId` (GUID nội bộ dùng tra cứu được `GET /api/profiles/{userId}`), email trực tiếp `RecruiterEmail`, trạng thái kỹ thuật gửi thư (`InviteFailed`, `InviteSentAt`) và trường `Notes`.
- **Khắc phục:**
  Tách thành `CandidateInterviewDto` (bỏ `RecruiterId`, `RecruiterEmail`, `InviteFailed`, `InviteSentAt`, và tách hướng dẫn cho ứng viên khỏi ghi chú nội bộ) và `RecruiterInterviewDto`. Cân nhắc dùng `ReplyAlias` làm `ORGANIZER` trong tệp `.ics` gửi ứng viên nếu phù hợp.

#### `[Low–Medium]` `RB-4` — `StatusHistoryDto` lộ GUID `ChangedBy` của Recruiter/Admin cho ứng viên
- **Repository / Tệp:** `job-platform-app-svc` — [ApplicationEndpoints.cs](file:///d:/dut-pbl6-2026/job-platform-app-svc/src/App.Api/Endpoints/ApplicationEndpoints.cs#L352-L384), dòng 446–457
- **Phân tích rủi ro:**
  Cả `GetApplicationById` (nhánh ứng viên) và `GetApplicationHistory` đều serialize nguyên GUID `h.ChangedBy` của nhà tuyển dụng hoặc quản trị viên cùng `h.Note`. Khi kết hợp với route `GET /api/profiles/{userId}` trên Gateway chưa ràng buộc `AuthorizationPolicy`, ứng viên có thể dò ra danh tính người xét duyệt/kiểm duyệt nội bộ.
- **Khắc phục:**
  Trong response dành cho ứng viên, thay `ChangedBy` bằng nhãn vai trò ẩn danh (`"Recruiter"`, `"Admin"`, `"System"`, hoặc `"You"`) và tách riêng ghi chú kiểm toán nội bộ khỏi ghi chú hiển thị cho ứng viên.

#### `[Low–Medium]` `RB-5` — Che PII chưa triệt để trên trường `cv_excerpt` của response chấm điểm CV & dữ liệu lưu trữ
- **Repository / Tệp:**
  - `job-platform-ai-svc`: [scorer.py](file:///d:/dut-pbl6-2026/job-platform-ai-svc/app/scoring/scorer.py#L99-L100), dòng 179; [normalize.py](file:///d:/dut-pbl6-2026/job-platform-ai-svc/app/nlp/normalize.py#L25-L30)
  - `job-platform-app-svc`: [ApplicationEndpoints.cs](file:///d:/dut-pbl6-2026/job-platform-app-svc/src/App.Api/Endpoints/ApplicationEndpoints.cs#L386-L406) (`ParseDetail(app.ScoringJob?.ScoreDetail)`)
- **Phân tích rủi ro:**
  `normalize.redact()` chỉ lọc theo regex cho email, URL và số điện thoại định dạng cơ bản. Các thông tin cá nhân khác trong đoạn trích CV (địa chỉ nhà, ngày sinh, số giấy tờ, họ tên hoặc SĐT định dạng đặc biệt) vẫn có thể lọt vào `breakdown.semantic.top_matches[].cv_excerpt`, được cache trong Redis (24 giờ / 30 ngày) và lưu bền vững trong cột PostgreSQL `scoring_jobs.ScoreDetail`.
- **Khắc phục:**
  Ưu tiên trả nhãn kỹ năng / tên mục khớp thay vì trích đoạn văn bản CV thô trong `top_matches`. Nếu cần giữ đoạn trích để giải thích điểm, hãy mở rộng bộ quy tắc che PII và đồng bộ thời hạn xóa cho `scoring_jobs.ScoreDetail` theo `COMP-01`.

---

## 3. Các phát hiện Hạ tầng, Xác thực, Phân quyền & Sẵn sàng (`SEC-1`–`SEC-15`)

### 3.1 Proxy, Edge & Độ bền Hạ tầng (`job-platform-infra`)

1. **`[High]` `SEC-1` — Thiếu `header_up X-Forwarded-For {client_ip}` trong Caddyfile (Cloudflare Proxy) & Azure NSG mở rộng cổng `80/443`**
   - **Vị trí:** `origin/main:docker/caddy/Caddyfile` (dòng 8–45), `origin/main:terraform/main.tf` (dòng 52–75).
   - **Chi tiết:** `Caddyfile` đã đặt `trusted_proxies` cho Cloudflare và `client_ip_headers CF-Connecting-IP`, nhưng chưa ghi đè `header_up X-Forwarded-For {client_ip}` khi proxy vào `gateway:5000`. Caddy nối IP của Cloudflare edge vào cuối chuỗi, khiến `gateway` (`ForwardLimit = 1`) và `auth-svc` gom Rate Limit theo IP Cloudflare PoP thay vì IP khách thật. Ngoài ra, Terraform NSG vẫn đặt `source_address_prefix = "*"` cho TCP `80` và `443`, cho phép truy cập trực tiếp origin bỏ qua Cloudflare.
   - **Khắc phục:** Thêm `header_up X-Forwarded-For {client_ip}` trong các block `reverse_proxy gateway:5000`, ghim subnet tĩnh cho mạng Docker `backend` thay vì tin `172.16.0.0/12`, và giới hạn NSG inbound `443` (và `80` nếu phù hợp ACME) về dải IP Cloudflare.

2. **`[High]` `SEC-2` — Container Redis dùng chung (`256 MB`) thiếu `--maxmemory` và chính sách eviction**
   - **Vị trí:** `origin/main:docker-compose.prod.yml` (dòng 74–90).
   - **Chi tiết:** Một instance Redis duy nhất gánh cả dữ liệu thu hồi token, bộ đếm Rate Limit Gateway/Auth, cache tìm kiếm và dữ liệu điểm/phiên AI với `--appendonly yes` cùng trần container `256m`, nhưng chưa có `--maxmemory` / `--maxmemory-policy`. Đầy bộ nhớ dễ gây OOM-Kill hoặc lỗi ghi ảnh hưởng trực tiếp tới xác thực và rate limit.
   - **Khắc phục:** Đặt `--maxmemory 192mb --maxmemory-policy volatile-lru` (và nên tách dữ liệu bảo mật như `revoked-after:*` khỏi cache tìm kiếm có thể bị đẩy).

3. **`[Medium]` `SEC-3` — Thiếu cơ chế sao lưu off-box tự động và kiểm diễn tập phục hồi cho các volume dữ liệu**
   - **Vị trí:** `origin/main:docker-compose.prod.yml` (`pg_data`, `cv_data`, `email_data`), `scripts/deploy/`.
   - **Chi tiết:** Toàn bộ dữ liệu bền vững nằm trên 1 VM duy nhất mà chưa có lịch sao lưu mã hóa ra ngoài VM hay script restore đã diễn tập.
   - **Khắc phục:** Bổ sung tác vụ định kỳ chạy `pg_dump` + nén mã hóa `/data/cv` và `/app/data/email-attachments` đẩy lên object storage ngoài VM và kiểm thử phục hồi định kỳ.

### 3.2 Xác thực, Phân quyền & Ranh giới Tin cậy Nội bộ

4. **`[Medium]` `SEC-4` — Đăng xuất phiên đơn lẻ không thu hồi Access Token; Đặt lại mật khẩu không hủy các token reset còn hạn khác**
   - **Repository / Tệp:** `job-platform-auth-svc` — [AuthService.cs](file:///d:/dut-pbl6-2026/job-platform-auth-svc/src/Auth.Infrastructure/Services/AuthService.cs#L344-L377), dòng 455–490.
   - **Chi tiết:** Khi `LogoutAsync` nhận `refreshToken` cụ thể, code chỉ thu hồi dòng refresh token trong DB mà không thu hồi access token trên Redis (còn hiệu lực tối đa 60 phút trên Production). `TryResetPasswordAsync` chỉ gọi `stored.MarkUsed()` cho 1 token vừa dùng, để lại các token reset chưa dùng còn hạn 15 phút khác của cùng user.
   - **Khắc phục:** Thu hồi `jti` của access token hiện tại trên Redis khi đăng xuất đơn lẻ, giảm `JWT_EXPIRES_MINUTES` Production xuống `15`, và đánh dấu đã dùng cho toàn bộ `PasswordResetTokens` chưa dùng của `user.Id` khi đổi mật khẩu.

5. **`[Medium]` `SEC-5` — `link-company` ghi đè cứng `Role = "Recruiter"`, thiếu bảo vệ tài khoản `Admin`**
   - **Repository / Tệp:** `job-platform-auth-svc` — [InternalUserEndpoints.cs](file:///d:/dut-pbl6-2026/job-platform-auth-svc/src/Auth.Api/Endpoints/InternalUserEndpoints.cs#L60-L67).
   - **Chi tiết:** `ExecuteUpdateAsync` lọc `u.Id == id && u.CompanyId == null` rồi gán cứng `Role = "Recruiter"`, có thể hạ quyền nhầm tài khoản `Admin` nền tảng.
   - **Khắc phục:** Thêm điều kiện `&& u.Role != "Admin"` và trả về `409 Conflict` nếu tài khoản đích là `Admin`.

6. **`[Low]` `SEC-6` — `NotificationHistoryEndpoint` bỏ qua kiểm tra `NOTIF_HISTORY_TOKEN` khi không gửi header**
   - **Repository / Tệp:** `job-platform-notif-svc` — [NotificationHistoryEndpoint.cs](file:///d:/dut-pbl6-2026/job-platform-notif-svc/src/Notif.Api/Endpoints/NotificationHistoryEndpoint.cs#L34-L42), dòng 76–95.
   - **Chi tiết:** Dù `ValidateTokenPolicy` bắt buộc cấu hình `NOTIF_HISTORY_TOKEN` ngoài Development, `HandleAsync` chỉ kiểm tra token khi caller gửi kèm header `X-Internal-Token`. (Mức độ rủi ro đã giảm nhờ `origin/main` đã bổ sung xác thực RS256 JWT trực tiếp tại `notif-svc`.)
   - **Khắc phục:** Đồng bộ logic runtime với chính sách: bắt buộc token cho luồng máy/Admin hoặc cập nhật lại yêu cầu khởi động nếu RS256 `Admin` JWT là đủ.

7. **`[Medium]` `SEC-7` — `support-decision` tin chuỗi `operator` tự khai báo, thiếu danh tính Admin đã xác thực**
   - **Repository / Tệp:** `job-platform-job-svc` — [InternalCompanyEndpoints.cs](file:///d:/dut-pbl6-2026/job-platform-job-svc/src/Job.Api/Endpoints/InternalCompanyEndpoints.cs#L243-L315).
   - **Chi tiết:** Việc chuyển quyền `Company Admin` (`TransferAdmin`) và thu hồi mã mời cũ chỉ dựa trên internal token tĩnh và trường `request.Operator` do caller tự truyền, làm giảm độ tin cậy của nhật ký kiểm toán.
   - **Khắc phục:** Truyền và xác minh JWT `Admin` có chữ ký (hoặc đi qua endpoint xác thực Admin) và lấy danh tính người thao tác từ claim `sub`.

8. **`[Medium]` `SEC-8` — Quy tắc route Gateway quá rộng cho `/api/ai/*` và thiếu policy trên `public-profile`**
   - **Repository / Tệp:** `job-platform-gateway` — [appsettings.json](file:///d:/dut-pbl6-2026/job-platform-gateway/src/Gateway.Api/appsettings.json#L256-L260), dòng 289–294.
   - **Chi tiết:** `/api/ai/{**catch-all}` vẫn mở cho mọi tài khoản `Authenticated` dù UI Chat đã ẩn (`B28`) và chấm điểm CV chỉ dành cho `Recruiter`/`Admin`. Route `public-profile` (`GET /api/profiles/{userId:guid}`) chưa đặt `AuthorizationPolicy` tại Gateway (trong khi `profile-svc` lại bắt buộc xác thực).
   - **Khắc phục:** Khóa/gỡ route `/api/ai/chat` và `/api/ai/session*` nếu không còn dùng, giới hạn `/api/ai/score-resume*` cho `Recruiter`/`Admin`, và thêm `"AuthorizationPolicy": "Authenticated"` cho `public-profile`.

### 3.3 Kiểm soát Đầu vào, Giới hạn Tài nguyên & Gia cố Container

9. **`[High]` `SEC-9` — Đọc toàn bộ body không giới hạn trước khi xác minh chữ ký tại `POST /api/internal/email/inbound`**
   - **Repository / Tệp:** `job-platform-notif-svc` — [InboundEmailEndpoint.cs](file:///d:/dut-pbl6-2026/job-platform-notif-svc/src/Notif.Api/Endpoints/InboundEmailEndpoint.cs#L44-L55) (route công khai tại Gateway [appsettings.json](file:///d:/dut-pbl6-2026/job-platform-gateway/src/Gateway.Api/appsettings.json#L273-L276)).
   - **Chi tiết:** Sao chép toàn bộ `Request.Body` vào `MemoryStream` không giới hạn và cấp phát mảng `byte[]` trước khi kiểm tra sự tồn tại/độ mới của `SignatureHeader` và `TimestampHeader`, gây nguy cơ cạn RAM container `384 MB`.
   - **Khắc phục:** Kiểm tra header chữ ký/timestamp trước khi đọc stream; giới hạn kích thước đọc tối đa (ví dụ 15 MB tính cả overhead base64) và trả `413 Payload Too Large` nếu vượt ngưỡng.

10. **`[High]` `SEC-10` — `parse_docx` thiếu giới hạn kích thước ZIP/XML sau giải nén trong container `ai-svc` (`1 GB RAM`)**
    - **Repository / Tệp:** `job-platform-ai-svc` — [docx_parser.py](file:///d:/dut-pbl6-2026/job-platform-ai-svc/app/parsing/docx_parser.py#L108-L132).
    - **Chi tiết:** `app-svc` và `ai-svc` chỉ giới hạn tệp nén `<= 5 MB`, còn `parse_docx` gọi thẳng `python-docx` mà không kiểm tra số lượng entry hoặc tổng kích thước giải nén. Tệp `.docx` nén tỷ lệ cao có thể bung RAM gây OOM-Kill container `1 GB` (chạy kèm mô hình ONNX ~235 MB và `OCR_CONCURRENCY=2`), và vòng lặp lease của `ResumeScoringWorkerService` tiếp tục thử lại.
    - **Khắc phục:** Kiểm tra qua `zipfile.ZipFile` trước khi mở `Document`: số entry `<= 200`, mỗi entry `<= 15 MB`, tổng giải nén `<= 25 MB`, và tắt `huge_tree`/mở rộng entity khi parse XML.

11. **`[Medium]` `SEC-11` — `POST /api/ai/session` thiếu Rate Limit theo người dùng**
    - **Repository / Tệp:** `job-platform-ai-svc` — [main.py](file:///d:/dut-pbl6-2026/job-platform-ai-svc/app/main.py#L191-L196).
    - **Chi tiết:** Khác với `/api/ai/chat` và `/api/ai/score-resume`, `create_session` không gọi rate limiter trước khi ghi key `ai:chat:*` mới vào Redis dùng chung (`256 MB`).
    - **Khắc phục:** Áp dụng `app.state.chat_limiter` (hoặc tắt các endpoint chat/session không còn sử dụng).

12. **`[Medium]` `SEC-12` — Không giới hạn độ dài `q` và số lượng phần tử bộ lọc CSV trên `/api/search/jobs` & `/api/search/suggest`**
    - **Repository / Tệp:** `job-platform-search-svc` — [SearchEndpoints.cs](file:///d:/dut-pbl6-2026/job-platform-search-svc/src/Search.Api/Endpoints/SearchEndpoints.cs#L19-L208), [ElasticsearchService.cs](file:///d:/dut-pbl6-2026/job-platform-search-svc/src/Search.Infrastructure/Services/ElasticsearchService.cs#L113-L127).
    - **Chi tiết:** `/api/search/jobs/semantic` đã giới hạn `q <= 500`, nhưng `/api/search/jobs` và `/api/search/suggest` chưa giới hạn độ dài `q` hay số phần tử trong `skills`, `employmentType`, `experienceLevel`, gây rủi ro bỏ qua cache, tăng tải CPU ONNX và lỗi `max_clause_count` của Elasticsearch.
    - **Khắc phục:** Giới hạn `q <= 200`, `location <= 100`, tối đa `20` phần tử CSV (mỗi phần tử `<= 50` ký tự) và áp dụng rate limit chặt hơn cho truy vấn cache-miss.

13. **`[Medium]` `SEC-13` — Thiếu bọc dấu nháy kép cho `CN=` trong `.ics` (RFC 5545) & thiếu quota gửi email theo công ty**
    - **Repository / Tệp:** `job-platform-app-svc` — [IcsBuilder.cs](file:///d:/dut-pbl6-2026/job-platform-app-svc/src/App.Api/Services/IcsBuilder.cs#L45-L55), [EngagementEndpoints.cs](file:///d:/dut-pbl6-2026/job-platform-app-svc/src/App.Api/Endpoints/EngagementEndpoints.cs#L171-L260).
    - **Chi tiết:** `ORGANIZER;CN=` và `ATTENDEE;CN=` dùng hàm escape kiểu `TEXT` thay vì bọc dấu nháy kép theo chuẩn RFC 5545 (và loại `"` / CR / LF). Đồng thời, các API gửi email/mời phỏng vấn chưa có hạn mức theo công ty, có thể làm cạn hạn mức Gmail SMTP dùng chung hằng ngày.
    - **Khắc phục:** Viết hàm `QuoteParamValue` bọc `CN="..."` và thêm quota gửi thư theo công ty/giờ trong `EngagementEndpoints` / `notif-svc`.

14. **`[Low]` `SEC-14` — CSP trong `nginx.conf` thiếu `default-src`/`connect-src` & image Nginx chạy quyền `root`**
    - **Repository / Tệp:** `job-platform-web` — [nginx.conf](file:///d:/dut-pbl6-2026/job-platform-web/nginx.conf#L1-L58), [Dockerfile](file:///d:/dut-pbl6-2026/job-platform-web/Dockerfile#L1-L18).
    - **Chi tiết:** Header CSP chưa khai báo `default-src 'self'` và `connect-src 'self'`; runtime image dùng `nginx:alpine` chạy master process với quyền `root`.
    - **Khắc phục:** Bổ sung `default-src 'self'; connect-src 'self'; img-src 'self' data: https:; style-src 'self' 'unsafe-inline'` (đối chiếu với origin API triển khai) và cân nhắc chuyển sang `nginxinc/nginx-unprivileged:alpine`.

15. **`[Low]` `SEC-15` — Container `job-platform-crawler` chạy quyền `root`**
    - **Repository / Tệp:** `job-platform-crawler` — [Dockerfile](file:///d:/dut-pbl6-2026/job-platform-crawler/Dockerfile#L1-L6).
    - **Chi tiết:** Chưa cấu hình chỉ thị `USER` không phải `root`.
    - **Khắc phục:** Tạo và chuyển sang người dùng thường (`useradd` + `USER`) trước lệnh `CMD`.

---

## 4. Lộ trình Ưu tiên Khắc phục Đề xuất

| Ưu tiên | Mã | Repository | Tệp cần sửa | Hành động đề xuất |
|:---:|:---|:---|:---|:---|
| **P0** | `SEC-1`, `SEC-2` | `job-platform-infra` | `docker/caddy/Caddyfile`, `terraform/main.tf`, `docker-compose.prod.yml` | Chuyển tiếp `{client_ip}`, siết NSG, đặt Redis `--maxmemory 192mb --maxmemory-policy volatile-lru`. |
| **P0** | `SEC-9` | `job-platform-notif-svc` | `InboundEmailEndpoint.cs` | Kiểm tra header chữ ký/timestamp trước khi đọc stream; giới hạn kích thước đọc. |
| **P0** | `SEC-10` | `job-platform-ai-svc` | `app/parsing/docx_parser.py` | Kiểm tra số entry và kích thước giải nén ZIP trước khi gọi `python-docx`. |
| **P1** | `RB-1` | `job-platform-auth-svc`, `job-platform-infra` | `OAuthConsentTokenService.cs`, `OAuthEndpoints.cs`, `Caddyfile` | Tiêu thụ `jti` một lần, dùng handle phía server hoặc JWE, loại `/oauth*` khỏi nén HTTP. |
| **P1** | `RB-2`, `SEC-6` | `job-platform-notif-svc` | `EmailInboxEndpoint.cs`, `NotificationHistoryEndpoint.cs` | Che email nội bộ với ứng viên, ẩn body hết hạn ngay lúc đọc, đồng bộ kiểm tra history token. |
| **P1** | `RB-3`, `RB-4`, `SEC-13` | `job-platform-app-svc` | `EngagementDtos.cs`, `ApplicationEndpoints.cs`, `IcsBuilder.cs` | Tách `CandidateInterviewDto`, ẩn danh GUID `ChangedBy`, bọc nháy `CN=`, thêm quota gửi thư. |
| **P1** | `SEC-4`, `SEC-5` | `job-platform-auth-svc` | `AuthService.cs`, `InternalUserEndpoints.cs` | Thu hồi `jti` khi đăng xuất đơn lẻ, hủy reset token cũ, chặn hạ quyền `Admin`. |
| **P2** | `RB-5`, `SEC-11`, `SEC-8` | `job-platform-ai-svc`, `job-platform-gateway` | `scorer.py`, `normalize.py`, `main.py`, `appsettings.json` | Hạn chế xuất đoạn trích CV thô / mở rộng lọc PII, rate limit `POST /api/ai/session`, siết route AI & profile. |
| **P2** | `SEC-7`, `SEC-12`, `SEC-3` | `job-platform-job-svc`, `job-platform-search-svc`, `job-platform-infra` | `InternalCompanyEndpoints.cs`, `SearchEndpoints.cs`, `scripts/deploy/` | Xác thực JWT Admin cho `support-decision`, giới hạn `q`/CSV filter, thêm sao lưu off-box mã hóa. |
| **P3** | `SEC-14`, `SEC-15` | `job-platform-web`, `job-platform-crawler` | `nginx.conf`, `Dockerfile` | Bổ sung `default-src`/`connect-src` vào CSP và dùng non-root runtime user. |
