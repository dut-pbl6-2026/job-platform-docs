# Software Requirements Specification (SRS)

[English](10-appendices.md) | [Tiếng Việt](../vi/10-appendices.vi.md)

## Vietnam Job Platform - Microservices Architecture

**Version:** 1.0  
**Date:** August 17, 2026  
**Project:** Vietnam Job Platform (Nền tảng việc làm Việt Nam)  

---

## Part 10: Appendices

### 10.1 Overview

This section contains supplementary information that supports the main body of the SRS. The appendices provide detailed reference material, including glossaries, diagrams, templates, and additional documentation that may be referenced throughout the document.

```mermaid
flowchart LR
    subgraph Appendices["Appendices"]
        A["Appendix A: Glossary"]
        B["Appendix B: Team Responsibility Matrix"]
        C["Appendix C: Timeline (Gantt Chart)"]
        D["Appendix D: API Specifications"]
        E["Appendix E: Database Schema"]
        F["Appendix F: Testing Template"]
        G["Appendix G: Deployment Checklist"]
        H["Appendix H: Version History"]
    end
```

---

## Appendix A: Glossary

This appendix defines technical terms, acronyms, and domain-specific terminology used throughout the SRS.

### A.1 Technical Terms

| Term | Definition |
|:-----|:-----------|
| **ACID** | Atomicity, Consistency, Isolation, Durability – properties ensuring reliable database transactions |
| **API** | Application Programming Interface – a set of rules for building and interacting with software applications |
| **Circuit Breaker** | A design pattern that prevents repeated failures by stopping requests to a failing service |
| **CORS** | Cross-Origin Resource Sharing – a mechanism that allows restricted resources to be requested from another domain |
| **CRUD** | Create, Read, Update, Delete – the four basic operations for persistent storage |
| **DTO** | Data Transfer Object – an object that carries data between processes |
| **Event-Driven Architecture** | A software architecture pattern where system components communicate through events |
| **FCM** | Firebase Cloud Messaging – a cross-platform messaging solution for push notifications |
| **HPA** | Horizontal Pod Autoscaler – a Kubernetes feature that automatically scales pod replicas |
| **JWT** | JSON Web Token – a compact, URL-safe token for securely transmitting information between parties |
| **KRaft** | Kafka Raft – the new consensus protocol used in Kafka 4.x, replacing ZooKeeper |
| **LTS** | Long Term Support – a release with extended support and maintenance |
| **MCP** | Model Context Protocol – an open protocol that standardizes how AI agents discover and call tools, resources and prompts exposed by a server |
| **Microservices** | An architectural style that structures an application as a collection of loosely coupled services |
| **Multirepo** | A development strategy using multiple independent repositories, each containing a single project or service |
| **OAuth 2.1** | The authorization framework used by MCP clients: authorization code with PKCE, short-lived access tokens and rotating refresh tokens |
| **Outbox** | Transactional outbox pattern – domain changes and their events are written in one database transaction, then published reliably |
| **PKCE** | Proof Key for Code Exchange – binds an authorization code to the client that requested it using a hashed verifier |
| **RAG** | Retrieval-Augmented Generation – an AI technique that retrieves relevant documents to augment LLM responses |
| **RBAC** | Role-Based Access Control – a method of restricting system access based on user roles |
| **REST** | Representational State Transfer – an architectural style for designing networked applications |
| **SLA** | Service Level Agreement – a commitment to maintain a certain level of service |
| **SPA** | Single Page Application – a web application that loads a single HTML page and dynamically updates content |
| **TLS** | Transport Layer Security – a cryptographic protocol for secure communication over a network |
| **TTL** | Time-To-Live – a mechanism that limits the lifespan of data in a system |
| **Typst** | A markup-based typesetting system used to render CV documents to PDF, SVG and HTML |
| **VM** | Virtual Machine – a software-based emulation of a physical computer |
| **WebSocket** | A communication protocol providing full-duplex communication channels over a single TCP connection |
| **YARP** | Yet Another Reverse Proxy – a reverse proxy library for .NET |

### A.2 Domain Terms

| Term | Definition |
|:-----|:-----------|
| **Applicant** | A job seeker who has submitted an application for a job |
| **Application** | A formal request submitted by a job seeker for a specific job posting |
| **CV / Resume** | A document summarising a person's education, work experience, and skills |
| **Job Listing** | A published job opening with details about the position and requirements |
| **Job Seeker** | A user searching for employment opportunities on the platform |
| **Recruiter** | A user representing a company who posts jobs and manages applications |
| **Administrator** | A user with elevated privileges for managing the platform |

