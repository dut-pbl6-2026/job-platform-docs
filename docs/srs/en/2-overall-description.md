# Software Requirements Specification (SRS)

[English](2-overall-description.md) | [Tiếng Việt](../vi/2-overall-description.vi.md)

## Vietnam Job Platform - Microservices Architecture

**Version:** 1.0  
**Date:** August 17, 2026  
**Project:** Vietnam Job Platform (Nền tảng việc làm Việt Nam)  

---

## Part 2: Overall Description

### 2.1 Product Perspective

The Vietnam Job Platform is a new, standalone system designed to serve the Vietnamese employment market. It replaces no existing system but may compete with established platforms such as TopCV, VietnamWorks, and the government-operated vieclam.gov.vn. The system is built from scratch using a microservices architecture, providing both web and mobile interfaces.

#### 2.1.1 System Context

The platform interfaces with several external systems and services, as shown in the context diagram below. All interfaces use standard protocols and are designed to be loosely coupled.

```mermaid
flowchart TB
    subgraph ExternalActors["External Actors"]
        JS["Job Seeker"]
        RC["Recruiter"]
        AD["Administrator"]
    end

    subgraph Platform["Vietnam Job Platform"]
        GW["API Gateway"]
        MS["Microservices"]
        DB[("PostgreSQL")]
        RD[("Redis Cache")]
        ES[("Elasticsearch")]
        KF["Message Broker"]
    end

    subgraph ExternalSystems["External Systems"]
        EM["Email Service"]
        PN["Push Notification Service"]
        AI["AI LLM Service"]
        TG["Telegram Bot API"]
        CR["External Job Sites"]
        ST[("Object Storage")]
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

#### 2.1.2 Architecture Overview

The system follows a microservices architecture with the following layers:

| Layer | Components | Primary Responsibilities |
|:------|:-----------|:-------------------------|
| **Client Layer** | Web Application, Mobile Application | User interface, user interaction |
| **Gateway Layer** | API Gateway | Request routing, authentication, rate limiting |
| **Service Layer** | 6+ microservices | Business logic, domain operations |
| **Data Layer** | Databases, Cache, Search Engine | Data persistence, caching, search indexing |
| **Event Layer** | Message Broker | Asynchronous communication, event-driven workflows |
| **Pipeline Layer** | Data Crawler | Data extraction from external sources |
| **Infrastructure** | Containerization, CI/CD, Monitoring | Environment management, automation, observability |

```mermaid
flowchart TB
    subgraph Client["Client Layer"]
        Web["Web Application"]
        Mobile["Mobile Application"]
    end

    subgraph Gateway["API Gateway Layer"]
        GW["API Gateway\n- Routing\n- Rate Limiting\n- JWT Validation"]
    end

    subgraph Services["Microservices Layer"]
        Auth["Auth Service"]
        Job["Job Service"]
        Search["Search Service"]
        App["Application Service"]
        Profile["Profile Service"]
        Notif["Notification Service"]
        AI["AI Service (Nice to Have)"]
    end

    subgraph Data["Data Layer"]
        PG[("PostgreSQL")]
        Redis[("Redis Cache")]
        ES[("Elasticsearch")]
    end

    subgraph Pipeline["Event & Pipeline Layer"]
        Kafka["Message Broker"]
        Crawler["Data Crawler"]
    end

    subgraph Storage["Storage Layer"]
        R2[("Object Storage")]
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

### 2.2 User Characteristics

The system serves three primary user types with distinct roles, permissions, and usage patterns.

#### 2.2.1 User Profiles

| User Type | Description | Technical Proficiency | Usage Frequency |
|:----------|:------------|:----------------------|:-----------------|
| **Job Seeker** | Individuals searching for employment opportunities in Vietnam | Low to Medium | High (daily to weekly) |
| **Recruiter** | Company representatives or HR professionals posting job openings | Medium | Medium (weekly to bi-weekly) |
| **Administrator** | System administrators managing the platform | High | Low (as needed) |

#### 2.2.2 User Personas

