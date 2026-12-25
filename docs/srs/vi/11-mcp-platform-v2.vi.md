# Đặc tả Yêu cầu Phần mềm (SRS)

[English](../en/11-mcp-platform-v2.md) | [Tiếng Việt](11-mcp-platform-v2.vi.md)

## Nền tảng Việc làm Việt Nam - Kiến trúc Microservices

**Phiên bản:** 2.0
**Ngày:** 22 tháng 12 năm 2026
**Dự án:** Nền tảng Việc làm Việt Nam (Vietnam Job Platform)

---

## Phần 11: Nền tảng MCP v2.0 - Truy cập cho AI Agent, Trình tạo CV và Cộng tác Tuyển dụng

### 11.1 Mục đích và phạm vi

Phần này đặc tả phần mở rộng v2.0 cho phép AI agent sử dụng nền tảng qua Giao thức Ngữ cảnh Mô hình (MCP), bổ sung trình tạo CV đồng bộ với hồ sơ và dựng PDF bằng Typst, đồng thời biến không gian nhà tuyển dụng thành công cụ tuyển dụng cộng tác.

Trong phạm vi:

- Dịch vụ mới `job-platform-mcp` với uỷ quyền OAuth 2.1 cho **ứng viên** (`User`) và **nhà tuyển dụng** (`Recruiter`).
- **Không có bề mặt MCP cho quản trị viên.** Các tuyến admin, scope admin và công cụ admin bị loại ở tầng manifest, token và middleware.
- Trình tạo CV lấy dữ liệu từ hồ sơ, có phần bổ sung CV có thể "thăng cấp" vào hồ sơ, dựng theo mẫu và xuất PDF/JSON/Markdown.
- Nhóm tuyển dụng, phân công, ghi chú theo luồng, các bước tuyển dụng, công việc/checklist, phỏng vấn và hộp thư đi/đến.

Ngoài phạm vi: MCP cho Admin, quyết định tuyển dụng tự động bằng AI và mọi lời gọi LLM bên thứ ba từ chính nền tảng.

### 11.2 Dịch vụ và kho mã

| Kho mã | Trách nhiệm | Công nghệ |
|:---|:---|:---|
| `job-platform-mcp` (**mới**) | Máy chủ tài nguyên MCP, lớp OAuth, danh mục công cụ/tài nguyên/prompt, kiểm toán | .NET 10, MCP C# SDK, cổng 5007 |
| `job-platform-auth-svc` | Máy chủ uỷ quyền OAuth 2.1: metadata, DCR, PKCE, đồng ý, token, trao đổi token | .NET 10 |
| `job-platform-profile-svc` | Các mục hồ sơ, tổng hợp CV và phần bổ sung, bộ dựng Typst | .NET 10 |
| `job-platform-app-svc` | Nhóm tuyển dụng, phân công, ghi chú, bước tuyển dụng, công việc, checklist | .NET 10 |
| `job-platform-notif-svc` | Hộp thư đi, webhook nhận thư, luồng trao đổi, tệp đính kèm, thời hạn lưu | .NET 10 |
| `job-platform-web` | Màn hình trình tạo CV, không gian cộng tác, công việc và hộp thư | React 19 |
| `job-platform-gateway` | Tuyến `/mcp` và các tuyến khám phá OAuth ẩn danh | YARP |
| `job-platform-shared` | Scope MCP, mã lỗi và hợp đồng sự kiện | Thư viện .NET |
| `job-platform-infra` | Dịch vụ compose, container bộ dựng, phông chữ và bí mật | YAML / Shell |
| `job-platform-docs` | Đặc tả này và bản tiếng Anh | Markdown |

### 11.2.1 Bề mặt MCP

| Bề mặt | Yêu cầu |
|:---|:---|
| Tools | Mọi thao tác không phải admin mà ứng viên hoặc nhà tuyển dụng có thể làm thủ công, có kiểm tra quyền phía máy chủ. |
| Resources | URI đọc được cho hồ sơ của người gọi và một luồng email (`jobplatform://profile/me`, `jobplatform://email/threads/{threadId}`). |
| Prompts | Quy trình có hướng dẫn: cải thiện CV, phân loại ứng viên, soạn trả lời email. |
| Elicitation | Người dùng xác nhận rõ ràng trước thao tác phá huỷ hoặc không thể hoàn tác (gửi email, nộp đơn, đổi bước). |
| Completion | Gợi ý tham số từ dữ liệu thật (ví dụ id luồng email). |
| Structured output | Mọi công cụ trả về lược đồ có kiểu. |

### 11.3 Tác nhân và uỷ quyền