### A.3 Acronyms

| Acronym | Full Form |
|:--------|:----------|
| API | Application Programming Interface |
| CI/CD | Continuous Integration / Continuous Deployment |
| CORS | Cross-Origin Resource Sharing |
| CRUD | Create, Read, Update, Delete |
| DCR | Dynamic Client Registration |
| DTO | Data Transfer Object |
| FCM | Firebase Cloud Messaging |
| HPA | Horizontal Pod Autoscaler |
| ICS | iCalendar – the `.ics` calendar file format |
| JWT | JSON Web Token |
| K8s | Kubernetes |
| LLM | Large Language Model |
| LTS | Long Term Support |
| MCP | Model Context Protocol |
| OAuth 2.1 | OAuth Authorization Framework, version 2.1 |
| ORM | Object-Relational Mapping |
| PKCE | Proof Key for Code Exchange |
| QA | Quality Assurance |
| RAG | Retrieval-Augmented Generation |
| RBAC | Role-Based Access Control |
| REST | Representational State Transfer |
| SPA | Single Page Application |
| SRS | Software Requirements Specification |
| TLS | Transport Layer Security |
| TTL | Time-To-Live |
| UI | User Interface |
| UX | User Experience |
| VM | Virtual Machine |
| WOW | Factor for bonus points (not an acronym) |
| YARP | Yet Another Reverse Proxy |

---

## Appendix B: Team Responsibility Matrix

This appendix provides a detailed breakdown of team member responsibilities across the 16-week project.

### B.1 Team Member Overview

| Code | Member | Role | Primary Skills | Responsibilities |
|:-----|:-------|:-----|:---------------|:-----------------|
| **TM1** | **Nguyen Van Hoai** | Backend Lead + DevOps | Backend development, DevOps, Infrastructure | Auth Service, API Gateway, Docker, Kafka, CI/CD, Monitoring, Deployment |
| **TM2** | **Nguyen Chi Thanh** | Backend + Search + AI | Backend, Search, Data, AI | Job Service, Search Service, Crawler, Elasticsearch, AI Service |
| **TM3** | **Nguyen Chi Bao** | Frontend Web (React) | React, TypeScript, UI/UX | Web application, Admin Panel, API integration, UI/UX |
| **TM4** | **Pham Minh Khoa** | Mobile (Flutter) + QA | Flutter, Mobile, Testing | Mobile application, Push notifications, Testing, Bug tracking |

### B.2 Weekly Assignment Matrix

| Week | TM1 – Nguyen Van Hoai | TM2 – Nguyen Chi Thanh | TM3 – Nguyen Chi Bao | TM4 – Pham Minh Khoa |
|:-----|:----|:----|:----|:----|
| 1 | Docker Compose, Auth Service, JWT | Data schema, Crawler setup, Initial crawl | React + Vite setup, Login/Register | Flutter setup, Theme, Login/Register |
| 2 | Kafka config, Job Service | Search Service, Crawl 200+ jobs | Job List, Job Detail, Pagination | Job List, Job Detail, Apply form |
| 3 | File Storage, Application Service | Profile Service, Application status | Upload CV, Profile page | Upload CV, Profile, History |
| 4 | API Gateway, CI/CD | Crawler (500+ jobs), Search sync | API via Gateway, Admin Panel | Mobile via Gateway, Notifications |
| 5 | Notification Service, Kafka events | Event consumers, Search optimisation | In-app notifications, UI/UX | Push notifications, UI/UX |
| 6 | Redis cache, Monitoring | Advanced search, Analytics | Search UI, Admin dashboard | Search filters, Performance |
| 7 | Role-based access, Security | Admin APIs, Tests | Admin UI, Charts | Dark mode, Accessibility |
| 8 | Production config, Deploy | Performance optimisation | Production build, SEO | Release build, App size |
| 9 | AI API integration | AI Service setup, RAG pipeline | Chat UI (prep) | Chat screen (prep) |
| 10 | AI support | RAG optimisation, Chat API | Chat UI, Context | Chat screen, Streams |
| 11 | Telegram Bot | Resume Scoring API, PDF parsing | Scoring UI, Suggestions | Scoring screen, Suggestions |
| 12 | Kubernetes (optional) | Vector search (optional) | Recommendations UI | Recommendations screen |
| 13 | Performance tests | Bug fixing | UI polish | Bug fixes, Polish |
| 14 | Integration tests | Performance tests | Cross-browser tests | Mobile tests (iOS/Android) |
| 15 | Staging deployment | Data sync | User testing feedback | App store submission |
| 16 | Final report, Presentation | Documentation, Bug fixes | Video demo, Slides | Video demo, Slides |

