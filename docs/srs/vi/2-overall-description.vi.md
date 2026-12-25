# Đặc tả Yêu cầu Phần mềm (SRS)

[English](../en/2-overall-description.md) | [Tiếng Việt](2-overall-description.vi.md)

## Nền tảng Việc làm Việt Nam - Kiến trúc Microservices

**Phiên bản:** 1.0  
**Ngày:** 17 tháng 8 năm 2026  
**Dự án:** Nền tảng Việc làm Việt Nam (Vietnam Job Platform)  

---

## Phần 2: Mô tả tổng quan

### 2.1 Góc nhìn sản phẩm

Nền tảng Việc làm Việt Nam là một hệ thống mới, độc lập được thiết kế để phục vụ thị trường lao động Việt Nam. Nó không thay thế hệ thống hiện có nào nhưng có thể cạnh tranh với các nền tảng đã được thiết lập như TopCV, VietnamWorks và vieclam.gov.vn do chính phủ vận hành. Hệ thống được xây dựng từ đầu bằng kiến trúc microservices, cung cấp cả giao diện web và di động.

#### 2.1.1 Ngữ cảnh hệ thống

Nền tảng giao tiếp với một số hệ thống và dịch vụ bên ngoài, như được hiển thị trong sơ đồ ngữ cảnh dưới đây. Tất cả các giao diện đều sử dụng giao thức chuẩn và được thiết kế để kết nối lỏng lẻo.

```mermaid
flowchart TB
    subgraph ExternalActors["Tác nhân bên ngoài"]
        JS["Người tìm việc"]
        RC["Nhà tuyển dụng"]
        AD["Quản trị viên"]
    end

    subgraph Platform["Nền tảng Việc làm Việt Nam"]
        GW["API Gateway"]
        MS["Microservices"]
        DB[("PostgreSQL")]
        RD[("Redis Cache")]
        ES[("Elasticsearch")]
        KF["Message Broker"]
    end

    subgraph ExternalSystems["Hệ thống bên ngoài"]
        EM["Dịch vụ Email"]
        PN["Dịch vụ Thông báo đẩy"]
        AI["Dịch vụ AI LLM"]
        TG["Telegram Bot API"]
        CR["Các trang việc làm bên ngoài"]
        ST[("Lưu trữ đối tượng")]
    end

    JS --> GW
    RC --> GW
    AD --> GW
    GW --> MS
    MS --> DB
    MS --> RD
    MS --> ES
    MS --> KF
    KF --> MS
    MS --> EM
    MS --> PN
    MS --> AI
    MS --> TG
    MS --> ST
    CR --> MS
```

#### 2.1.2 Tổng quan kiến trúc

Hệ thống tuân theo kiến trúc microservices với các lớp sau:

| Lớp | Thành phần | Trách nhiệm chính |
|:----|:-----------|:------------------|
| **Lớp Client** | Ứng dụng Web, Ứng dụng Di động | Giao diện người dùng, tương tác người dùng |
| **Lớp Gateway** | API Gateway | Định tuyến yêu cầu, xác thực, giới hạn tốc độ |
| **Lớp Dịch vụ** | 6+ microservices | Logic nghiệp vụ, thao tác miền |
| **Lớp Dữ liệu** | Cơ sở dữ liệu, Bộ nhớ đệm, Công cụ tìm kiếm | Lưu trữ dữ liệu, đệm, lập chỉ mục tìm kiếm |
| **Lớp Sự kiện** | Message Broker | Giao tiếp không đồng bộ, quy trình hướng sự kiện |
| **Lớp Đường ống** | Trình thu thập dữ liệu | Trích xuất dữ liệu từ các nguồn bên ngoài |
| **Hạ tầng** | Container hóa, CI/CD, Giám sát | Quản lý môi trường, tự động hóa, quan sát |

