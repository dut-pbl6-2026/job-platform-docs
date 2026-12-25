# Software Requirements Specification (SRS)

[English](6-nfr.md) | [Tiếng Việt](../vi/6-nfr.vi.md)

## Vietnam Job Platform - Microservices Architecture

**Version:** 1.0  
**Date:** August 17, 2026  
**Project:** Vietnam Job Platform (Nền tảng việc làm Việt Nam)  

---

## Part 6: Non-Functional Requirements

### 6.1 Overview

This section documents all non-functional requirements for the Vietnam Job Platform. These requirements define the quality attributes, performance characteristics, and constraints that the system must satisfy. Unlike functional requirements, which specify *what* the system does, non-functional requirements specify *how well* the system does it.

Non-functional requirements are grouped into the following categories:

```mermaid
flowchart TB
    subgraph NFR["Non-Functional Requirements"]
        PERF["Performance"]
        SEC["Security"]
        USAB["Usability"]
        REL["Reliability"]
        SCAL["Scalability"]
        MAINT["Maintainability"]
        PORT["Portability"]
        COMP["Compliance"]
    end
```

---

### 6.2 Performance Requirements

Performance requirements define the system's responsiveness, throughput, and resource utilisation under specified conditions.

| ID | Requirement | Acceptance Criteria | Priority |
|:---|:------------|:-------------------|:----------|
| PERF-01 | The system shall respond to API requests within acceptable time limits | - 95% of requests complete within 500ms<br>- 99% of requests complete within 1000ms<br>- Response time measured at API Gateway<br>- Exception: `POST /api/auth/login` is governed by PERF-01a | MUST |
| PERF-01a | Login latency is bounded by password hashing (BCrypt, work factor 12, ~0.25 s CPU per login) | - At 25 concurrent login requests: 95% complete within 1000ms<br>- At 100 concurrent login requests: no SLO; the measured p95 is recorded as a capacity limit (about 35 logins per second on a 12-core host)<br>- Measured at API Gateway with k6 on the reference environment | MUST |
| PERF-02 | The system shall handle search queries efficiently | - 95% of search queries complete within 200ms<br>- 99% of search queries complete within 500ms<br>- Measured from search service | SHOULD |
| PERF-03 | The system shall handle 100 RPS search load on the API Gateway | - **100 HTTP requests/second (RPS) sustained** on `GET /api/search/jobs` in job-search scenario (≈ 100 concurrent users with short think-time)<br>- **p95 < 500ms, p99 < 1000ms** measured at API Gateway, **error rate < 1%**<br>- **k6** scenario: ramp 0→100 RPS in 2 min, sustain 5 min, burst 200 RPS for 30s → graceful degrade (429, no crash)<br>- Weekly via **k6 + Grafana APM**; still guarantees **≥1,000 req/min** as minimum | MUST |
| PERF-04 | The web application shall load quickly | - First Contentful Paint (FCP) < 1.5 seconds<br>- Largest Contentful Paint (LCP) < 2.5 seconds<br>- Time to Interactive (TTI) < 3.0 seconds | SHOULD |
| PERF-05 | The mobile application shall be responsive | - App launches within 3 seconds (cold start)<br>- Screen transitions < 300ms<br>- Scrolling is smooth (60fps) | SHOULD |
| PERF-06 | The system shall use database connection pooling | - Connection pool size appropriate for expected load<br>- Connection timeout < 30 seconds<br>- No connection leaks | MUST |
| PERF-07 | The system shall utilise caching effectively | - Measured over **≥10,000 requests** under normal load (no DDoS, no mass flush), **continuous 15-minute window**<br>- Hit rate **>60% for `search:{query}`** (search results) and **>80% for `job:{id}`** (popular jobs) via Redis `INFO stats` + Search Service instrumentation, Grafana dashboard<br>- **Cache miss penalty** (p95 DB/ES fallback − cache hit) **< 200ms**<br>- Distinguish cold start (<40%) vs warmed (>60%); linked to `CACHE-01` TTLs (5 min search, 1h job) | SHOULD |
| PERF-08 | The system shall optimise file uploads | - File upload time < 5 seconds for 1MB file<br>- Upload progress indicator provided<br>- Chunked upload for large files (> 5MB) | NICE |

---