| Tác nhân | Vai trò | Quyền MCP |
|:---|:---|:---|
| Ứng viên | `User` | Hồ sơ, CV, đơn ứng tuyển, việc đã lưu, luồng email của mình |
| Nhà tuyển dụng | `Recruiter` | Việc làm và đơn ứng tuyển của công ty, cộng tác, công việc, phỏng vấn, email công ty |
| Chủ/quản trị công ty | `Recruiter` có quyền sở hữu | Cùng scope MCP như nhà tuyển dụng; kiểm tra cấp công ty nằm ở các dịch vụ |
| Quản trị viên | `Admin` | **Không** - bị từ chối trước khi gọi công cụ |

Scope tài nguyên (token mang một tập con; máy chủ còn áp trần theo vai trò):

| Nhóm scope | Ví dụ |
|:---|:---|
| Hồ sơ và CV | `profile:read`, `profile:write`, `cv:read`, `cv:write`, `cv:generate` |
| Việc làm và đơn | `jobs:read`, `jobs:write`, `applications:candidate:read/write`, `applications:recruiter:read/write` |
| Cộng tác | `collaboration:read/write`, `interviews:read/write` |
| Email và tệp | `email:read`, `email:send`, `files:read`, `notifications:read` |

### 11.4 Yêu cầu chức năng

#### 11.4.1 OAuth 2.1 và truy cập MCP (`MCP-AUTH`)

| ID | Yêu cầu |
|:---|:---|
| MCP-AUTH-01 | Máy chủ MCP PHẢI công bố Protected Resource Metadata (RFC 9728) và trả `401` với `WWW-Authenticate: Bearer resource_metadata="..."`. |
| MCP-AUTH-02 | auth-svc PHẢI công bố metadata máy chủ uỷ quyền (RFC 8414) và chỉ hỗ trợ authorization-code + PKCE S256. |
| MCP-AUTH-03 | PHẢI hỗ trợ đăng ký máy khách động cho AI agent, song song với máy khách hạng nhất đăng ký sẵn. Redirect URI PHẢI là https hoặc loopback http, khớp chính xác. |
| MCP-AUTH-04 | Tham số `resource` (RFC 8707) PHẢI bắt buộc và đối tượng (audience) của access token PHẢI bằng URL tài nguyên MCP. |
| MCP-AUTH-05 | Trang đồng ý PHẢI hiển thị tên máy khách và các scope bằng ngôn ngữ dễ hiểu, lọc theo trần vai trò của người dùng. |
| MCP-AUTH-06 | Refresh token PHẢI luân chuyển; dùng lại PHẢI thu hồi toàn bộ họ token. |
| MCP-AUTH-07 | Trao đổi token (RFC 8693) NÊN cấp token ngắn hạn cho từng dịch vụ để token MCP không thể bị dùng lại trên toàn bộ bề mặt REST. |
| MCP-AUTH-08 | Token `Admin` PHẢI bị từ chối với `403`, và KHÔNG được tồn tại scope Admin. |

#### 11.4.2 Trình tạo CV và dựng tài liệu (`CVB`)

| ID | Yêu cầu |
|:---|:---|
| CVB-01 | Hồ sơ PHẢI hỗ trợ dự án, chứng chỉ, ngôn ngữ, giải thưởng, hoạt động tình nguyện, công bố, mục tuỳ chỉnh, liên kết và mô tả dạng văn bản phong phú. |
| CVB-02 | Mỗi ứng viên có một CV: nội dung được tổng hợp trực tiếp từ hồ sơ khi đọc; chỉ bố cục, mẫu, kiểu, thứ tự và ngôn ngữ được lưu. |
| CVB-03 | Phần bổ sung CV PHẢI chứa các mục chỉ có trong CV, và mọi mục PHẢI có thể thăng cấp vào đúng mục hồ sơ. |
| CVB-04 | Mẫu CV PHẢI có bản tiếng Việt và tiếng Anh; mỗi CV được tạo ghi lại phiên bản mẫu. |
| CVB-05 | Tuỳ chọn kiểu (màu nhấn, cỡ chữ, lề) PHẢI được lưu dưới dạng JSON đã kiểm tra và được bộ dựng sử dụng. |
| CVB-06 | Xuất PHẢI gồm PDF (Typst), JSON (máy/AI) và Markdown (người). |
| CVB-07 | Việc dựng PHẢI chạy trong worker cô lập: gốc bị giới hạn, không dùng phông hệ thống, không dùng cache gói của máy chủ, có thời gian chờ và giới hạn đầu vào/đầu ra. |
| CVB-08 | Tệp CV PHẢI riêng tư và chỉ được phục vụ qua URL có chữ ký hoặc tải xuống có xác thực. |