```mermaid
flowchart TB
    subgraph Client["Lớp Client"]
        Web["Ứng dụng Web"]
        Mobile["Ứng dụng Di động"]
    end

    subgraph Gateway["Lớp API Gateway"]
        GW["API Gateway\n- Định tuyến\n- Giới hạn tốc độ\n- Xác thực JWT"]
    end

    subgraph Services["Lớp Microservices"]
        Auth["Dịch vụ Xác thực"]
        Job["Dịch vụ Tin tuyển dụng"]
        Search["Dịch vụ Tìm kiếm"]
        App["Dịch vụ Ứng tuyển"]
        Profile["Dịch vụ Hồ sơ"]
        Notif["Dịch vụ Thông báo"]
        AI["Dịch vụ AI (Tốt nên có)"]
    end

    subgraph Data["Lớp Dữ liệu"]
        PG[("PostgreSQL")]
        Redis[("Redis Cache")]
        ES[("Elasticsearch")]
    end

    subgraph Pipeline["Lớp Sự kiện & Đường ống"]
        Kafka["Message Broker"]
        Crawler["Trình thu thập dữ liệu"]
    end

    subgraph Storage["Lớp Lưu trữ"]
        R2[("Lưu trữ đối tượng")]
    end

    Web --> GW
    Mobile --> GW
    GW --> Auth
    GW --> Job
    GW --> Search
    GW --> App
    GW --> Profile
    GW --> Notif
    GW --> AI

    Auth --> PG
    Job --> PG
    App --> PG
    Profile --> PG
    Notif --> PG

    Job --> Kafka
    App --> Kafka
    Kafka --> Search
    Kafka --> Notif
    Kafka --> AI

    Search --> ES
    Search --> Redis
    AI --> ES
    AI --> Redis

    App --> R2
    Profile --> R2

    Crawler --> PG
    Crawler --> ES
```

---

### 2.2 Đặc điểm người dùng

Hệ thống phục vụ ba loại người dùng chính với các vai trò, quyền hạn và mô hình sử dụng khác nhau.

#### 2.2.1 Hồ sơ người dùng

| Loại người dùng | Mô tả | Trình độ kỹ thuật | Tần suất sử dụng |
|:----------------|:------|:------------------|:-----------------|
| **Người tìm việc** | Cá nhân đang tìm kiếm cơ hội việc làm tại Việt Nam | Thấp đến Trung bình | Cao (hàng ngày đến hàng tuần) |
| **Nhà tuyển dụng** | Đại diện công ty hoặc chuyên viên nhân sự đăng tin tuyển dụng | Trung bình | Trung bình (hàng tuần đến hai tuần một lần) |
| **Quản trị viên** | Quản trị viên hệ thống quản lý nền tảng | Cao | Thấp (khi cần) |

#### 2.2.2 Chân dung người dùng

**Người tìm việc - Nguyễn Minh Anh**
- Tuổi: 24, sinh viên mới tốt nghiệp ngành Khoa học Máy tính
- Mục tiêu: Tìm việc làm lập trình trình độ sơ cấp tại Thành phố Hồ Chí Minh
- Kỹ năng: Sử dụng máy tính cơ bản, đọc hiểu tiếng Anh
- Thiết bị: Điện thoại Android (chính), máy tính xách tay (phụ)
- Điểm đau: Tìm kiếm việc làm mất nhiều thời gian, kết quả không liên quan, thiếu phản hồi
- Sử dụng: Hàng ngày, 15-30 phút mỗi phiên

**Nhà tuyển dụng - Trần Thị Lan**
- Tuổi: 35, Giám đốc Nhân sự tại công ty công nghệ vừa
- Mục tiêu: Đăng tin tuyển dụng hiệu quả, lọc ứng viên nhanh chóng
- Kỹ năng: Thành thạo ứng dụng web, có kinh nghiệm với phần mềm nhân sự
- Thiết bị: Máy tính xách tay (chính), điện thoại iOS (phụ)
- Điểm đau: Quản lý nhiều hồ sơ, hồ sơ trùng lặp, thời gian phản hồi chậm
- Sử dụng: Hàng tuần, 1-2 giờ mỗi phiên