### B.3 Skills Development Plan

| Team Member | Skills to Learn | Resources |
|:------------|:----------------|:----------|
| **TM1 – Nguyen Van Hoai** | .NET 10 LTS, YARP, Docker, Kafka, Kubernetes | .NET documentation, Docker docs |
| **TM2 – Nguyen Chi Thanh** | .NET 10 LTS, Elasticsearch, Scrapy, AI/LangChain | Elasticsearch guide, Scrapy tutorial |
| **TM3 – Nguyen Chi Bao** | React 19, Vite, Tailwind, React Query | React docs, Vite guide |
| **TM4 – Pham Minh Khoa** | Flutter, Firebase, Push notifications | Flutter docs, Firebase guide |

---

## Appendix C: Timeline (Gantt Chart)

This appendix provides a visual representation of the 16-week project timeline.

```mermaid
gantt
    title 16-Week Project Timeline
    dateFormat YYYY-MM-DD
    axisFormat %b %d

    section Phase 1: Core Foundation
    Week 1 - Setup & Auth           :a1, 2026-08-17, 7d
    Week 2 - Job & Search           :a2, after a1, 7d
    Week 3 - Application & Profile  :a3, after a2, 7d
    Week 4 - Gateway & Crawler      :a4, after a3, 7d

    section Phase 2: Enhanced Experience
    Week 5 - Notification & Kafka   :a5, after a4, 7d
    Week 6 - Advanced Search        :a6, after a5, 7d
    Week 7 - Admin & Roles          :a7, after a6, 7d
    Week 8 - Monitoring & CI/CD     :a8, after a7, 7d

    section Phase 3: WOW Factor
    Week 9-10 - AI Job Copilot      :a9, after a8, 14d
    Week 11 - Resume Scoring        :a10, after a9, 7d
    Week 12 - Telegram Bot          :a11, after a10, 7d
    Week 13 - Recommendations       :a12, after a11, 7d

    section Phase 4: Testing & Deployment
    Week 14 - System Testing        :a13, after a12, 7d
    Week 15 - Staging & User Testing:a14, after a13, 7d
    Week 16 - Final Presentation    :a15, after a14, 7d
```

### C.1 Milestone Summary

| Milestone | Week | Description | Deliverable |
|:----------|:-----|:------------|:------------|
| M1 | 4 | Phase 1 Complete | 100% MUST HAVE features done |
| M2 | 8 | Phase 2 Complete | 100% SHOULD HAVE features done |
| M3 | 10 | AI Copilot Complete | Chatbot functioning |
| M4 | 13 | Phase 3 Complete | WOW features implemented |
| M5 | 14 | Testing Complete | Test report delivered |
| M6 | 15 | Staging Live | User testing completed |
| M7 | 16 | Project Complete | Final presentation and report |

---

## Appendix D: API Specifications

This appendix provides the API specifications for all services. Complete OpenAPI/Swagger documentation will be generated during development.

### D.1 API Endpoint Summary

