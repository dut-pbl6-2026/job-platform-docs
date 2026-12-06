# Runbook: yêu cầu tham gia công ty đã chuyển hỗ trợ

> **Trạng thái:** Bản nháp · **Bản gốc:** [`join-request-escalation.md`](join-request-escalation.md)
> **Phụ trách:** `job-platform-job-svc` (`InternalCompanyEndpoints.SupportDecisionAsync`) · **SRS:** AUTH-01-13, AUTH-01-14

## 1. Khi nào cần

Một đăng ký bằng email công việc có tên miền thuộc một công ty đã xác minh sẽ trở thành yêu cầu tham gia công ty đó
(AUTH-01-12). Nếu admin công ty không xử lý trong thời gian chờ (`COMPANY_JOIN_REQUEST_TTL_DAYS`, mặc định 7 ngày),
người xin có thể bấm "Gửi yêu cầu hỗ trợ" một lần: yêu cầu chuyển sang **Escalated**.

Trong sản phẩm không có chỗ nào xử lý yêu cầu Escalated. SRS AUTH-01-14 giữ việc quyết định này là công cụ nội bộ,
không có endpoint công khai, và chưa có màn hình admin. Mỗi tài khoản chỉ có một yêu cầu tham gia (`UserId` là duy nhất),
nên người xin không thể gửi lại: bộ phận hỗ trợ của nền tảng phải xử lý bằng tay theo runbook này.

## 2. Tìm các yêu cầu đang chờ

Chạy trong thư mục `job-platform-infra` trên máy chủ (project compose prod là `job-platform-prod`):

```bash
docker compose -f docker-compose.prod.yml --env-file envs/.env.prod \
  exec postgres psql -U postgres -d job_platform_job -c '
SELECT r."Id", r."CompanyId", c."Name" AS company, r."UserId",
       r."RequesterName", r."RequesterEmail", r."CreatedAt", r."ExpiresAt"
FROM "CompanyJoinRequests" r JOIN "Companies" c ON c."Id" = r."CompanyId"
WHERE r."Status" = '"'"'Escalated'"'"'
ORDER BY r."CreatedAt";'
```

Lệnh chỉ đọc. Cột `RequesterName`/`RequesterEmail` có từ bản job-svc lưu thông tin người xin (job-svc PR 71); yêu cầu cũ
để trống hai cột này. Sau đó xem tài khoản bên auth-svc:

```bash
docker compose -f docker-compose.prod.yml --env-file envs/.env.prod \
  exec postgres psql -U postgres -d job_platform_auth -c \
  'SELECT "Id", "Email", "FullName", "Role", "CompanyId", "IsActive" FROM "Users" WHERE "Id" = '"'"'<UserId>'"'"';'
```

## 3. Quyết định

Trước khi duyệt, **xác minh danh tính người xin và quyền đại diện công ty của họ** ngoài nền tảng (ví dụ gọi điện cho
công ty, hoặc dựa vào thư trả lời từ địa chỉ liên hệ công khai của công ty). Riêng tên miền email chỉ chứng minh họ
nhận được thư ở tên miền đó.

Tác dụng của từng quyết định:

| Quyết định | Tác dụng |
|---|---|
| `approve` | auth-svc gắn tài khoản vào công ty (thành nhà tuyển dụng). Sau đó job-svc chuyển quyền **admin công ty** (`Companies."CreatedBy"`) từ admin hiện tại sang người xin và thu hồi các mã mời chưa dùng của admin cũ. Trạng thái `SupportApproved`. |
| `reject` | Trạng thái `SupportRejected`. Quyết định cuối: tài khoản không gửi được yêu cầu tham gia nào khác. |

Duyệt nghĩa là giao công ty cho người xin. Chỉ dùng khi admin hiện tại không còn (đã nghỉ việc, mất quyền truy cập) và
công ty đã xác nhận người xin sẽ thay thế.

Lệnh gọi thẳng vào job-svc trong mạng nội bộ `backend`, không đi qua gateway. Image .NET không có curl, nên dùng một
container curl tạm trên mạng đó:

```bash
set -a; . envs/.env.prod; set +a   # JOB_INTERNAL_TOKEN_FOR_AUTH
docker run --rm --network job-platform-prod_backend curlimages/curl:8.11.1 -sS -X POST \
  "http://job:5002/api/internal/company-join-requests/<Id>/support-decision" \
  -H "Authorization: Bearer ${JOB_INTERNAL_TOKEN_FOR_AUTH}" \
  -H "Content-Type: application/json" \
  -d '{"decision":"approve","reason":"<đã xác minh danh tính bằng cách nào>","operator":"<tên người xử lý>"}'
```

| Phản hồi | Ý nghĩa | Việc tiếp theo |
|---|---|---|
| `200`, `"status":"SupportApproved"` / `"SupportRejected"` | Xong | Báo người xin; họ đăng nhập lại để có vai trò nhà tuyển dụng |
| `409 JOIN_REQUEST_STATE_INVALID` | Không còn Escalated, hoặc có người xử lý cùng lúc | Chạy lại truy vấn ở mục 2 |
| `404` | Không có yêu cầu (`JOIN_REQUEST_NOT_FOUND`) hoặc công ty (`COMPANY_NOT_FOUND`) với id đó | Kiểm tra lại id |
| `409 ACCOUNT_ALREADY_HAS_COMPANY` | Tài khoản đã thuộc công ty khác | Yêu cầu vẫn Escalated; từ chối, hoặc xử lý công ty kia trước |
| `503 AUTH_LINK_UNAVAILABLE` | auth-svc chưa gắn được tài khoản | Yêu cầu vẫn Escalated; thử lại sau (thao tác gắn là idempotent) |
| `401` | Thiếu hoặc sai token | Kiểm tra `JOB_INTERNAL_TOKEN_FOR_AUTH` trong `envs/.env.prod` |
| `422 SUPPORT_DECISION_INVALID` | `decision` không phải `approve`/`reject`, hoặc thiếu `operator` hay dài quá 128 ký tự | Sửa body |

`reason` và `operator` được ghi vào log của job-svc cùng quyết định (sự kiện "Support decision"). Ghi lý do cụ thể: đó là
dấu vết kiểm tra duy nhất.

## 4. Theo dõi hàng chờ

Chạy truy vấn ở mục 2 ít nhất mỗi tuần khi nền tảng đang được dùng. Yêu cầu Escalated không có hạn và không có thông báo,
nên sẽ nằm chờ cho đến khi có người xem.

Nếu việc chuyển hỗ trợ xảy ra thường xuyên, hãy làm màn hình admin (job-svc `GET /api/admin/company-join-requests` và
endpoint quyết định sau policy `Admin` của gateway, cùng một trang trong `/admin`). Việc này thay đổi AUTH-01-14
("không có endpoint công khai"), nên cần sửa SRS trước.