#### 11.4.3 Cộng tác (`COLLAB`)

| ID | Yêu cầu |
|:---|:---|
| COLLAB-01 | Nhà tuyển dụng PHẢI tạo được nhóm tuyển dụng theo từng tin với vai trò Chủ nhóm/Người duyệt/Người theo dõi. |
| COLLAB-02 | Đơn ứng tuyển PHẢI giao được cho một hoặc nhiều nhà tuyển dụng. |
| COLLAB-03 | Ghi chú PHẢI có luồng trả lời, hỗ trợ hiển thị Nhóm/Riêng tư và trích xuất mention `@[Tên](userId)`. |
| COLLAB-04 | Các bước tuyển dụng PHẢI cấu hình được theo tin, có thứ tự và loại (Đang xử lý/Đã tuyển/Từ chối). |
| COLLAB-05 | Dòng hoạt động PHẢI ghi lại thay đổi nhóm, ghi chú, bước và công việc. |
| COLLAB-06 | Mọi nhà tuyển dụng của công ty PHẢI thấy tin của công ty; đơn do nhóm được giao xử lý, chủ/quản trị công ty thấy tất cả. |

#### 11.4.4 Công việc và checklist (`TASK`)

| ID | Yêu cầu |
|:---|:---|
| TASK-01 | Công việc PHẢI có người được giao, hạn, ưu tiên, trạng thái và hiển thị Cá nhân/Nhóm. |
| TASK-02 | Công việc PHẢI có các mục checklist kèm thông tin kiểm toán hoàn thành. |
| TASK-03 | Mẫu checklist theo bước PHẢI dùng lại được và CÓ THỂ tự tạo công việc khi đơn chuyển sang một bước. |
| TASK-04 | Hệ thống PHẢI có hàng đợi "Công việc của tôi" với bộ lọc trạng thái và quá hạn. |
| TASK-05 | Chính sách nhắc hạn PHẢI xác định đúng một lần mỗi việc đến hạn; worker gửi nhắc là bước tiếp theo. |

#### 11.4.5 Phỏng vấn (`INTV`)

| ID | Yêu cầu |
|:---|:---|
| INTV-01 | Nhà tuyển dụng PHẢI lên lịch, đổi lịch và huỷ phỏng vấn; người tham gia PHẢI đọc được. |
| INTV-02 | Ứng viên PHẢI tải được tệp `.ics` cho mọi buổi phỏng vấn. |
| INTV-03 | Thời gian PHẢI lưu theo UTC và hiển thị theo múi giờ người xem, có ghi rõ múi giờ. |
| INTV-04 | Phản hồi/đánh giá phỏng vấn NÊN được ghi nhận khi app-svc có endpoint tương ứng. |

#### 11.4.6 Hộp thư đi/đến (`EMAIL`)

| ID | Yêu cầu |
|:---|:---|
| EMAIL-01 | Email gửi đi PHẢI qua outbox bền vững có khoá idempotency và thử lại theo cấp số nhân. |
| EMAIL-02 | Email nhận vào CHỈ được nhận qua webhook của nhà cung cấp có xác minh chữ ký. |
| EMAIL-03 | Thư nhận vào PHẢI idempotent theo id thư của nhà cung cấp và được khớp luồng theo alias trả lời, sau đó theo References. |
| EMAIL-04 | Tệp đính kèm PHẢI bị giới hạn dung lượng và lưu riêng tư với metadata trong cơ sở dữ liệu. |
| EMAIL-05 | Nội dung thư PHẢI được lưu một năm rồi được che (redact). |
| EMAIL-06 | MCP PHẢI có công cụ email liệt kê/đọc/trả lời, và thao tác trả lời PHẢI cần elicitation. |

### 11.5 Giao diện chính

| Dịch vụ | Phương thức và đường dẫn | Ghi chú |
|:---|:---|:---|
| MCP | `POST /mcp` | Streamable HTTP, OAuth bearer (chỉ giữ phiên cho máy khách gửi `initialize`) |
| MCP | `GET /.well-known/oauth-protected-resource[/mcp]` | Metadata tài nguyên |
| auth | `GET /.well-known/oauth-authorization-server` | Metadata máy chủ uỷ quyền |
| auth | `POST /oauth/register` | Đăng ký máy khách động |
| auth | `GET/POST /oauth/authorize[/login|/decision]` | PKCE + đồng ý |
| auth | `POST /oauth/token` | code, refresh, trao đổi token |
| profile | `GET/PUT /api/cv`, `GET/POST/PUT/DELETE /api/cv/supplements`, `GET /api/cv/export?format=pdf|json|markdown` | Tổng hợp CV và xuất tệp |
| app | `GET/POST /api/applications/{id}/notes|tasks|assignments` | Cộng tác |
| app | `GET/POST /api/jobs/{id}/hiring-teams|pipeline-stages`, `GET /api/tasks/mine` | Nhóm, bước, hàng đợi công việc |
| notif | `GET /api/notifications/email/threads[/{id}]`, `POST .../{id}/reply` | Hộp thư và trả lời |
| notif | `POST /api/internal/email/inbound` | Webhook nhà cung cấp có chữ ký |