| Service | Endpoint | Method | Description | Priority |
|:--------|:---------|:-------|:------------|:----------|
| **Auth** | `/api/auth/register` | POST | User registration | MUST |
| **Auth** | `/api/auth/login` | POST | User login | MUST |
| **Auth** | `/api/auth/refresh` | POST | Refresh JWT token | MUST |
| **Auth** | `/api/auth/logout` | POST | User logout | MUST |
| **Auth** | `/api/auth/me` | GET | Current user profile | MUST |
| **Auth** | `/api/auth/forgot-password` | POST | Request password reset (15-min TTL, one-time, 5/IP/hour) | MUST |
| **Auth** | `/api/auth/reset-password` | POST | Reset password with token | MUST |
| **Auth** | `/api/auth/register-company` | POST | Company self-serve sign-up (work email verification required) | MUST |
| **Auth** | `/api/auth/verify-email` | POST | Verify company sign-up email; creates admin and Company, or a join request when the domain is already held; in the race case deletes the pending sign-up and sends the fixed notice (single use, 24 h) | MUST |
| **Company** | `/api/companies` | POST | Create Company; `409 ACCOUNT_ALREADY_HAS_COMPANY` for a Recruiter who already has one (AUTH-01-06) | MUST |
| **Company** | `/api/companies/{id}` | GET | Company details | MUST |
| **Company** | `/api/companies` | GET | List / search Companies | MUST |
| **Company** | `/api/companies/mine` | GET | Signed-in Recruiter's Company plus `isCompanyAdmin` (creator only); `404` when unlinked | MUST |
| **Company** | `/api/companies/{id}/jobs` | GET | Public Company page: `Active` jobs of the Company, 0-based paging | MUST |
| **Company** | `/api/companies/{id}` | PUT | Update Company (owner Recruiter only; `logoUrl` is a URL string, no upload) | NICE (extension: US-07b manage company profile) |
| **Company** | `/api/companies/{id}/invite-codes` | POST | Issue recruiter invite code bound to one email to join an existing Company (creator only; plain code returned once) | MUST |
| **Internal (job-svc)** | `/api/internal/invite-codes/check`, `/redeem`, `/{id}/release` | POST | Invite-code check and redeem (`{ code, email }`) and release for auth-svc; bearer `JOB_INTERNAL_TOKEN_FOR_AUTH`; not gateway-routed | MUST |
| **Internal (job-svc)** | `/api/internal/companies` | POST | Create the Company for a company sign-up whose domain no verified Company holds (auth-svc only; `emailDomain`); bearer `JOB_INTERNAL_TOKEN_FOR_AUTH`; not gateway-routed | MUST |
| **Company** | `/api/companies/{id}/join-requests` | GET | List the Company's join requests (admin only) | MUST |
| **Company** | `/api/companies/{id}/join-requests/{requestId}/approve`, `/reject` | POST | Company admin approves or rejects a join request (AUTH-01-12) | MUST |
| **Company** | `/api/companies/me/join-request`, `/escalate` | GET, POST | Requester sees the join-request status; escalates once to support after expiry (AUTH-01-13, AUTH-01-14) | MUST |
| **Internal (job-svc)** | `/api/internal/companies/domain-match`, `/api/internal/companies/availability`, `/api/internal/company-join-requests` | POST | Domain check, company name and tax code availability (every sign-up and at verification), and join-request creation for auth-svc; bearer `JOB_INTERNAL_TOKEN_FOR_AUTH`; not gateway-routed | MUST |
| **Internal (job-svc)** | `/api/internal/company-join-requests/{id}/support-decision` | POST | Platform-support decision on an escalated join request; internal bearer token; not gateway-routed | MUST |
| **Internal (auth-svc)** | `/api/internal/users/{userId}/link-company` | POST | Set a user's Recruiter role and Company on admin or support approval; called only by job-svc; own internal bearer token; not gateway-routed | MUST |
| **Job** | `/api/jobs` | POST | Create job | MUST |
| **Job** | `/api/jobs/recruiter` | GET | Get recruiter's jobs | MUST |
| **Job** | `/api/jobs/{id}` | PUT | Update job | MUST |
| **Job** | `/api/jobs/{id}` | DELETE | Delete job | MUST |
| **Job** | `/api/jobs/{id}` | GET | Get job details | MUST |
| **Job** | `/api/jobs/recommended` | GET | Personal job recommendations (job seeker) | NICE |
| **Job** | `/api/categories` | GET | Get job categories | MUST |
| **Search** | `/api/search/jobs` | GET | Search jobs | MUST |
| **Search** | `/api/search/suggest` | GET | Autocomplete suggestions | MUST |
| **Internal (search-svc)** | `/api/search/index`, `/api/search/bulk-index`, `/api/search/index/{id}` | POST, POST, DELETE | Index writes for the ops reindex script only (`X-Internal-Token` = `SEARCH_INDEX_TOKEN`); job events reach the index over Kafka, gateway route is anonymous so the token is the only barrier | MUST |
| **Application** | `/api/applications` | POST | Apply for job | MUST |
| **Application** | `/api/applications/me` | GET | Applicant's history | MUST |
| **Application** | `/api/applications/{id}` | GET | Application details | MUST |
| **Application** | `/api/applications/job/{jobId}` | GET | Job applications (recruiter) | MUST |
| **Application** | `/api/applications/{id}/status` | PUT | Update application status | MUST |
| **Profile** | `/api/profiles/me` | PUT | Update profile | MUST |
| **Profile** | `/api/profiles/me` | GET | Get profile | MUST |
| **Profile** | `/api/profiles/{userId}` | GET | Get public profile | MUST |
| **Profile** | `/api/profiles/skills` | POST | Add skill | MUST |
| **Profile** | `/api/profiles/experiences` | POST | Add work experience | MUST |
| **Profile** | `/api/profiles/educations` | POST | Add education | MUST |
| **Notification** | `/api/notifications/history` | GET | Notification history | SHOULD |
| **Admin** | `/api/admin/users` | GET | User management | SHOULD |
| **Admin** | `/api/admin/jobs` | GET | Jobs by status (e.g. `?status=Deleted` for taken-down jobs) | SHOULD |
| **Admin** | `/api/admin/jobs/{id}/takedown` | POST | Take a job down with a required reason (max 500); sets `Deleted`, stores the moderation audit, queues `job.deleted` | SHOULD |
| **Admin** | `/api/admin/jobs/{id}/restore` | POST | Restore a job taken down by moderation; sets `Active`, clears the audit, queues `job.updated` | SHOULD |
| **Admin** | `/api/admin/categories` | POST | Create category | SHOULD |
| **Admin** | `/api/admin/stats` | GET | Platform statistics | SHOULD |
| **Admin** | `/api/health` | GET | System health (gateway aggregate) | SHOULD |
| **AI** | `/api/ai/chat` | POST | AI chatbot (context 20 msgs / 8000 tokens, streaming, 512 tokens, 20 req/h) | NICE |
| **AI** | `/api/ai/session` | POST | Create chat session | NICE |
| **AI** | `/api/ai/session/{sessionId}` | DELETE | Delete chat session | NICE |
| **AI** | `/api/ai/session/{sessionId}/history` | GET | Session history | NICE |
| **AI** | `/api/ai/score-resume` | POST | Resume scoring (app-svc scoring token, or `Recruiter`/`Admin`; candidates `403`) | NICE |
| **Crawler** | `/api/crawler/trigger` | POST | Trigger crawl manually (Admin) | MUST |
| **Crawler** | `/api/crawler/status` | GET | Crawl status + fallback errors | MUST |
| **MCP** | `/mcp` | POST | Streamable HTTP MCP endpoint (OAuth bearer, no Admin surface) | SHOULD |
| **OAuth** | `/.well-known/oauth-authorization-server` | GET | Authorization-server metadata (RFC 8414) | SHOULD |
| **OAuth** | `/oauth/register` | POST | Dynamic client registration | SHOULD |
| **OAuth** | `/oauth/authorize`, `/oauth/token` | GET, POST | PKCE consent, code/refresh tokens, token exchange | SHOULD |
| **CV** | `/api/cv`, `/api/cv/export` | GET, PUT | Assembled CV and PDF/JSON/Markdown export | SHOULD |
| **CV** | `/api/cv/supplements[/{id}[/promote]]` | POST, PUT, DELETE | CV-only entries and promotion into the profile | SHOULD |
| **Collaboration** | `/api/applications/{id}/notes|assignments|tasks` | GET, POST, PUT, DELETE | Threaded notes, assignments and tasks | SHOULD |
| **Collaboration** | `/api/jobs/{id}/hiring-teams|pipeline-stages|checklist-templates` | GET, POST, PUT, DELETE | Hiring teams, pipeline stages and templates | SHOULD |
| **Tasks** | `/api/tasks/mine`, `/api/checklist/{id}/toggle` | GET, PUT | Personal task queue and checklist toggling | SHOULD |
| **Email** | `/api/notifications/email/threads[/{id}[/reply]]` | GET, POST | Inbox threads and reply | SHOULD |
| **Email** | `/api/internal/email/inbound` | POST | Signed provider webhook | SHOULD |
| **Interviews** | `/api/interviews[/{id}[/ics]]` | GET, POST, PUT | Interview lifecycle and `.ics` download | SHOULD |