**Quản trị viên - Lê Văn Hùng**
- Tuổi: 28, Quản trị viên hệ thống / Nhà phát triển
- Mục tiêu: Đảm bảo ổn định nền tảng, quản lý người dùng, giám sát sức khỏe hệ thống
- Kỹ năng: Nền tảng kỹ thuật vững chắc, quen thuộc với công cụ giám sát
- Thiết bị: Máy tính xách tay (chính), thỉnh thoảng truy cập di động
- Điểm đau: Xác định sự cố nhanh chóng, quản lý tin rác/tin tuyển dụng giả
- Sử dụng: Khi cần, 30 phút mỗi phiên

---

### 2.3 Môi trường vận hành

Hệ thống hoạt động trong môi trường cloud-native sử dụng container hóa và các dịch vụ được quản lý.

#### 2.3.1 Môi trường phát triển

| Thành phần | Thông số kỹ thuật |
|:-----------|:-------------------|
| **Hệ điều hành** | Windows 10/11, macOS hoặc Linux |
| **IDE** | IDE hiện đại hỗ trợ ngôn ngữ (ví dụ: Visual Studio, VS Code) |
| **Container** | Docker Desktop 4.x+ |
| **Cơ sở dữ liệu** | PostgreSQL (Docker cục bộ) |
| **Bộ nhớ đệm** | Redis (Docker cục bộ) |
| **Tìm kiếm** | Elasticsearch (Docker cục bộ) |
| **Message Broker** | Kafka (Docker cục bộ) |
| **Kiểm soát phiên bản** | Git (GitHub) |
| **Công cụ xây dựng** | Công cụ xây dựng theo ngôn ngữ (ví dụ: dotnet CLI, npm, Flutter CLI) |

#### 2.3.2 Môi trường Staging

| Thành phần | Thông số kỹ thuật | Nhà cung cấp |
|:-----------|:------------------|:-------------|
| **Hosting** | MỘT VM Linux (ví dụ Standard_B2s_v2, 8 GB) chạy `docker-compose.prod.yml`; bật khi cần, deallocate sau khi kiểm thử | Microsoft Azure (tín dụng Azure for Students) |
| **Cơ sở dữ liệu** | PostgreSQL (tự lưu trữ trong compose) | VM Azure |
| **Cache** | Redis (tự lưu trữ trong compose) | VM Azure |
| **Tìm kiếm** | Elasticsearch (tự lưu trữ trong compose) | VM Azure |
| **Message Broker** | Kafka (tự lưu trữ trong compose) | VM Azure |
| **Lưu trữ** | Lưu trữ đối tượng (10 GB, tùy chọn) | Cloudflare R2 |
| **CI/CD** | Build/Test tự động | GitHub Actions |

#### 2.3.3 Môi trường sản phẩm

| Thành phần | Thông số kỹ thuật | Nhà cung cấp |
|:-----------|:------------------|:-------------|
| **Hosting** | Cùng một VM Azure và stack compose như staging (demo); không tự động mở rộng | Microsoft Azure (tín dụng Azure for Students) |
| **Cơ sở dữ liệu / Cache / Tìm kiếm / Broker** | Tự lưu trữ trong compose; các gói miễn phí được quản lý (Supabase, Upstash, Bonsai, Confluent) là phương án thay thế | VM Azure / phương án thay thế |
| **Lưu trữ** | Lưu trữ đối tượng (10-50 GB, tùy chọn) | Cloudflare R2 |
| **CI/CD** | Build/Test/Deploy tự động | GitHub Actions |
| **Giám sát** | Health check, log JSON, chỉ số, cảnh báo | Grafana Cloud / ping uptime bên ngoài |

---

### 2.4 Ràng buộc thiết kế và triển khai

Các ràng buộc sau đây chi phối thiết kế và triển khai hệ thống.

#### 2.4.1 Ràng buộc kiến trúc