**Job Seeker - Nguyen Minh Anh**
- Age: 24, recent university graduate in Computer Science
- Goals: Find entry-level software development jobs in Ho Chi Minh City
- Skills: Basic computer literacy, English reading proficiency
- Devices: Android smartphone (primary), laptop (secondary)
- Pain points: Time-consuming job search, irrelevant results, lack of feedback
- Usage: Daily, 15-30 minutes per session

**Recruiter - Tran Thi Lan**
- Age: 35, HR Manager at a mid-sized tech company
- Goals: Post job openings efficiently, filter applications quickly
- Skills: Comfortable with web applications, HR software experience
- Devices: Laptop (primary), iOS smartphone (secondary)
- Pain points: Managing many applications, duplicate submissions, slow response times
- Usage: Weekly, 1-2 hours per session

**Administrator - Le Van Hung**
- Age: 28, System Administrator / Developer
- Goals: Ensure platform stability, manage users, monitor system health
- Skills: Strong technical background, familiar with monitoring tools
- Devices: Laptop (primary), occasional mobile access
- Pain points: Identifying issues quickly, managing spam/fake job posts
- Usage: As needed, 30 minutes per session

---

### 2.3 Operating Environment

The system operates in a cloud-native environment using containerization and managed services.

#### 2.3.1 Development Environment

| Component | Specification |
|:----------|:--------------|
| **OS** | Windows 10/11, macOS, or Linux |
| **IDE** | Modern IDE with language support (e.g., Visual Studio, VS Code) |
| **Container** | Docker Desktop 4.x+ |
| **Database** | PostgreSQL (local Docker) |
| **Cache** | Redis (local Docker) |
| **Search** | Elasticsearch (local Docker) |
| **Message Broker** | Kafka (local Docker) |
| **Version Control** | Git (GitHub) |
| **Build Tools** | Language-specific build tools (e.g., dotnet CLI, npm, Flutter CLI) |

#### 2.3.2 Staging Environment

| Component | Specification | Provider |
|:----------|:--------------|:---------|
| **Hosting** | ONE Linux VM (e.g. Standard_B2s_v2, 8 GB) running `docker-compose.prod.yml`; started on demand, deallocated after testing | Microsoft Azure (Azure for Students credit) |
| **Database** | PostgreSQL (self-hosted in compose) | Azure VM |
| **Cache** | Redis (self-hosted in compose) | Azure VM |
| **Search** | Elasticsearch (self-hosted in compose) | Azure VM |
| **Message Broker** | Kafka (self-hosted in compose) | Azure VM |
| **Storage** | Object Storage (10 GB, optional) | Cloudflare R2 |
| **CI/CD** | Automated Build/Test | GitHub Actions |

#### 2.3.3 Production Environment

| Component | Specification | Provider |
|:----------|:--------------|:---------|
| **Hosting** | Same single Azure VM and compose stack as staging (demo); no auto-scaling | Microsoft Azure (Azure for Students credit) |
| **Database / Cache / Search / Broker** | Self-hosted in compose; managed free tiers (Supabase, Upstash, Bonsai, Confluent) are alternatives | Azure VM / alternatives |
| **Storage** | Object Storage (10-50 GB, optional) | Cloudflare R2 |
| **CI/CD** | Automated Build/Test/Deploy | GitHub Actions |
| **Monitoring** | Health checks, JSON logs, metrics, alerts | Grafana Cloud / external uptime ping |

---

### 2.4 Design and Implementation Constraints

The following constraints govern the design and implementation of the system.

#### 2.4.1 Architectural Constraints

| Constraint | Description |
|:-----------|:------------|
| **Backend Architecture** | Microservices architecture with clear separation of concerns |
| **API Design** | RESTful API design for service communication |
| **Database Design** | Database-per-service pattern for data isolation |
| **Data Consistency** | Eventual consistency for cross-service operations |
| **Communication** | Synchronous (REST) and asynchronous (message broker) communication |
| **Security** | Token-based authentication and role-based access control |
| **Frontend Web** | Modern SPA framework with component-based architecture |
| **Mobile Framework** | Cross-platform mobile framework supporting iOS and Android |
| **Containerization** | All services containerised with Docker for consistency |

#### 2.4.2 Repository Structure Constraint