---

## Appendix E: Database Schema

This appendix provides the database schema for all services following the database-per-service pattern.

### E.1 Auth Database (auth_db)

| Table | Columns | Description |
|:------|:--------|:------------|
| **users** | id (UUID, PK), email (unique), password_hash, full_name, role, company_id (FK → companies.id, nullable; set once for a Recruiter), is_active, created_at, updated_at | User account information; Recruiter belongs to one Company |
| **refresh_tokens** | id (UUID, PK), user_id (FK), token_hash (SHA-256, unique), expiry_date (absolute TTL 7 days, 30 days if rememberMe, indexed), is_revoked, created_at | Refresh tokens for JWT rotation; daily purge cron |
| **password_reset_tokens** | id (UUID, PK), user_id (FK), token_hash (SHA-256, unique), expiry_date (TTL 15 min, indexed), is_used, created_at | Password reset tokens (one-time) |
| **pending_company_signups** | id (UUID, PK), company_name, tax_code (nullable), email, password_hash, token_hash (SHA-256, unique), full_name, expiry_date (created_at + 24 h, indexed), created_at | Company sign-up waiting for email verification (AUTH-01-10, AUTH-01-11); deleted on verification, on a later sign-up for the same email (including a notice-case sign-up, AUTH-01-10), or on expiry |
| **companies** | id (UUID, PK), name (unique), tax_code (unique, nullable), verified (bool, default false), email_domain (unique, nullable), logo_url, website, description, address, industry, size, created_by (FK → users.id, Recruiter owner and Company Admin; other recruiters are members), created_at, updated_at | Company profile; one Company has many Users and many Jobs |