### 6.3 Security Requirements

Security requirements define how the system protects data, prevents unauthorised access, and maintains user privacy.

| ID | Requirement | Acceptance Criteria | Priority |
|:---|:------------|:-------------------|:----------|
| SEC-01 | The system shall authenticate all users before granting access | - Token-based authentication required for all protected endpoints<br>- Invalid tokens rejected<br>- Session timeout after inactivity (1 hour) | MUST |
| SEC-02 | The system shall authorise access based on user roles | - Role-based access control (RBAC) enforced<br>- Users cannot access resources outside their permissions<br>- Admin-only endpoints protected | MUST |
| SEC-03 | The system shall encrypt all passwords | - Passwords hashed using bcrypt or PBKDF2<br>- Salt used for each password<br>- Plain text passwords never stored | MUST |
| SEC-04 | The system shall use TLS for all communication | - TLS 1.2 or higher for all endpoints<br>- Valid SSL certificate<br>- Automatic redirect from HTTP to HTTPS | MUST |
| SEC-05 | The system shall protect against common web vulnerabilities | - SQL injection prevention (parameterised queries)<br>- XSS prevention (output encoding)<br>- CSRF protection (tokens)<br>- Input validation on all user inputs | MUST |
| SEC-06 | The system shall implement rate limiting | - Rate limiting per IP address<br>- Rate limiting per API key/user<br>- 100 requests per minute default limit | SHOULD |
| SEC-07 | The system shall provide audit logging | - Log all authentication attempts (success/failure)<br>- Log all authorisation failures<br>- Log all administrative actions | SHOULD |
| SEC-08 | The system shall protect sensitive data | - Sensitive fields (`profile.phone`, `profile.address`, `profile.date_of_birth`) encrypted at application layer with **AES-256-GCM** and per-record IV before DB write; key stored in **Secret Manager / Environment Variable**, rotated every 90 days<br>- Passwords are hashed only (bcrypt cost 12) — out of scope for this encryption; see SEC-03<br>- CVs stored on Object Storage with private ACL, accessed via **pre-signed URL TTL 1 hour** (see STORE-01-04); no public ACL<br>- API keys / secrets stored in **K8s Secret / Vault**, never committed or logged; via Secrets, not ConfigMaps | MUST |
| SEC-09 | The system shall implement secure session management | - Access JWT TTL **60 minutes**, signed with key from Secret Manager<br>- Refresh TTL **7 days** (default) / **30 days** if “Remember Me” (`REFRESH_TOKEN_TTL_DAYS` / `REFRESH_TOKEN_REMEMBER_ME_TTL_DAYS`), stored as **SHA-256 hash** with absolute `expiry_date`, indexed + daily purge<br>- Rotation: old refresh revoked on use; reuse detection → revoke entire family and force re-login<br>- Revoke on logout; password reset (AUTH-01-08) revokes all refresh tokens | MUST |
| SEC-10 | The system shall implement proper CORS policy | - CORS configured for trusted origins only<br>- Preflight requests handled correctly<br>- Cross-origin requests validated | MUST |

#### 6.3.1 Sensitive Data Classification (SEC-08 detail)

| Data | Location | Encryption at Rest | In Transit | Access Control |
|:-----|:---------|:-------------------|:-----------|:---------------|
| `profile.phone`, `profile.address`, `profile.date_of_birth` | `profile_db.profiles` | AES-256-GCM (application-layer, per-record IV) | TLS 1.2+ | Owner + Admin only; not in PublicProfileDTO |
| `users.email` | `auth_db.users` | Not encrypted (searchable); optional pseudonymization | TLS | Limited public |
| `users.password_hash` | `auth_db.users` | bcrypt cost 12 + salt | TLS | Never returned |
| `cv_url` (CV file) | Object Storage (R2) | Provider SSE + private ACL | TLS + pre-signed URL 1h | Applicant + owning recruiter only |
| `refresh_tokens.token_hash`, `password_reset_tokens.token_hash` | `auth_db` | SHA-256 hash (no plaintext) | TLS | Auth Service only |
| `API keys / secrets` | Secret Manager / K8s Secret | Vault encryption | TLS | Only required service |