The project must be implemented as a **multirepo**: each microservice, shared library, and client application resides in its own dedicated repository, potentially distributed across multiple GitHub organizations as required by the academic course. This ensures independent versioning, deployment, and team ownership.

**The following repositories must be created:**

| Repository Name | Description | Technology |
|:----------------|:------------|:-----------|
| `job-platform-shared` | Shared kernel, DTOs, and Event Contracts (Kafka schemas) | .NET Class Library |
| `job-platform-auth-svc` | Authentication and Authorization Service | .NET Web API |
| `job-platform-job-svc` | Job Posting CRUD and Category Management | .NET Web API |
| `job-platform-search-svc` | Elasticsearch Indexing and Search Queries | .NET Web API |
| `job-platform-app-svc` | Job Application and CV Management | .NET Web API |
| `job-platform-profile-svc` | User Profile, Skills, Experience, Education | .NET Web API |
| `job-platform-notif-svc` | Email, Push, and In-App Notifications | .NET Web API |
| `job-platform-gateway` | API Gateway (Routing, JWT Validation) | .NET Web API (YARP) |
| `job-platform-web` | React Single Page Application | React + Vite |
| `job-platform-mobile` | Flutter Cross-Platform Mobile App | Flutter |
| `job-platform-crawler` | Python Scrapy Data Crawler | Python (Scrapy) |
| `job-platform-ai-svc` | AI Copilot & Resume Scoring (Optional) | Python FastAPI |
| `job-platform-infra` | Docker Compose, Kubernetes Manifests, Deployment Scripts | YAML / Shell |
| `job-platform-docs` | Master plan, SRS (EN/VI), Git strategy, project governance, and templates | Markdown |
| `job-platform-mcp` | MCP server: OAuth 2.1 edge, tools/resources/prompts, audit (SRS Part 11) | .NET Web API (MCP C# SDK) |

Since direct folder references (`../shared/`) are not possible across repositories, the `job-platform-shared` repository must be built and published as a **NuGet package** to a private feed (e.g., GitHub Packages, Azure Artifacts, or NuGet.org). All microservices must reference this package via `PackageReference` in their `.csproj` files. Each repository follows semantic versioning (SemVer 2.0); when the shared library changes, a new version is published and dependent services are updated incrementally.

#### 2.4.3 Zero-Cost Infrastructure Constraint

Infrastructure must stay within free tiers or promotional credits so that there is **no out-of-pocket operational cost** for the 16-week project duration. The deploy target is Microsoft Azure using Azure for Students credit (3 accounts x $100, not pooled): the single test VM is credit-funded and therefore not literally $0 (approximately $40-50 over 16 weeks, see Part 9, 9.4). This is detailed in Part 9: Infrastructure and Cost Analysis.

This requires the use of:

- Azure for Students credit for ONE on-demand Linux VM (deallocated when not testing)
- Always Free tiers for the services outside the compose stack (Cloudflare R2, GHCR; Supabase, Upstash, Bonsai as alternatives)
- Free services (GitHub Actions, Grafana Cloud, Cloudflare Tunnel)
- Prudent AI API usage (Gemini free tier, OpenAI promotional credits)

#### 2.4.4 Security Constraints

| Constraint | Description |
|:-----------|:------------|
| **Authentication** | Token-based authentication with refresh token rotation |
| **Authorization** | Role-based access control (Admin, Recruiter, User) |
| **Transport** | All communication over TLS |
| **Passwords** | Hashed using industry-standard algorithms (e.g., bcrypt, PBKDF2) |
| **Input Validation** | All user inputs validated and sanitised |
| **Output Encoding** | All outputs encoded to prevent injection attacks |
| **SQL Injection** | Parameterised queries or ORM abstraction |
| **Cross-Origin Requests** | Properly configured cross-origin resource sharing policy |

---

### 2.5 Assumptions and Dependencies

#### 2.5.1 Assumptions

| ID | Assumption | Risk Level |
|:---|:-----------|:-----------|
| A-01 | The team has basic knowledge of modern web development, APIs, and databases | Medium |
| A-02 | The team can access the internet for cloud services and documentation | Low |
| A-03 | vieclam.gov.vn remains accessible and does not implement anti-crawling measures | Medium | → If violated, trigger CRAWL-01-07 (seed-data fallback + detailed error logging; see 3.10.2) |
| A-04 | Free-tier services (Supabase, Upstash, etc.) will remain available with current limits | Low |
| A-05 | AI service providers (OpenAI/Gemini) maintain their free tier offerings | Medium |
| A-06 | All team members have capable development machines | Medium |
| A-07 | The project timeline of 16 weeks is adequate for the defined scope | High |

#### 2.5.2 Dependencies

| ID | Dependency | Impact if Unmet |
|:---|:-----------|:-----------------|
| D-01 | Version control repository availability | Cannot version control or collaborate |
| D-02 | Cloud provider free tier availability | Increased cost, potential budget overrun |
| D-03 | vieclam.gov.vn data availability | Limited test data for search and crawl features |
| D-04 | Third-party AI API availability | AI features cannot be implemented |
| D-05 | Push notification service availability | Mobile push notifications unusable |
| D-06 | Managed database uptime | Data persistence failure |

---

### 2.6 User Stories

The following user stories represent the primary functionality of the system, organised by priority.

#### 2.6.1 MUST HAVE User Stories

| ID | User Story | Acceptance Criteria |
|:---|:-----------|:-------------------|
| US-01 | As a **Job Seeker**, I want to **register** for an account so that I can access the platform | - Registration form with validation<br>- Account created in database<br>- Confirmation of successful registration |
| US-02 | As a **Job Seeker**, I want to **log in** so that I can access my account | - Login with email/password<br>- Token-based authentication<br>- Role-based redirection |
| US-02b | As a **User**, I want to **request a password reset via email** when I forget my password so I can regain access | - “Forgot password” link on login screen<br>- Enter email → system sends reset link (does not reveal whether email exists)<br>- Link TTL 15 minutes, one-time use<br>- Successful reset → new password applied, all old refresh tokens revoked |
| US-03 | As a **Job Seeker**, I want to **search for jobs** by keyword and location | - Search bar on homepage<br>- Results with pagination<br>- Sort by date/relevance |
| US-04 | As a **Job Seeker**, I want to **view job details** so that I can assess the opportunity | - Job title, description, company<br>- Salary, location, requirements<br>- Application button |
| US-05 | As a **Job Seeker**, I want to **apply for a job** so that I can be considered | - Apply form with CV upload<br>- Application stored in database<br>- Status tracking |
| US-06 | As a **Job Seeker**, I want to **view my application history** | - List of applications with status<br>- Filter by status<br>- Application details |
| US-07 | As a **Recruiter**, I want to **post a new job** so that I can attract candidates | - Job posting form<br>- Category selection<br>- Job linked to verified Company (company_id)<br>- Published as `Active` immediately on creation; there is no draft or approval step |
| US-07b | As a **Recruiter**, I want to **manage my company profile** so that my postings are consistently linked to one company | - My Company is created once, at company sign-up (AUTH-01-10), or joined by invite code (AUTH-01-09, AUTH-01-15); no Company is created on first use<br>- Edit my Company profile (name, tax_code, website, logo, description)<br>- Post jobs under my Company<br>- One Recruiter account belongs to one Company; a second Company needs a separate account (AUTH-01-06)<br>- One Company has many Recruiters; one Recruiter belongs to one Company |
| US-08 | As a **Recruiter**, I want to **edit my job postings** | - Update form<br>- Changes saved to database<br>- Search index updated |
| US-09 | As a **Recruiter**, I want to **view applicants** for my jobs | - Applicant list per job<br>- Applicant details and CV<br>- Status update ability |
| US-10 | As an **Administrator**, I want to **moderate job postings** so that spam and fraudulent listings can be removed quickly | - Jobs publish instantly, so there is no Pending list or approve/reject step<br>- Take a job down with a required reason (trimmed, max 500 characters)<br>- Restore a job that moderation took down<br>- The reason, admin and time are stored, and the job disappears from public listings immediately |

#### 2.6.2 SHOULD HAVE User Stories

| ID | User Story | Acceptance Criteria |
|:---|:-----------|:-------------------|
| US-11 | As a **Job Seeker**, I want to **receive email notifications** on application status | - Email sent on status change<br>- HTML template<br>- Unsubscribe option |
| US-12 | As a **Job Seeker**, I want to **filter search results** by salary, skills, location | - Filter sidebar<br>- Multi-select filters<br>- Results update dynamically |
| US-13 | As a **Recruiter**, I want to **receive notifications** when someone applies | - Real-time notification<br>- Email notification<br>- Dashboard alert |
| US-14 | As an **Administrator**, I want to **manage users** (block/delete) | - User list with search<br>- Status toggle<br>- Audit log |
| US-15 | As an **Administrator**, I want to **view platform statistics** | - Total jobs, users, applications<br>- Recent activity<br>- Charts and graphs |

#### 2.6.3 NICE TO HAVE User Stories

| ID | User Story | Acceptance Criteria |
|:---|:-----------|:-------------------|
| US-16 | As a **Job Seeker**, I want to **chat with an AI assistant** for job advice | - Chat interface<br>- AI responds with job suggestions<br>- Context-aware conversation |
| US-17 | As a **Recruiter**, I want to **see a match score for an applicant's CV against my job** | - Automatic score per application<br>- Breakdown by skills, experience and education<br>- Candidates never see the score |
| US-18 | As a **Job Seeker**, I want to **receive job alerts via Telegram** | - Subscribe via Telegram bot<br>- Receive job alerts<br>- Unsubscribe command |
| US-19 | As a **Job Seeker**, I want **personalised job recommendations** | - Recommendation feed<br>- Based on history and skills<br>- Refreshable |
| US-20 | As a **User**, I want to **use the platform in Vietnamese or English** | - Language selector<br>- All UI translated<br>- Persisted preference |
| US-21 | As a **User**, I want to **login using Google or Facebook** | - Social login buttons<br>- OAuth flow<br>- Account linking |
| US-22 | As a **Job Seeker**, I want to **build a CV from my profile** so that it is always current | - One CV assembled live from the profile<br>- CV-only entries promotable into the profile<br>- PDF, JSON and Markdown export |
| US-23 | As a **candidate or recruiter**, I want to **use the platform through an AI agent** so that I can act without the web UI | - OAuth 2.1 sign-in for MCP clients<br>- Typed tools, resources and prompts<br>- No Admin access |
| US-24 | As a **Recruiter**, I want to **collaborate with my team on one application** so that we act on a shared record | - Hiring teams with roles<br>- Assignments<br>- Threaded notes with mentions<br>- Pipeline stages |
| US-25 | As a **Recruiter**, I want to **track tasks and checklists** so that follow-ups are not lost | - Assignable tasks with due dates<br>- Checklist items<br>- Stage templates<br>- My-task queue |
| US-26 | As a **candidate or recruiter**, I want to **exchange email per application** so that the conversation stays in one place | - Inbox/outbox thread per application<br>- Reply-to threading<br>- One-year retention |
| US-27 | As a **Recruiter**, I want to **schedule, reschedule and cancel interviews** so that both sides share one calendar entry | - Interview create/update/cancel<br>- `.ics` download<br>- Timezone-aware display |

---

### 2.7 Use Case Diagram

The following Mermaid diagram illustrates the primary use cases for each actor type.

```mermaid
flowchart TB
    subgraph Actors["Actors"]
        JS["Job Seeker"]
        RC["Recruiter"]
        AD["Administrator"]
    end

    subgraph UseCases["Use Cases"]
        Reg["Register"]
        Login["Login"]
        ResetPwd["Reset Password (Forgot Password)"]
        Search["Search Jobs"]
        ViewJob["View Job Details"]
        Apply["Apply for Job"]
        ViewApps["View Applications"]
        PostJob["Post Job"]
        EditJob["Edit Job"]
        ManageApps["Manage Applications"]
        Company["Manage Company Profile"]
        ModerateJobs["Moderate Jobs"]
        ManageUsers["Manage Users"]
        ViewStats["View Statistics"]
        AI["AI Job Copilot (NICE)"]
        Resume["Resume Scoring (NICE)"]
        Telegram["Telegram Alerts (NICE)"]
        Social["Social Login (NICE)"]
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

**End of Part 2**

---