### E.2 Job Database (job_db)

| Table | Columns | Description |
|:------|:--------|:------------|
| **categories** | id (UUID, PK), name (unique), description, created_at | Job categories |
| **companies** | id (UUID, PK), name (unique), tax_code (unique, nullable), verified (bool, default false), email_domain (unique, nullable), logo_url, website, description, address, industry, size, created_by (FK → users.id, Recruiter owner and Company Admin; other recruiters are members), created_at, updated_at | Company profile (normalized, replaces free-text company) |
| **invite_codes** | id (UUID, PK), company_id (FK → companies.id), code_hash (SHA-256 hex, unique), email (normalised, bound address), created_by (FK → users.id), expires_at, used_at (nullable), status (Active, Revoked), revoked_at (nullable), revoke_reason (nullable, ADMIN_CHANGED), created_at | Recruiter invite codes (AUTH-01-09, AUTH-01-15); bound to one email; single use, 7-day expiry; unused codes revoked when a new admin is approved (AUTH-01-14) |
| **company_join_requests** | id (UUID, PK), company_id (FK → companies.id), user_id (FK → users.id, unique), status (Pending, Approved, Rejected, Expired, Escalated, SupportApproved, SupportRejected), expires_at (created_at + COMPANY_JOIN_REQUEST_TTL_DAYS, indexed), decided_by (FK → users.id, nullable), decided_at, decision_reason, requester_email (≤256, nullable), requester_name (≤128, nullable), version (optimistic concurrency), created_at, updated_at | Same-domain sign-up waiting for the Company admin or support (AUTH-01-12 to AUTH-01-14) |
| **jobs** | id (UUID, PK), title, description, company_id (FK → companies.id), location, salary_min, salary_max, salary_currency, category_id (FK), requirements, benefits, employment_type, experience_level, recruiter_id, status (Active, Closed or Deleted; legacy Pending/Rejected rows were migrated), moderation_reason (nullable), moderated_by (nullable, FK → users.id), moderated_at (nullable), view_count, created_at, updated_at | Job postings; `company` free-text deprecated → replaced by `company_id`; jobs publish `Active` immediately |
| **saved_jobs** | id (UUID, PK), user_id, job_id (FK), saved_at | Jobs saved by users |

### E.3 Application Database (app_db)

| Table | Columns | Description |
|:------|:--------|:------------|
| **applications** | id (UUID, PK), job_id, applicant_id, cover_letter, cv_url, status, recruiter_notes, score, created_at, updated_at | Job applications |
| **status_history** | id (UUID, PK), application_id (FK), status, note, changed_by, changed_at | Application status change history |

### E.4 Profile Database (profile_db)

| Table | Columns | Description |
|:------|:--------|:------------|
| **profiles** | id (UUID, PK), user_id (unique), full_name, phone, address, headline, summary, avatar_url, date_of_birth, created_at, updated_at | User profiles |
| **skills** | id (UUID, PK), profile_id (FK), name, proficiency (1-5), years_of_experience, created_at, updated_at | User skills |
| **work_experience** | id (UUID, PK), profile_id (FK), company, title, start_date, end_date, is_current, description, created_at, updated_at | Work experience |
| **education** | id (UUID, PK), profile_id (FK), institution, degree, field, start_date, end_date, grade, created_at, updated_at | Education history |