**SEC-08 test criteria:** (1) Direct read of `profile_db.profiles.phone` is Base64 ciphertext, decryptable only with key from Secret Manager; (2) `GET /api/profiles/{userId}` public omits phone/address; (3) CV URL is pre-signed, unsigned access → 403; (4) No secret found in repo / logs.

---

### 6.4 Usability Requirements

Usability requirements define how easy and pleasant the system is for users to interact with.

| ID | Requirement | Acceptance Criteria | Priority |
|:---|:------------|:-------------------|:----------|
| USAB-01 | The system shall provide a consistent user experience | - Consistent navigation across all pages/screens<br>- Consistent terminology throughout<br>- Consistent visual style and branding | MUST |
| USAB-02 | The system shall provide clear error messages | - User-friendly error messages (not technical)<br>- Suggested actions to resolve errors<br>- Error messages in user's language | MUST |
| USAB-03 | The system shall provide feedback on user actions | - Loading indicators for async operations<br>- Success/confirmation messages<br>- Validation feedback in real-time | MUST |
| USAB-04 | The system shall be responsive on all devices | - Web application responsive (desktop, tablet, mobile)<br>- Touch-friendly interface on mobile<br>- Readable font sizes on all devices | MUST |
| USAB-05 | The system shall support accessible design | - WCAG 2.1 AA compliance (where practical)<br>- Keyboard navigation support<br>- Screen reader compatibility | NICE |
| USAB-06 | The system shall provide helpful onboarding | - New user guide or walkthrough<br>- Tooltips for key features<br>- Clear call-to-action buttons | SHOULD |
| USAB-07 | The system shall support efficient workflows | - Minimal clicks to complete tasks<br>- Keyboard shortcuts (web)<br>- Quick actions from search results | NICE |
| USAB-08 | The system shall provide intuitive navigation | - Clear navigation structure<br>- Breadcrumbs on web<br>- Bottom navigation on mobile | MUST |

---

### 6.5 Reliability Requirements

Reliability requirements define the system's stability, fault tolerance, and recovery capabilities.

| ID | Requirement | Acceptance Criteria | Priority |
|:---|:------------|:-------------------|:----------|
| REL-01 | The system shall maintain high availability | - Uptime > 99% during operating hours<br>- Scheduled maintenance < 2 hours per month<br>- No unscheduled downtime during demos | MUST |
| REL-02 | The system shall handle failures gracefully | - Service failures handled with graceful degradation<br>- User-facing error pages for critical failures<br>- Service recovery without manual intervention | SHOULD |
| REL-03 | The system shall implement circuit breakers | - Circuit breaker pattern for external service calls<br>- Fallback responses when circuit is open<br>- Automatic recovery when service becomes available | SHOULD |
| REL-04 | The system shall support data persistence | - Data persisted to database on all write operations<br>- No data loss on service restart<br>- Transaction support for data consistency | MUST |
| REL-05 | The system shall implement retry mechanisms | - Retry on transient failures (3 attempts)<br>- Exponential backoff between retries<br>- Configurable retry timeout | SHOULD |
| REL-06 | The system shall provide health check endpoints | - Cheap liveness endpoint per service: `GET /health` returns `{"status":"ok","service":"<name>"}`<br>- Readiness endpoint per service: `GET /health/ready` with dependency checks, HTTP 503 when unhealthy, no exception text leaked<br>- Aggregated health status via API Gateway<br>- Structured JSON logs (Serilog) with `X-Correlation-Id` propagation (accepted if at most 64 chars of letters/digits/`-`/`_`/`.`, else generated) and service-name enrichment; `/health` logged at Verbose<br>- Dashboard for health monitoring (see 8.6.5, PBL6-49) | SHOULD |
| REL-07 | The system shall implement error handling | - Exception handling in all layers<br>- User-friendly error pages (not stack traces)<br>- Error logging for diagnostics | MUST |
| REL-08 | The system shall support graceful shutdown | - In-flight requests completed on shutdown<br>- Connections closed properly<br>- Clean resource cleanup | SHOULD |

---

### 6.6 Scalability Requirements

Scalability requirements define the system's ability to handle growing loads and user bases.