| Ràng buộc | Mô tả |
|:----------|:------|
| **Kiến trúc phụ trợ** | Kiến trúc microservices với sự phân tách mối quan tâm rõ ràng |
| **Thiết kế API** | Thiết kế RESTful API cho giao tiếp dịch vụ |
| **Thiết kế cơ sở dữ liệu** | Mỗi dịch vụ một cơ sở dữ liệu để cô lập dữ liệu |
| **Nhất quán dữ liệu** | Nhất quán cuối cùng cho các thao tác xuyên dịch vụ |
| **Giao tiếp** | Giao tiếp đồng bộ (REST) và không đồng bộ (message broker) |
| **Bảo mật** | Xác thực dựa trên token và kiểm soát truy cập dựa trên vai trò |
| **Giao diện người dùng (Web)** | SPA hiện đại với kiến trúc dựa trên thành phần |
| **Mobile Framework** | Khung đa nền tảng hỗ trợ iOS và Android |
| **Container hóa** | Tất cả dịch vụ được container hóa với Docker để nhất quán |

#### 2.4.2 Ràng buộc cấu trúc kho lưu trữ

Dự án phải được triển khai theo mô hình **đa repo (multirepo)**: mỗi microservice, thư viện dùng chung và ứng dụng client đều có repository riêng, có thể phân bố trên nhiều tổ chức (Organization) khác nhau trên GitHub theo đúng yêu cầu của môn học. Điều này đảm bảo quản lý phiên bản, triển khai và quyền sở hữu độc lập.

**Các repository sau đây phải được tạo:**