### E.5 Notification Database (notif_db)

| Table | Columns | Description |
|:------|:--------|:------------|
| **notifications** | id (UUID, PK), user_id, type, channel, subject, body, status, sent_at, error_message, created_at | Notification records |
| **email_logs** | id (UUID, PK), recipient_email, subject, template_name, status, sent_at, error_message, created_at | Email delivery logs |
| **user_preferences** | id (UUID, PK), user_id (unique), email_notifications_enabled, marketing_emails_enabled, created_at, updated_at | User notification preferences |

### E.6 V2.0 Schema Additions (MCP Platform)

These tables extend the databases in E.1-E.5 for the v2.0 surfaces (SRS Part 11).

| Database | New tables | Purpose |
|:---|:---|:---|
| `auth_db` | `oauth_clients`, `oauth_authorization_codes`, `oauth_consents`, `oauth_refresh_tokens`, `oauth_audit_log` | OAuth 2.1 server state, consents and audit for MCP clients |
| `profile_db` | `projects`, `certifications`, `languages`, `awards`, `volunteer_experiences`, `publications`, `custom_sections`, `custom_section_entries`, `profile_links`, `cv_documents`, `cv_supplements` | Extensible profile sections and the CV aggregate |
| `app_db` | `hiring_teams`, `hiring_team_members`, `application_assignments`, `application_notes`, `note_mentions`, `pipeline_stages`, `recruiter_tasks`, `checklist_items`, `stage_checklist_templates`, `stage_checklist_template_items` | Recruiter collaboration, pipeline and task tracking |
| `notif_db` | `email_threads`, `email_messages`, `email_attachments`, `email_outbox`, `inbound_email_receipts` | Email threads, inbound idempotency and the durable outbox |
| `mcp_db` | `tool_audit`, `idempotency_keys` | MCP tool-call audit and request idempotency |

---

## Appendix F: Testing Template

This appendix provides templates for test cases and test reporting.

### F.1 Test Case Template

| Field | Description | Example |
|:------|:------------|:--------|
| **Test ID** | Unique identifier | TC-AUTH-001 |
| **Requirement ID** | Linked requirement | AUTH-01-02 |
| **Test Description** | What is being tested | User login with valid credentials |
| **Preconditions** | Setup required | User account exists |
| **Test Steps** | Step-by-step instructions | 1. Navigate to login page<br>2. Enter valid email<br>3. Enter valid password<br>4. Click submit |
| **Expected Result** | Expected outcome | User is redirected to dashboard, JWT received |
| **Actual Result** | Observed outcome | Pass/Fail |
| **Status** | Pass/Fail/Blocked | Pass |
| **Comments** | Additional notes | - |

### F.2 Test Report Template

| Section | Content |
|:--------|:--------|
| **Project** | Vietnam Job Platform |
| **Test Date** | Week 14 (November 2026) |
| **Tester** | Team Name |
| **Total Test Cases** | Number of test cases executed |
| **Passed** | Number passed |
| **Failed** | Number failed |
| **Blocked** | Number blocked |
| **Pass Rate** | Percentage (pass / total * 100) |
| **Summary** | Brief description of testing outcomes |
| **Critical Issues** | List of critical failures |
| **Recommendations** | Actions for improvement |

---

## Appendix G: Deployment Checklist

This appendix provides checklists for staging and production deployment.

### G.1 Staging Deployment Checklist

| Task | Status | Owner |
|:-----|:-------|:------|
| All services built successfully | [ ] | CI/CD |
| All unit tests passed | [ ] | CI/CD |
| Docker images built and tagged | [ ] | CI/CD |
| Images pushed to registry | [ ] | CI/CD |
| Staging environment provisioned | [ ] | TM1 |
| Services deployed to staging | [ ] | TM1 |
| Database migrations applied | [ ] | TM1 |
| Search index created | [ ] | TM2 |
| Sample data loaded | [ ] | TM2 |
| Smoke tests passed | [ ] | All |
| Health checks passing | [ ] | TM1 |
| Monitoring configured | [ ] | TM1 |
| Logging enabled | [ ] | TM1 |
| API documentation updated | [ ] | TM2 |
| User testing initiated | [ ] | All |