### 11.6 Bổ sung mô hình dữ liệu

| Cơ sở dữ liệu | Bảng |
|:---|:---|
| `auth_db` | `oauth_clients`, `oauth_authorization_codes`, `oauth_consents`, `oauth_refresh_tokens`, `oauth_audit_log` |
| `profile_db` | `projects`, `certifications`, `languages`, `awards`, `volunteer_experiences`, `publications`, `custom_sections`, `custom_section_entries`, `profile_links`, `cv_documents`, `cv_supplements` |
| `app_db` | `hiring_teams`, `hiring_team_members`, `application_assignments`, `application_notes`, `note_mentions`, `pipeline_stages`, `recruiter_tasks`, `checklist_items`, `stage_checklist_templates`, `stage_checklist_template_items` |
| `notif_db` | `email_threads`, `email_messages`, `email_attachments`, `email_outbox`, `inbound_email_receipts` |
| `mcp_db` | `tool_audit`, `idempotency_keys` |

### 11.7 Yêu cầu phi chức năng

| ID | Yêu cầu |
|:---|:---|
| MCP-NFR-01 | Không có quyền Admin qua MCP, được đảm bảo bởi sổ scope, kiểm thử manifest và middleware. |
| MCP-NFR-02 | Công cụ đọc p95 < 500 ms; dựng PDF p95 < 10 s có báo tiến độ. |
| MCP-NFR-03 | Mọi lần gọi công cụ MCP đều được kiểm toán (người gọi, máy khách, công cụ, băm tham số đã lọc, trạng thái, thời lượng). |
| MCP-NFR-04 | Typst chạy không có mạng, gốc bị giới hạn, phông chữ được chọn lọc, có thời gian chờ và giới hạn kích thước. |
| MCP-NFR-05 | Nội dung email riêng tư với người tham gia luồng và hết hạn sau một năm. |
| MCP-NFR-06 | Độ phủ giữ trên 70% mỗi kho mã; tài liệu này và bản tiếng Anh thay đổi cùng nhau. |

### 11.8 Kiểm thử

- Kiểm thử hợp đồng theo từng kho mã; kiểm thử đồng bộ manifest giữa công cụ/tài nguyên/prompt và bảng tuyến của gateway.
- Kiểm thử uỷ quyền: ứng viên không gọi được công cụ nhà tuyển dụng; nhà tuyển dụng không vượt công ty; Admin bị từ chối.
- Kiểm thử bộ dựng: mọi mẫu ở cả hai ngôn ngữ, thoát khỏi sandbox, quá thời gian, đầu vào/đầu ra quá lớn.
- Kiểm thử đầu-cuối: ứng viên tạo CV qua MCP và ứng tuyển; nhà tuyển dụng phân công, ghi chú, lên lịch, gửi email; ứng viên trả lời qua email.
- Kiểm thử endpoint có cơ sở dữ liệu chạy trong CI với PostgreSQL; chúng thuộc định nghĩa hoàn thành.

### 11.9 Ghi chú triển khai

Những điểm bản dựng khác với phần trên:

- MCP giữ phiên cho máy khách mở phiên bằng `initialize`, để có thể hỏi phê duyệt trước khi ghi. Chạy hơn một bản sao cần sticky session.
- Quan hệ thành viên công ty vẫn nằm trên bản ghi người dùng; không có bảng `company_members`.
- MCP chỉ gọi nền tảng qua gateway, bằng token trao đổi sống tối đa 60 giây.
- CV PDF được dựng bởi một container riêng (`cv-renderer`) không có mạng đi ra.
- Sản phẩm mang thương hiệu Vialo. Định danh kho mã, dịch vụ và token vẫn là `job-platform`.

Chưa làm:

- Scope và mã lỗi MCP được khai báo trong auth và MCP, chưa đưa vào gói dùng chung.
- Nhắc việc được lưu nhưng chưa bao giờ gửi.
- Thành viên mới của hội đồng tuyển dụng chỉ thấy luồng email từ thư kế tiếp.
- Email phát sinh từ sự kiện Kafka không đi qua outbox.
- Nhà tuyển dụng không nhận email khi có đơn mới: `application.submitted` không mang mã nhà tuyển dụng.