| ID | Requirement | Acceptance Criteria | Priority |
|:---|:------------|:-------------------|:----------|
| SCAL-01 | The system shall support horizontal scaling | - Services can be scaled independently<br>- Stateless services for easy scaling<br>- Load balancing across instances | SHOULD |
| SCAL-02 | The system shall handle data growth | - Database can handle growth to 10,000+ jobs<br>- Search index can handle growth to 10,000+ jobs<br>- Storage can handle 5,000+ CV files | MUST |
| SCAL-03 | The system shall support caching at scale | - Distributed cache (Redis) for shared state<br>- Cache consistency across instances<br>- Cache invalidation on data changes | SHOULD |
| SCAL-04 | The system shall support database scalability | - Database connections pooled<br>- Query optimisation for large datasets<br>- Indexes on frequently queried fields | MUST |
| SCAL-05 | The system shall support elastic scaling (Nice to Have) | - Auto-scaling based on load metrics<br>- Horizontal Pod Autoscaling (Kubernetes)<br>- Scale-down during low traffic | NICE |

---

### 6.7 Maintainability Requirements

Maintainability requirements define how easy it is to update, modify, and extend the system.

| ID | Requirement | Acceptance Criteria | Priority |
|:---|:------------|:-------------------|:----------|
| MAINT-01 | The system shall follow clean architecture principles | - Separation of concerns (API, Business Logic, Data)<br>- Dependency inversion<br>- Services with clear boundaries | MUST |
| MAINT-02 | The system shall maintain code quality | - Code coverage > 70% (unit tests)<br>- Static code analysis passes<br>- Linting rules enforced | SHOULD |
| MAINT-03 | The system shall maintain documentation | - API documentation (Swagger/OpenAPI)<br>- Setup/installation guide<br>- Architectural documentation | MUST |
| MAINT-04 | The system shall support version control | - All source code in version control<br>- Feature branch workflow<br>- Pull request reviews | MUST |
| MAINT-05 | The system shall support CI/CD | - Automated builds on code push<br>- Automated tests on code push<br>- Automated deployments (staging/prod) | SHOULD |
| MAINT-06 | The system shall support logging | - Structured logging (JSON format)<br>- Configurable log levels<br>- Log aggregation and centralised access | SHOULD |
| MAINT-07 | The system shall support monitoring | - Performance metrics collection<br>- Error tracking and alerts<br>- Dashboard for monitoring | SHOULD |
| MAINT-08 | The system shall support modular design | - Service independence (minimal coupling)<br>- Shared libraries for common functionality<br>- Contracts between services defined | MUST |

---

### 6.8 Portability Requirements

Portability requirements define the system's ability to run in different environments.

| ID | Requirement | Acceptance Criteria | Priority |
|:---|:------------|:-------------------|:----------|
| PORT-01 | The system shall run on multiple operating systems | - Development on Windows, macOS, Linux<br>- Deployment on Linux-based cloud instances<br>- No OS-specific dependencies | MUST |
| PORT-02 | The system shall support containerisation | - Docker containers for all services<br>- Docker Compose for local development<br>- Images run consistently across environments | MUST |
| PORT-03 | The system shall support multiple deployment environments | - Development environment (local)<br>- Staging environment (Cloud)<br>- Production environment (Cloud) | MUST |
| PORT-04 | The system shall be cloud-agnostic | - No vendor lock-in<br>- Can run on AWS, GCP, Azure, or self-hosted<br>- Uses standard cloud services | SHOULD |
| PORT-05 | The system shall use environment variables for configuration | - No hardcoded configuration values<br>- Environment-specific settings via variables<br>- Sensitive data via secrets management | MUST |

---

### 6.9 Compliance Requirements

Compliance requirements define the standards and regulations the system must adhere to.

| ID | Requirement | Acceptance Criteria | Priority |
|:---|:------------|:-------------------|:----------|
| COMP-01 | The system shall comply with personal data protection regulations | - User data collected only with consent<br>- User can request data deletion<br>- Data stored securely | MUST |
| COMP-02 | The system shall comply with copyright and licensing laws | - No unauthorised use of third-party code<br>- Proper attribution for open-source libraries<br>- Crawler respects robots.txt | MUST |
| COMP-03 | The system shall comply with accessibility guidelines (Nice to Have) | - Basic WCAG 2.1 compliance<br>- Alt text on images<br>- Keyboard navigation support | NICE |
| COMP-04 | The system shall maintain audit trails | - Administrative actions logged<br>- Data access logged<br>- User activity (sensitive) logged | SHOULD |
| COMP-05 | The system shall support Vietnamese language standards | - Vietnamese character support<br>- Vietnamese date/time formats<br>- Vietnamese currency (VND) formatting | MUST |