### G.2 Production Deployment Checklist

| Task | Status | Owner |
|:-----|:-------|:------|
| Staging validation complete | [ ] | All |
| Production environment provisioned | [ ] | TM1 |
| Database backup created (if applicable) | [ ] | TM1 |
| Services deployed to production | [ ] | TM1 |
| Database migrations applied | [ ] | TM1 |
| Search index synchronised | [ ] | TM2 |
| SSL/TLS configured | [ ] | TM1 |
| Domain pointed to production | [ ] | TM1 |
| Health checks passing | [ ] | TM1 |
| Monitoring active | [ ] | TM1 |
| Logging configured | [ ] | TM1 |
| CI/CD pipeline configured for production | [ ] | TM1 |
| Rollback plan documented | [ ] | TM1 |

### G.3 Rollback Checklist

| Step | Description | Owner |
|:-----|:------------|:------|
| 1 | Identify issue and severity | All |
| 2 | Notify team and stakeholders | TM1 |
| 3 | Revert to previous version | TM1 |
| 4 | Verify service health | TM1 |
| 5 | Validate data integrity | TM2 |
| 6 | Monitor for resolution | TM1 |
| 7 | Document incident | All |

---

## Appendix H: Version History

This appendix tracks all revisions made to the SRS document.

| Version | Date | Author | Changes | Status |
|:--------|:-----|:-------|:--------|:-------|
| 1.0 | 2026-08-17 | Development Team | Initial version created | Draft |
| 1.1 | 2026-08-17 | Development Team | Revised Parts 1-2 to remove technology-specific references | Draft |
| 1.2 | 2026-08-17 | Development Team | Revised Part 3 to remove implementation code | Draft |
| 1.3 | 2026-08-17 | Development Team | Added Parts 4-10 | Draft |

### H.1 Change Log

| Change ID | Date | Description | Affected Section |
|:----------|:-----|:------------|:-----------------|
| CHG-001 | 2026-08-17 | Removed technology-specific references from product scope | 1.4.1 |
| CHG-002 | 2026-08-17 | Removed YAML/JSON code blocks from requirements | 3.2-3.13 |
| CHG-003 | 2026-08-17 | Replaced SQL scripts with data model descriptions | 3.2-3.6 |
| CHG-004 | 2026-08-17 | Removed technology names from architecture diagrams | 2.1.2 |
| CHG-005 | 2026-08-17 | Added reference to Part 9 for zero-cost infrastructure | 2.4.3 |
| CHG-006 | 2026-08-17 | Added Social Login as Nice to Have user story | 2.6.3 |
| CHG-007 | 2026-11-01 | Deploy target set to a single Azure VM (Azure for Students credit); health/readiness and logging (PBL6-49), gateway route policies (PBL6-44), optional SonarCloud CI (PBL6-50) | 2.3, 2.4.3, 3.13, 4.11, 6 (REL-06), 8.6, 8.8.2, 9; 2026-11-01 update: Terraform + manual CD (PBL6-83), GHCR publishing (PBL6-84), static IP cost (9.3-9.4, 9.7.4) |

---

**End of Part 10**

---

## SRS Document Complete

This concludes the Software Requirements Specification for the Vietnam Job Platform. The document is organised into 10 parts:

| Part | Title | Status |
|:-----|:------|:-------|
| 1 | Introduction | Complete |
| 2 | Overall Description | Complete |
| 3 | Functional Requirements - MUST HAVE | Complete |
| 4 | Functional Requirements - SHOULD HAVE | Complete |
| 5 | Functional Requirements - NICE TO HAVE | Complete |
| 6 | Non-Functional Requirements | Complete |
| 7 | External Interface Requirements | Complete |
| 8 | System Architecture | Complete |
| 9 | Infrastructure and Cost Analysis | Complete |
| 10 | Appendices | Complete |

---

**Document Information:**

| Attribute | Value |
|:----------|:------|
| **Document Title** | Software Requirements Specification - Vietnam Job Platform |
| **Version** | 1.0 |
| **Date** | August 17, 2026 |
| **Project** | Vietnam Job Platform (Nền tảng việc làm Việt Nam) |
| **Project Duration** | 16 weeks (August 17 - December 6, 2026) |
| **Team Size** | 4 members (TM1-TM4) |
| **Document Status** | Draft (Ready for Review) |