| Tên Repository | Mô tả | Công nghệ |
|:----------------|:------------|:-----------|
| `job-platform-shared` | Shared kernel, DTO và Event Contracts (schema Kafka) | .NET Class Library |
| `job-platform-auth-svc` | Dịch vụ Xác thực và Phân quyền | .NET Web API |
| `job-platform-job-svc` | CRUD tin tuyển dụng và Quản lý danh mục | .NET Web API |
| `job-platform-search-svc` | Đánh chỉ mục Elasticsearch và Truy vấn tìm kiếm | .NET Web API |
| `job-platform-app-svc` | Quản lý ứng tuyển và CV | .NET Web API |
| `job-platform-profile-svc` | Hồ sơ người dùng, Kỹ năng, Kinh nghiệm, Học vấn | .NET Web API |
| `job-platform-notif-svc` | Thông báo Email, Push và trong ứng dụng | .NET Web API |
| `job-platform-gateway` | API Gateway (Định tuyến, Xác thực JWT) | .NET Web API (YARP) |
| `job-platform-web` | Ứng dụng trang đơn React | React + Vite |
| `job-platform-mobile` | Ứng dụng di động đa nền tảng Flutter | Flutter |
| `job-platform-crawler` | Trình thu thập dữ liệu Python Scrapy | Python (Scrapy) |
| `job-platform-ai-svc` | AI Copilot & Chấm điểm CV (Tùy chọn) | Python FastAPI |
| `job-platform-infra` | Docker Compose, Manifests Kubernetes, Kịch bản triển khai | YAML / Shell |
| `job-platform-docs` | Kế hoạch tổng thể, SRS (EN/VI), chiến lược Git, quản trị dự án và mẫu tài liệu | Markdown |
| `job-platform-mcp` | Máy chủ MCP: lớp OAuth 2.1, công cụ/tài nguyên/prompt, kiểm toán (SRS Phần 11) | .NET Web API (MCP C# SDK) |

Vì không thể tham chiếu thư mục trực tiếp (`../shared/`) giữa các repository khác nhau, repository `job-platform-shared` phải được xây dựng và xuất bản dưới dạng gói **NuGet** lên một feed riêng tư (ví dụ: GitHub Packages, Azure Artifacts, hoặc NuGet.org). Tất cả các microservice phải tham chiếu gói này thông qua `<PackageReference>` trong file .csproj. Mỗi repository tuân theo quy tắc Semantic Versioning (SemVer 2.0); khi thư viện dùng chung thay đổi, một phiên bản mới được xuất bản và các dịch vụ phụ thuộc được cập nhật dần dần.

#### 2.4.3 Ràng buộc hạ tầng không chi phí

Hạ tầng phải nằm trong các gói miễn phí hoặc tín dụng khuyến mãi để **không phát sinh chi phí vận hành tự bỏ ra** trong suốt thời gian dự án 16 tuần. Đích triển khai là Microsoft Azure dùng tín dụng Azure for Students (3 tài khoản x $100, không gộp chung): VM kiểm thử duy nhất được chi trả bằng tín dụng nên không phải đúng $0 (khoảng $40-50 trong 16 tuần, xem Phần 9, 9.4). Điều này được trình bày chi tiết trong Phần 9: Hạ tầng và Phân tích chi phí.

Điều này yêu cầu sử dụng:

- Tín dụng Azure for Students cho MỘT VM Linux theo nhu cầu (deallocate khi không kiểm thử)
- Các gói Always Free cho các dịch vụ ngoài stack compose (Cloudflare R2, GHCR; Supabase, Upstash, Bonsai làm phương án thay thế)
- Các dịch vụ miễn phí (GitHub Actions, Grafana Cloud, Cloudflare Tunnel)
- Sử dụng API AI hợp lý (Gemini free tier, tín dụng khuyến mãi OpenAI)

#### 2.4.4 Ràng buộc bảo mật

| Ràng buộc | Mô tả |
|:----------|:------|
| **Xác thực** | Xác thực dựa trên token với cơ chế làm mới token |
| **Phân quyền** | Kiểm soát truy cập dựa trên vai trò (Quản trị viên, Nhà tuyển dụng, Người dùng) |
| **Vận chuyển** | Tất cả giao tiếp qua TLS |
| **Mật khẩu** | Băm bằng các thuật toán tiêu chuẩn ngành (ví dụ: bcrypt, PBKDF2) |
| **Xác thực đầu vào** | Tất cả đầu vào của người dùng được xác thực và làm sạch |
| **Mã hóa đầu ra** | Tất cả đầu ra được mã hóa để ngăn chặn tấn công injection |
| **SQL Injection** | Truy vấn có tham số hoặc trừu tượng ORM |
| **Yêu cầu đa nguồn gốc** | Chính sách chia sẻ tài nguyên đa nguồn gốc được cấu hình đúng |

---

### 2.5 Giả định và phụ thuộc

#### 2.5.1 Giả định

| ID | Giả định | Mức độ rủi ro |
|:---|:---------|:--------------|
| A-01 | Nhóm có kiến thức cơ bản về phát triển web hiện đại, API và cơ sở dữ liệu | Trung bình |
| A-02 | Nhóm có thể truy cập internet cho các dịch vụ đám mây và tài liệu | Thấp |
| A-03 | vieclam.gov.vn vẫn có thể truy cập và không áp dụng biện pháp chống thu thập | Trung bình | → Nếu vi phạm, kích hoạt CRAWL-01-07 (fallback seed data + ghi log chi tiết; xem 3.10.2) |
| A-04 | Các dịch vụ gói miễn phí (Supabase, Upstash, v.v.) sẽ duy trì các giới hạn hiện tại | Thấp |
| A-05 | Các nhà cung cấp dịch vụ AI (OpenAI/Gemini) duy trì các gói miễn phí của họ | Trung bình |
| A-06 | Tất cả thành viên nhóm đều có máy phát triển đủ năng lực | Trung bình |
| A-07 | Lộ trình 16 tuần là đủ cho phạm vi đã xác định | Cao |

#### 2.5.2 Phụ thuộc

| ID | Phụ thuộc | Tác động nếu không đạt được |
|:---|:----------|:---------------------------|
| D-01 | Sẵn có kho lưu trữ kiểm soát phiên bản | Không thể quản lý phiên bản hoặc cộng tác |
| D-02 | Sẵn có gói miễn phí từ nhà cung cấp đám mây | Tăng chi phí, có thể vượt ngân sách |
| D-03 | Sẵn có dữ liệu từ vieclam.gov.vn | Dữ liệu kiểm thử hạn chế cho tính năng tìm kiếm và thu thập |
| D-04 | Sẵn có API AI bên thứ ba | Không thể triển khai tính năng AI |
| D-05 | Sẵn có dịch vụ thông báo đẩy | Không sử dụng được thông báo đẩy trên di động |
| D-06 | Tính sẵn sàng của cơ sở dữ liệu được quản lý | Lỗi lưu trữ dữ liệu |

---

### 2.6 User Stories

Các user stories sau đây đại diện cho chức năng chính của hệ thống, được tổ chức theo mức độ ưu tiên.

#### 2.6.1 User Stories BẮT BUỘC PHẢI CÓ

| ID | User Story | Tiêu chí chấp nhận |
|:---|:-----------|:-------------------|
| US-01 | Với vai trò **Người tìm việc**, tôi muốn **đăng ký** tài khoản để có thể truy cập nền tảng | - Form đăng ký có xác thực<br>- Tài khoản được tạo trong cơ sở dữ liệu<br>- Xác nhận đăng ký thành công |
| US-02 | Với vai trò **Người tìm việc**, tôi muốn **đăng nhập** để truy cập tài khoản | - Đăng nhập bằng email/mật khẩu<br>- Xác thực dựa trên token<br>- Chuyển hướng dựa theo vai trò |
| US-02b | Với vai trò **Người dùng**, tôi muốn **yêu cầu đặt lại mật khẩu qua email** khi quên mật khẩu để khôi phục truy cập | - Link “Quên mật khẩu” trên màn hình đăng nhập<br>- Nhập email → hệ thống gửi email chứa link đặt lại (không tiết lộ email có tồn tại hay không)<br>- Link có TTL 15 phút, dùng một lần (one-time)<br>- Đặt lại thành công → mật khẩu mới được áp dụng, tất cả refresh tokens cũ bị thu hồi |
| US-03 | Với vai trò **Người tìm việc**, tôi muốn **tìm kiếm việc làm** theo từ khóa và địa điểm | - Thanh tìm kiếm trên trang chủ<br>- Kết quả có phân trang<br>- Sắp xếp theo ngày/độ liên quan |
| US-04 | Với vai trò **Người tìm việc**, tôi muốn **xem chi tiết công việc** để đánh giá cơ hội | - Tiêu đề, mô tả, công ty<br>- Lương, địa điểm, yêu cầu<br>- Nút ứng tuyển |
| US-05 | Với vai trò **Người tìm việc**, tôi muốn **ứng tuyển** vào một công việc để được xem xét | - Form ứng tuyển có tải CV lên<br>- Hồ sơ ứng tuyển được lưu trong cơ sở dữ liệu<br>- Theo dõi trạng thái |
| US-06 | Với vai trò **Người tìm việc**, tôi muốn **xem lịch sử ứng tuyển** | - Danh sách ứng tuyển với trạng thái<br>- Lọc theo trạng thái<br>- Chi tiết ứng tuyển |
| US-07 | Với vai trò **Nhà tuyển dụng**, tôi muốn **đăng tin tuyển dụng mới** để thu hút ứng viên | - Form đăng tin<br>- Chọn danh mục<br>- Tin gắn với Company đã xác minh (company_id)<br>- Đăng ngay ở trạng thái `Active` khi tạo; không có bản nháp hay bước phê duyệt |
| US-07b | Với vai trò **Nhà tuyển dụng**, tôi muốn **quản lý hồ sơ công ty của mình** để tin tuyển dụng luôn gắn với cùng một công ty | - Company của tôi được tạo một lần khi doanh nghiệp đăng ký (AUTH-01-10), hoặc tôi gia nhập bằng mã mời (AUTH-01-09, AUTH-01-15); không tạo Company ở lần dùng đầu tiên<br>- Chỉnh sửa hồ sơ Company của tôi (name, tax_code, website, logo, mô tả)<br>- Đăng tin dưới Company của tôi<br>- Một tài khoản Nhà tuyển dụng thuộc một Company; Company thứ hai cần một tài khoản khác (AUTH-01-06)<br>- Một Company có nhiều Recruiter; một Recruiter thuộc một Company |
| US-08 | Với vai trò **Nhà tuyển dụng**, tôi muốn **chỉnh sửa tin tuyển dụng** | - Form cập nhật<br>- Thay đổi được lưu vào cơ sở dữ liệu<br>- Cập nhật chỉ mục tìm kiếm |
| US-09 | Với vai trò **Nhà tuyển dụng**, tôi muốn **xem danh sách ứng viên** cho các tin tuyển dụng | - Danh sách ứng viên theo công việc<br>- Chi tiết ứng viên và CV<br>- Khả năng cập nhật trạng thái |
| US-10 | Với vai trò **Quản trị viên**, tôi muốn **kiểm duyệt tin tuyển dụng** để nhanh chóng gỡ tin rác và tin lừa đảo | - Tin đăng ngay, nên không có hàng chờ duyệt hay bước phê duyệt/từ chối<br>- Gỡ tin kèm lý do bắt buộc (cắt khoảng trắng, tối đa 500 ký tự)<br>- Khôi phục tin đã bị kiểm duyệt gỡ<br>- Lý do, quản trị viên và thời điểm được lưu, tin biến mất khỏi danh sách công khai ngay |

#### 2.6.2 User Stories NÊN CÓ

| ID | User Story | Tiêu chí chấp nhận |
|:---|:-----------|:-------------------|
| US-11 | Với vai trò **Người tìm việc**, tôi muốn **nhận thông báo qua email** về trạng thái ứng tuyển | - Email gửi khi thay đổi trạng thái<br>- Mẫu HTML<br>- Tùy chọn hủy đăng ký |
| US-12 | Với vai trò **Người tìm việc**, tôi muốn **lọc kết quả tìm kiếm** theo lương, kỹ năng, địa điểm | - Thanh bên lọc<br>- Bộ lọc đa lựa chọn<br>- Cập nhật kết quả động |
| US-13 | Với vai trò **Nhà tuyển dụng**, tôi muốn **nhận thông báo** khi ai đó ứng tuyển | - Thông báo thời gian thực<br>- Thông báo email<br>- Cảnh báo trên bảng điều khiển |
| US-14 | Với vai trò **Quản trị viên**, tôi muốn **quản lý người dùng** (chặn/xóa) | - Danh sách người dùng có tìm kiếm<br>- Chuyển đổi trạng thái<br>- Nhật ký kiểm tra |
| US-15 | Với vai trò **Quản trị viên**, tôi muốn **xem thống kê nền tảng** | - Tổng số tin, người dùng, ứng tuyển<br>- Hoạt động gần đây<br>- Biểu đồ và đồ thị |

#### 2.6.3 User Stories TỐT NÊN CÓ

| ID | User Story | Tiêu chí chấp nhận |
|:---|:-----------|:-------------------|
| US-16 | Với vai trò **Người tìm việc**, tôi muốn **trò chuyện với trợ lý AI** để được tư vấn việc làm | - Giao diện chat<br>- AI phản hồi với gợi ý việc làm<br>- Hội thoại nhận biết ngữ cảnh |
| US-17 | Với vai trò **Nhà tuyển dụng**, tôi muốn **xem điểm phù hợp của CV ứng viên với tin của mình** | - Điểm tự động cho mỗi hồ sơ ứng tuyển<br>- Phân tích theo kỹ năng, kinh nghiệm và học vấn<br>- Ứng viên không bao giờ thấy điểm này |
| US-18 | Với vai trò **Người tìm việc**, tôi muốn **nhận cảnh báo việc làm qua Telegram** | - Đăng ký qua bot Telegram<br>- Nhận cảnh báo việc làm<br>- Lệnh hủy đăng ký |
| US-19 | Với vai trò **Người tìm việc**, tôi muốn **gợi ý việc làm cá nhân hóa** | - Nguồn gợi ý<br>- Dựa trên lịch sử và kỹ năng<br>- Có thể làm mới |
| US-20 | Với vai trò **Người dùng**, tôi muốn **sử dụng nền tảng bằng tiếng Việt hoặc tiếng Anh** | - Bộ chọn ngôn ngữ<br>- Tất cả giao diện được dịch<br>- Tùy chọn được lưu lại |
| US-21 | Với vai trò **Người dùng**, tôi muốn **đăng nhập bằng Google hoặc Facebook** | - Nút đăng nhập mạng xã hội<br>- Luồng OAuth<br>- Liên kết tài khoản |
| US-22 | Với vai trò **Người tìm việc**, tôi muốn **tạo CV từ hồ sơ** để CV luôn mới nhất | - Một CV tổng hợp trực tiếp từ hồ sơ<br>- Mục chỉ có trong CV có thể đưa vào hồ sơ<br>- Xuất PDF, JSON và Markdown |
| US-23 | Với vai trò **ứng viên hoặc nhà tuyển dụng**, tôi muốn **dùng nền tảng qua AI agent** để hành động mà không cần giao diện web | - Đăng nhập OAuth 2.1 cho máy khách MCP<br>- Công cụ, tài nguyên và prompt có kiểu<br>- Không có quyền Admin |
| US-24 | Với vai trò **Nhà tuyển dụng**, tôi muốn **cộng tác với nhóm trên một đơn ứng tuyển** để cả nhóm xử lý trên cùng dữ liệu | - Nhóm tuyển dụng có vai trò<br>- Phân công<br>- Ghi chú theo luồng có nhắc tên<br>- Các bước tuyển dụng |
| US-25 | Với vai trò **Nhà tuyển dụng**, tôi muốn **theo dõi công việc và checklist** để không bỏ sót việc cần làm | - Công việc giao được, có hạn<br>- Mục checklist<br>- Mẫu theo bước<br>- Hàng đợi việc của tôi |
| US-26 | Với vai trò **ứng viên hoặc nhà tuyển dụng**, tôi muốn **trao đổi email theo từng đơn** để cuộc trò chuyện ở một nơi | - Luồng hộp thư đi/đến theo đơn<br>- Khớp trả lời theo reply-to<br>- Lưu một năm |
| US-27 | Với vai trò **Nhà tuyển dụng**, tôi muốn **đặt, đổi và huỷ lịch phỏng vấn** để hai bên có cùng một lịch | - Tạo/cập nhật/huỷ phỏng vấn<br>- Tải `.ics`<br>- Hiển thị theo múi giờ |

---

### 2.7 Sơ đồ Use Case

Sơ đồ Mermaid sau đây minh họa các use case chính cho từng loại tác nhân.

```mermaid
flowchart TB
    subgraph Actors["Tác nhân"]
        JS["Người tìm việc"]
        RC["Nhà tuyển dụng"]
        AD["Quản trị viên"]
    end

    subgraph UseCases["Use Cases"]
        Reg["Đăng ký"]
        Login["Đăng nhập"]
        ResetPwd["Đặt lại mật khẩu (quên mật khẩu)"]
        Search["Tìm kiếm việc làm"]
        ViewJob["Xem chi tiết công việc"]
        Apply["Ứng tuyển"]
        ViewApps["Xem ứng tuyển"]
        PostJob["Đăng tin"]
        EditJob["Sửa tin"]
        ManageApps["Quản lý ứng tuyển"]
        Company["Quản lý hồ sơ Công ty"]
        ModerateJobs["Kiểm duyệt tin"]
        ManageUsers["Quản lý người dùng"]
        ViewStats["Xem thống kê"]
        AI["Trợ lý AI việc làm (TỐT NÊN CÓ)"]
        Resume["Chấm điểm CV (TỐT NÊN CÓ)"]
        Telegram["Cảnh báo Telegram (TỐT NÊN CÓ)"]
        Social["Đăng nhập mạng xã hội (TỐT NÊN CÓ)"]
    end

    JS --> Reg
    JS --> Login
    JS --> ResetPwd
    JS --> Search
    JS --> ViewJob
    JS --> Apply
    JS --> ViewApps
    JS --> AI
    JS --> Telegram
    JS --> Social

    RC --> Reg
    RC --> Login
    RC --> ResetPwd
    RC --> Company
    RC --> PostJob
    RC --> EditJob
    RC --> ManageApps
    RC --> Resume

    AD --> Login
    AD --> ResetPwd
    AD --> ModerateJobs
    AD --> ManageUsers
    AD --> ViewStats
```

---

**Hết Phần 2**