---

### 6.10 Non-Functional Requirements Summary

| Category | MUST | SHOULD | NICE | Total |
|:---------|:-----|:-------|:-----|:------|
| Performance | 3 | 3 | 1 | 7 |
| Security | 8 | 1 | 0 | 9 |
| Usability | 5 | 1 | 2 | 8 |
| Reliability | 3 | 4 | 0 | 7 |
| Scalability | 2 | 2 | 1 | 5 |
| Maintainability | 3 | 3 | 0 | 6 |
| Portability | 4 | 1 | 0 | 5 |
| Compliance | 3 | 1 | 1 | 5 |
| **Total** | **31** | **16** | **5** | **52** |

---

### 6.11 Non-Functional Requirements Traceability

The following table maps non-functional requirements to the functional requirements they support:

| NFR ID | Related Functional Components | Justification |
|:-------|:------------------------------|:--------------|
| PERF-01, PERF-02 | All API endpoints | All requests must respond quickly |
| PERF-03 | All services | System must handle concurrent users |
| PERF-04 | Web Application | Web UI must load quickly for good UX |
| PERF-05 | Mobile Application | Mobile UI must be responsive |
| SEC-01, SEC-02, SEC-09 | Authentication Service | Core security for all services |
| SEC-03, SEC-05 | All services | Security must be consistent across services |
| SEC-08 | File Storage, Profile Service | Sensitive data must be protected |
| USAB-01, USAB-02, USAB-03 | All services | Consistent UX across platform |
| REL-01, REL-02, REL-03 | All services | System must be reliable |
| SCAL-01, SCAL-02 | All services | System must handle growth |
| MAINT-01, MAINT-02 | All services | Code quality and maintainability |
| PORT-01, PORT-02 | All services | Portability across environments |

---

### 6.12 Measurement and Verification

| NFR Category | How to Measure | When to Verify | Tools/Methods |
|:-------------|:---------------|:---------------|:--------------|
| Performance | Response times, throughput, resource usage | Weekly during development | Load testing (k6), APM tools |
| Security | Security scans, penetration testing | Week 8 (Security Hardening) | OWASP ZAP, SonarQube |
| Usability | User testing, feedback, task completion | Week 15 (User Testing) | User surveys, usability testing |
| Reliability | Uptime, error rates, MTBF | Weekly monitoring | Monitoring dashboards |
| Scalability | Load testing, resource scaling | Week 14 (Performance Testing) | Load testing, Kubernetes HPA |
| Maintainability | Code coverage, complexity metrics | Weekly CI/CD | SonarQube, code coverage tools |
| Portability | Environment compatibility | Week 12 (Staging) | Environment testing |
| Compliance | Audit checks, regulatory review | Week 15 (Documentation) | Self-audit, team review |

### 6.x MCP Platform v2.0 Non-Functional Requirements

These extend the 52 baseline NFRs for the MCP, CV builder, collaboration and email surfaces (SRS Part 11).

| ID | Category | Requirement | Priority |
|:---|:---|:---|:---|
| MCP-NFR-01 | Security | No Admin access through MCP, enforced by the scope registry, a manifest test and middleware | MUST |
| MCP-NFR-02 | Security | Access tokens are audience-bound to the MCP resource; refresh tokens rotate with reuse detection | MUST |
| MCP-NFR-03 | Performance | MCP read tools p95 < 500 ms; CV PDF rendering p95 < 10 s with progress | SHOULD |
| MCP-NFR-04 | Security | Typst runs with no network, a confined root, curated fonts, a timeout and size limits | MUST |
| MCP-NFR-05 | Privacy | CV files and email bodies are private to their owner/thread participants; email bodies expire after one year | MUST |
| MCP-NFR-06 | Observability | Every MCP tool call is audited (caller, client, tool, redacted arguments hash, status, duration) | MUST |
| MCP-NFR-07 | Maintainability | Coverage stays above 70% per repository; English and Vietnamese SRS mirrors change together | MUST |

---

**End of Part 6**

---