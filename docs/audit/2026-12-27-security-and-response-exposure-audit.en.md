# Security & Response-Body Exposure Audit Report — Vietnam Job Platform (`pbl6`)

> [!IMPORTANT]
> **Language / Ngôn ngữ:** English version · See also the synchronized Vietnamese version at [security_audit_report.md](file:///C:/Users/ASUS-PRO/.gemini/antigravity/brain/04c8cafc-cabe-47bb-8a43-8b0cd884e01c/security_audit_report.md) (`job-platform-docs/docs/audit/2026-12-27-security-and-response-exposure-audit.vi.md`).
>
> This is a **defensive static security review** performed directly against the latest `origin/main` code across all 14 repositories in `d:\dut-pbl6-2026` on `2026-12-27`. No GitHub issues were created and no source files were modified.

---

## 1. Executive Summary & Audit Scope

### 1.1 Repository Synchronization State
- **12 repositories clean on `main` (fast-forwarded via `git pull --ff-only origin main`):**
  `job-platform-ai-svc` (`1b12d7d`), `job-platform-app-svc` (`3276ab0`), `job-platform-auth-svc` (`de03c25`), `job-platform-crawler` (`6a83be2`), `job-platform-docs` (`d2d2e2f`), `job-platform-gateway` (`e9f221d`), `job-platform-job-svc` (`3bbb255`), `job-platform-notif-svc` (`0dbf897`), `job-platform-profile-svc` (`c8250f2`), `job-platform-search-svc` (`de5f203`), `job-platform-shared` (`dfc9052`), `job-platform-web` (`6cd0619`).
- **2 repositories on feature branches with uncommitted local changes (preserved untouched; verified via `git fetch origin main` + `git show origin/main:...`):**
  - `job-platform-infra` (local branch `fix/dev-internal-tokens` at `0fd15a6`; `origin/main` verified at `4babcb4`).
  - `job-platform-mobile` (local branch `fix/block-admin-login-and-application-flow` at `1a5358c`; `origin/main` verified at `a6bcefd`).

### 1.2 Previously Flagged Items Already Resolved on `origin/main` (5 Items)

| # | Previously Flagged Issue | Verification on `origin/main` |
|---:|:---|:---|
| 1 | Over-broad `.env` distribution in `sync-env.sh` | `job-platform-infra` (`origin/main:scripts/dev/sync-env.sh`) now writes only repo-scoped keys (only `auth-svc` receives `Jwt__SigningKeyPem`), removes Infisical, stores backups in gitignored `envs/backup/`, and refuses `prod` distribution. |
| 2 | `/health` disclosing internal upstream URLs and lacking caching | [Program.cs](file:///d:/dut-pbl6-2026/job-platform-gateway/src/Gateway.Api/Program.cs#L307-L341): `/health` returns summary status only; `/api/health` requires `RequireAuthorization("Admin")` and omits upstream URLs; both share cached checks via `UpstreamHealth`. |
| 3 | Web SPA storing long-lived JWTs in `localStorage` | [api.ts](file:///d:/dut-pbl6-2026/job-platform-web/src/lib/api.ts#L16-L31), [AuthCookies.cs](file:///d:/dut-pbl6-2026/job-platform-auth-svc/src/Auth.Api/Security/AuthCookies.cs#L19-L77), and [AccessTokenCookie.cs](file:///d:/dut-pbl6-2026/job-platform-gateway/src/Gateway.Api/Auth/AccessTokenCookie.cs#L1-L26): migrated to `HttpOnly; Secure; SameSite=Strict` cookies (`__Host-jp_at` / `__Secure-jp_rt`) gated by `X-Auth-Transport: cookie` CSRF header; `localStorage` holds only non-secret session generation flags (`jp.session`, `jp.session.gen`). |
| 4 | `notif-svc` lacking JWT validation, running as `root`, and `infra` CI running `curl \| bash` | [Program.cs](file:///d:/dut-pbl6-2026/job-platform-notif-svc/src/Notif.Api/Program.cs#L58-L70) & lines 162–164 enforce RS256 JWT validation via JWKS and gate `GatewayIdentityMiddleware` behind `UseDevAuthIfEnabled()`; [Dockerfile](file:///d:/dut-pbl6-2026/job-platform-notif-svc/Dockerfile#L15-L20) drops privileges to `USER app`; `job-platform-infra` (`origin/main:.github/workflows/ci.yml`) removed remote script execution and added `permissions: contents: read`. |
| 5 | Missing `ForwardedHeaders__KnownNetworks` on `gateway` | `job-platform-infra` (`origin/main:docker-compose.prod.yml` line 500) now sets `ForwardedHeaders__KnownNetworks: ${TRUSTED_PROXIES:-172.16.0.0/12}` on `gateway`. |

### 1.3 Summary of Open Findings

| Category | High | Medium | Low–Medium | Low | Total |
|:---|---:|---:|---:|---:|---:|
| Encrypted / Encoded / Serialized Response Bodies (`RB-1`–`RB-5`) | 0 | 3 | 2 | 0 | **5** |
| Infrastructure, Auth, Authorization & Availability (`SEC-1`–`SEC-15`) | 4 | 8 | 0 | 3 | **15** |
| **Total Open** | **4** | **11** | **2** | **3** | **20** |

---

## 2. Audit of Encrypted, Encoded & Serialized Response Bodies

### 2.1 Verified Clean Controls
- **`profile-svc` Field-Level Encryption (`AES-256-GCM`):** [AesGcmEncryptionService.cs](file:///d:/dut-pbl6-2026/job-platform-profile-svc/src/Profile.Infrastructure/Services/AesGcmEncryptionService.cs#L9-L176) stores `Phone`, `Address`, and `DateOfBirth` as versioned `Base64(KeyId[1] + Nonce[12] + Tag[16] + Ciphertext[N])` with a fresh random 12-byte nonce per write and key-rotation support (`PROFILE_ENCRYPTION_KEYS_RETIRED`). Raw ciphertexts, nonces, tags, and keys are never serialized in API responses. `GET /api/profiles/{userId}` returns `PublicProfileDto` excluding PII; `GET /api/profiles/me` and `/api/cv*` decrypt PII strictly for the authenticated owner ([ProfileEndpoints.cs](file:///d:/dut-pbl6-2026/job-platform-profile-svc/src/Profile.Api/Endpoints/ProfileEndpoints.cs#L100-L216), [CvEndpoints.cs](file:///d:/dut-pbl6-2026/job-platform-profile-svc/src/Profile.Api/Endpoints/CvEndpoints.cs#L506-L556)).
- **`auth-svc` & `gateway` Token Stripping in Cookie Mode:** In [AuthCookies.cs](file:///d:/dut-pbl6-2026/job-platform-auth-svc/src/Auth.Api/Security/AuthCookies.cs#L49-L57), cookie-mode responses explicitly return `AccessToken = null, RefreshToken = null` in the JSON body while issuing `HttpOnly; Secure; SameSite=Strict` cookies. Mobile clients without `X-Auth-Transport: cookie` continue receiving tokens over TLS.
- **`search-svc` & `job-svc` Public Projection Hygiene:** [ElasticsearchService.cs](file:///d:/dut-pbl6-2026/job-platform-search-svc/src/Search.Infrastructure/Services/ElasticsearchService.cs#L385-L386) excludes the `embedding` vector field via `SourceFilter`; [JobResponseDto.cs](file:///d:/dut-pbl6-2026/job-platform-search-svc/src/Search.Api/DTOs/JobResponseDto.cs#L5-L32), `CompanyDetailDto.cs`, `CompanyMineDto.cs`, and `PublicJobSummaryDto.cs` omit `recruiterId` and `Company.CreatedBy`.
- **`app-svc` Role-Separated Application & Scorecard DTOs:** [ApplicationEndpoints.cs](file:///d:/dut-pbl6-2026/job-platform-app-svc/src/App.Api/Endpoints/ApplicationEndpoints.cs#L366-L407) splits `ApplicantApplicationDetailDto` from `RecruiterApplicationDetailDto`, hiding `RecruiterNotes` and `ScoringJob` from candidates (even if the applicant also holds a `Recruiter` role). [InterviewFeedbackEndpoints.cs](file:///d:/dut-pbl6-2026/job-platform-app-svc/src/App.Api/Endpoints/InterviewFeedbackEndpoints.cs#L106-L108) blocks `interview.ApplicantId == userId` so recruiters who apply as candidates cannot read their own scorecards.

### 2.2 Response Body & Encoded Payload Findings (`RB-1`–`RB-5`)

#### `[Medium]` `RB-1` — Signed-but-Unencrypted `consent_token` JWT Replay Window & HTTP Compression on `/oauth/*`
- **Repositories / Files:**
  - `job-platform-auth-svc`: [OAuthConsentTokenService.cs](file:///d:/dut-pbl6-2026/job-platform-auth-svc/src/Auth.Api/OAuth/OAuthConsentTokenService.cs#L11-L40), [OAuthEndpoints.cs](file:///d:/dut-pbl6-2026/job-platform-auth-svc/src/Auth.Api/Endpoints/OAuthEndpoints.cs#L138-L228)
  - `job-platform-infra`: `origin/main:docker/caddy/Caddyfile` (lines 22–48)
- **Risk Analysis:**
  1. `OAuthConsentTokenService.Create` packs `{ UserId, ClientId, RedirectUri, Scopes, State, CodeChallenge, Resource, IssuedAt }` as **unencrypted Base64URL-encoded JSON** inside a signed RS256 JWT (`consent_token`) embedded in the HTML consent page. Any intermediary, browser extension, or log capturing the form body can decode internal `UserId` and PKCE parameters.
  2. Although the token includes a `jti` claim (line 34), `POST /oauth/authorize/decision` never marks the `jti` as consumed. The same `consent_token` can be **replayed for up to 5 minutes** — even after the user explicitly clicks **Deny** (`decision != "allow"`).
  3. Caddy's `@compressible not path /mcp*` directive enables `zstd`/`gzip` compression on `/oauth/*` HTML responses that contain both reflected user/query inputs and the sensitive `consent_token`, increasing exposure to HTTP compression side-channel risks (BREACH-style pattern) when attacker-controlled input shares the response body.
- **Remediation:**
  1. Record and atomically consume `jti` on first `POST /oauth/authorize/decision` submission (whether `allow` or `deny`) using Redis or PostgreSQL with a 5-minute TTL.
  2. Replace the client-carried JSON payload with an opaque random handle stored server-side (or encrypt the JWT payload with JWE) so `UserId` and PKCE details never leave `auth-svc`.
  3. Exclude `/oauth/*` from response compression in `Caddyfile`: `@compressible not path /mcp* /oauth/*`.

#### `[Medium]` `RB-2` — Email Thread Responses Expose Internal Hiring-Team Addresses & Unredacted Expired Bodies
- **Repository / File:** `job-platform-notif-svc` — [EmailInboxEndpoint.cs](file:///d:/dut-pbl6-2026/job-platform-notif-svc/src/Notif.Api/Endpoints/EmailInboxEndpoint.cs#L82-L105), lines 125–156, lines 175–181
- **Risk Analysis:**
  1. `ListThreads` and `GetThread` serialize `FromAddress`, `ToAddress`, and `ToAddresses` verbatim to every thread participant, including **candidates**. When multiple hiring-team recruiters are added to a thread (`OutboundEmailQueue.cs` lines 144–150), candidates receive every internal recruiter's direct work email address, bypassing the `<thread>@EMAIL_REPLY_DOMAIN` alias boundary.
  2. Unlike `DownloadAttachment` (which filters `candidate.Message.BodyExpiresAtUtc > now` at line 180), `ListThreads` and `GetThread` return `message.Body` directly without checking `BodyExpiresAtUtc`. Expired email bodies remain readable via API until the periodic `EmailRetentionWorker` finishes purging them.
- **Remediation:**
  1. For candidate callers (non-company participants), mask internal recruiter addresses behind the company display name or `thread.ReplyAlias`.
  2. Apply read-time retention checks in both `ListThreads` and `GetThread`: `message.BodyExpiresAtUtc <= now ? "[redacted]" : message.Body`.

#### `[Medium]` `RB-3` — Shared `InterviewDto` Exposes Internal Recruiter Fields & Delivery State to Candidates
- **Repository / Files:** `job-platform-app-svc` — [EngagementDtos.cs](file:///d:/dut-pbl6-2026/job-platform-app-svc/src/App.Core/DTOs/EngagementDtos.cs#L37-L60), lines 88–114; [EngagementEndpoints.cs](file:///d:/dut-pbl6-2026/job-platform-app-svc/src/App.Api/Endpoints/EngagementEndpoints.cs#L325-L346)
- **Risk Analysis:**
  Unlike `ApplicationEndpoints` (which separates applicant vs. recruiter DTOs), `GET /api/interviews` and `GET /api/interviews/{id}` return the exact same `InterviewDto` to candidates and recruiters. Candidates receive `RecruiterId` (internal GUID usable against `GET /api/profiles/{userId}`), direct `RecruiterEmail`, internal mail delivery diagnostics (`InviteFailed`, `InviteSentAt`), and raw `Notes`.
- **Remediation:**
  Split into `CandidateInterviewDto` (omitting `RecruiterId`, `RecruiterEmail`, `InviteFailed`, `InviteSentAt`, and separating candidate-facing instructions from internal notes) and `RecruiterInterviewDto`. Consider routing candidate `.ics` `ORGANIZER` through the thread alias where applicable.

#### `[Low–Medium]` `RB-4` — `StatusHistoryDto` Leaks Internal `ChangedBy` User GUIDs to Candidates
- **Repository / File:** `job-platform-app-svc` — [ApplicationEndpoints.cs](file:///d:/dut-pbl6-2026/job-platform-app-svc/src/App.Api/Endpoints/ApplicationEndpoints.cs#L352-L384), lines 446–457
- **Risk Analysis:**
  Both `GetApplicationById` (applicant branch) and `GetApplicationHistory` serialize raw `h.ChangedBy` GUIDs belonging to recruiters or platform admins alongside raw `h.Note` transition strings. Combined with the unauthenticated `GET /api/profiles/{userId}` route on Gateway, candidates can resolve the identity of internal reviewers/moderators.
- **Remediation:**
  In applicant-facing responses, replace `ChangedBy` with an anonymized actor role label (e.g., `"Recruiter"`, `"Admin"`, `"System"`, or `"You"`) and ensure transition notes intended only for internal audit are kept separate from candidate-visible notes.

#### `[Low–Medium]` `RB-5` — Partial Regex Redaction on `cv_excerpt` in Scoring Responses & Persistent Storage
- **Repositories / Files:**
  - `job-platform-ai-svc`: [scorer.py](file:///d:/dut-pbl6-2026/job-platform-ai-svc/app/scoring/scorer.py#L99-L100), line 179; [normalize.py](file:///d:/dut-pbl6-2026/job-platform-ai-svc/app/nlp/normalize.py#L25-L30)
  - `job-platform-app-svc`: [ApplicationEndpoints.cs](file:///d:/dut-pbl6-2026/job-platform-app-svc/src/App.Api/Endpoints/ApplicationEndpoints.cs#L386-L406) (`ParseDetail(app.ScoringJob?.ScoreDetail)`)
- **Risk Analysis:**
  `normalize.redact()` only strips regex matches for emails, URLs, and basic phone formats. Other PII embedded in CV paragraphs (street addresses, dates of birth, national ID numbers, full names, or formatted phone strings) can pass into `breakdown.semantic.top_matches[].cv_excerpt`, where it is cached in Redis (24h / 30d) and stored inside PostgreSQL `scoring_jobs.ScoreDetail` and returned to recruiters/admins.
- **Remediation:**
  Prefer returning matched skill tags / section identifiers instead of raw CV text excerpts in `top_matches`. If excerpts are retained for explainability, expand PII redaction rules and enforce an explicit retention/purge window on `scoring_jobs.ScoreDetail` aligned with `COMP-01`.

---

## 3. Infrastructure, Authentication, Authorization & Availability Findings (`SEC-1`–`SEC-15`)

### 3.1 Proxy, Edge & Infrastructure Resilience (`job-platform-infra`)

1. **`[High]` `SEC-1` — Missing `header_up X-Forwarded-For {client_ip}` in Caddyfile (Cloudflare Proxy) & Unrestricted Azure NSG Ports**
   - **Location:** `origin/main:docker/caddy/Caddyfile` (lines 8–45), `origin/main:terraform/main.tf` (lines 52–75).
   - **Detail:** `Caddyfile` configures `trusted_proxies` for Cloudflare and `client_ip_headers CF-Connecting-IP`, but does not override `header_up X-Forwarded-For {client_ip}` when proxying to `gateway:5000`. Caddy appends the Cloudflare edge IP as the right-most hop, so `gateway` (`ForwardLimit = 1`) and `auth-svc` bucket rate limits by Cloudflare PoP IP instead of the real client IP. Additionally, Terraform NSG rules allow `source_address_prefix = "*"` on TCP `80` and `443`, enabling direct-to-origin bypass of Cloudflare.
   - **Fix:** Add `header_up X-Forwarded-For {client_ip}` on `reverse_proxy gateway:5000` handlers in `Caddyfile`, pin the Docker `backend` subnet instead of trusting `172.16.0.0/12`, and restrict NSG inbound `443` (and `80` as compatible with ACME) to Cloudflare IP ranges.

2. **`[High]` `SEC-2` — Shared Redis Container (`256 MB`) Lacks `--maxmemory` and Eviction Policy**
   - **Location:** `origin/main:docker-compose.prod.yml` (lines 74–90).
   - **Detail:** A single Redis instance stores security-critical token revocations, Gateway/Auth rate-limit counters, search caches, and AI score/chat records with `--appendonly yes` and a hard `256m` container limit, but no `--maxmemory` or `--maxmemory-policy`. Reaching 256 MB risks OOM-Kill or write failures affecting auth revocation and rate limiting.
   - **Fix:** Configure `--maxmemory 192mb --maxmemory-policy volatile-lru` (and ideally separate security state such as `revoked-after:*` from evictable cache data).

3. **`[Medium]` `SEC-3` — No Automated Off-Box Backup or Tested Restore for Stateful Volumes**
   - **Location:** `origin/main:docker-compose.prod.yml` (`pg_data`, `cv_data`, `email_data`), `scripts/deploy/`.
   - **Detail:** All persistent data lives on single-VM local Docker volumes without scheduled off-box backups or a rehearsed restore script.
   - **Fix:** Add a scheduled encrypted `pg_dump` + archive job for `/data/cv` and `/app/data/email-attachments` to off-box object storage and verify restore end-to-end.

### 3.2 Authentication, Authorization & Internal Trust Boundaries

4. **`[Medium]` `SEC-4` — Single-Session Logout Leaves Access Token Valid; Password Reset Keeps Sibling Reset Tokens Active**
   - **Repository / File:** `job-platform-auth-svc` — [AuthService.cs](file:///d:/dut-pbl6-2026/job-platform-auth-svc/src/Auth.Infrastructure/Services/AuthService.cs#L344-L377), lines 455–490.
   - **Detail:** When `LogoutAsync` receives a specific `refreshToken`, it only revokes the DB refresh row without revoking the active access token on Redis (leaving it valid for up to 60 minutes on Production). `TryResetPasswordAsync` only calls `stored.MarkUsed()` on the single submitted token, leaving other unexpired reset tokens for the same user usable for up to 15 minutes.
   - **Fix:** Revoke the current access token `jti` (with remaining TTL) on single-session logout, lower Production `JWT_EXPIRES_MINUTES` to `15`, and invalidate all unused `PasswordResetTokens` for `user.Id` during password reset.

5. **`[Medium]` `SEC-5` — `link-company` Overwrites `Role = "Recruiter"` Without Protecting `Admin` Accounts**
   - **Repository / File:** `job-platform-auth-svc` — [InternalUserEndpoints.cs](file:///d:/dut-pbl6-2026/job-platform-auth-svc/src/Auth.Api/Endpoints/InternalUserEndpoints.cs#L60-L67).
   - **Detail:** `ExecuteUpdateAsync` matches `u.Id == id && u.CompanyId == null` and unconditionally sets `Role = "Recruiter"`, which could demote a platform `Admin` account.
   - **Fix:** Add `&& u.Role != "Admin"` to the predicate and return `409 Conflict` if the target account is an `Admin`.

6. **`[Low]` `SEC-6` — `NotificationHistoryEndpoint` Skips `NOTIF_HISTORY_TOKEN` When Header Is Omitted**
   - **Repository / File:** `job-platform-notif-svc` — [NotificationHistoryEndpoint.cs](file:///d:/dut-pbl6-2026/job-platform-notif-svc/src/Notif.Api/Endpoints/NotificationHistoryEndpoint.cs#L34-L42), lines 76–95.
   - **Detail:** Although `ValidateTokenPolicy` requires `NOTIF_HISTORY_TOKEN` outside Development, `HandleAsync` only validates it when `X-Internal-Token` is present. (Mitigated on `origin/main` by `notif-svc` now validating RS256 JWTs directly, so only real `Admin` JWTs can read the full log.)
   - **Fix:** Align runtime checks with the intended policy: either explicitly enforce `NOTIF_HISTORY_TOKEN` for machine-caller admin reads or clarify/remove the startup requirement if RS256 `Admin` JWT alone is the intended control.

7. **`[Medium]` `SEC-7` — `support-decision` Trusts Caller-Supplied `operator` String Without Verified Admin Identity**
   - **Repository / File:** `job-platform-job-svc` — [InternalCompanyEndpoints.cs](file:///d:/dut-pbl6-2026/job-platform-job-svc/src/Job.Api/Endpoints/InternalCompanyEndpoints.cs#L243-L315).
   - **Detail:** Ownership transfer of a company (`TransferAdmin`) and revocation of unused invite codes rely solely on the static internal caller token and an unverified `request.Operator` string for audit logging.
   - **Fix:** Pass and verify a signed Admin JWT (or expose the operation strictly through an Admin-authenticated flow) and derive the audit operator identity from the verified token `sub`.

8. **`[Medium]` `SEC-8` — Overly Broad Gateway Route Policies for `/api/ai/*` and `/api/profiles/{userId}`**
   - **Repository / File:** `job-platform-gateway` — [appsettings.json](file:///d:/dut-pbl6-2026/job-platform-gateway/src/Gateway.Api/appsettings.json#L256-L260), lines 289–294.
   - **Detail:** `/api/ai/{**catch-all}` remains routed for any `Authenticated` user even though the Chat UI is retired (`B28`) and resume scoring is restricted to `Recruiter`/`Admin`. Meanwhile `public-profile` (`GET /api/profiles/{userId:guid}`) has no `AuthorizationPolicy` at the Gateway (whereas `profile-svc` itself requires authorization, creating route-policy drift).
   - **Fix:** Block or remove `/api/ai/chat` and `/api/ai/session*` routes if unused, restrict `/api/ai/score-resume*` to `Recruiter`/`Admin` (or explicit combined policy), and add `"AuthorizationPolicy": "Authenticated"` to `public-profile` in Gateway config.

### 3.3 Input Validation, Resource Limits & Container Hardening

9. **`[High]` `SEC-9` — Unbounded Request Body Buffering Before Signature Check in `POST /api/internal/email/inbound`**
   - **Repository / File:** `job-platform-notif-svc` — [InboundEmailEndpoint.cs](file:///d:/dut-pbl6-2026/job-platform-notif-svc/src/Notif.Api/Endpoints/InboundEmailEndpoint.cs#L44-L55) (publicly routed via Gateway [appsettings.json](file:///d:/dut-pbl6-2026/job-platform-gateway/src/Gateway.Api/appsettings.json#L273-L276)).
   - **Detail:** Copies the entire HTTP request body into an unbounded `MemoryStream` and `byte[]` before verifying the presence or validity/timestamp freshness of `SignatureHeader` and `TimestampHeader`, exposing the `384 MB` container to memory exhaustion.
   - **Fix:** Validate header presence and timestamp skew first, then stream into a bounded buffer (e.g., 15 MB cap covering base64 overhead) returning `413 Payload Too Large` on overflow.

10. **`[High]` `SEC-10` — `parse_docx` Lacks Uncompressed ZIP/XML Size Limits in `1 GB` `ai-svc` Container**
    - **Repository / File:** `job-platform-ai-svc` — [docx_parser.py](file:///d:/dut-pbl6-2026/job-platform-ai-svc/app/parsing/docx_parser.py#L108-L132).
    - **Detail:** Both `app-svc` and `ai-svc` cap compressed upload size at `5 MB`, but `parse_docx` passes bytes straight to `python-docx` / `lxml` without checking ZIP entry count or total uncompressed size. A highly compressed DOCX can expand in RAM and OOM-kill the `1 GB` container (which holds the ~235 MB ONNX model and runs with `OCR_CONCURRENCY=2`), amplified by `ResumeScoringWorkerService` lease retries.
    - **Fix:** Inspect `zipfile.ZipFile` before parsing: cap entry count (`<= 200`), per-entry `file_size` (`<= 15 MB`), total uncompressed size (`<= 25 MB`), and disable huge-tree/entity expansion in XML parsing.

11. **`[Medium]` `SEC-11` — `POST /api/ai/session` Lacks Per-User Rate Limiting**
    - **Repository / File:** `job-platform-ai-svc` — [main.py](file:///d:/dut-pbl6-2026/job-platform-ai-svc/app/main.py#L191-L196).
    - **Detail:** Unlike `/api/ai/chat` and `/api/ai/score-resume`, `create_session` invokes no rate limiter before writing new `ai:chat:*` entries to the shared `256 MB` Redis instance.
    - **Fix:** Apply `app.state.chat_limiter` (or disable the unused chat/session endpoints at the app level alongside Gateway routing).

12. **`[Medium]` `SEC-12` — Unbounded `q` Length and CSV Filter Counts on `/api/search/jobs` & `/api/search/suggest`**
    - **Repository / Files:** `job-platform-search-svc` — [SearchEndpoints.cs](file:///d:/dut-pbl6-2026/job-platform-search-svc/src/Search.Api/Endpoints/SearchEndpoints.cs#L19-L208), [ElasticsearchService.cs](file:///d:/dut-pbl6-2026/job-platform-search-svc/src/Search.Infrastructure/Services/ElasticsearchService.cs#L113-L127).
    - **Detail:** While `/api/search/jobs/semantic` caps `q <= 500`, `/api/search/jobs` and `/api/search/suggest` accept unbounded `q` strings and unbounded CSV values in `skills`, `employmentType`, and `experienceLevel`, enabling cache bypass, excessive ONNX embedding work, and Elasticsearch `max_clause_count` errors.
    - **Fix:** Enforce caps (`q <= 200`, `location <= 100`, CSV items `<= 20` with each item `<= 50` chars) and consider a stricter rate limit for uncached search requests.

13. **`[Medium]` `SEC-13` — Unquoted RFC 5545 `CN=` Parameters in `.ics` & Missing Outbound Email Quotas**
    - **Repository / Files:** `job-platform-app-svc` — [IcsBuilder.cs](file:///d:/dut-pbl6-2026/job-platform-app-svc/src/App.Api/Services/IcsBuilder.cs#L45-L55), [EngagementEndpoints.cs](file:///d:/dut-pbl6-2026/job-platform-app-svc/src/App.Api/Endpoints/EngagementEndpoints.cs#L171-L260).
    - **Detail:** `ORGANIZER;CN=` and `ATTENDEE;CN=` apply `TEXT` escaping instead of RFC 5545 parameter quoting (`"..."` stripping `"` and CR/LF). Additionally, recruiter-triggered email and interview invite endpoints lack per-company/per-user outbound email quotas, risking exhaustion of the shared Gmail SMTP daily limit.
    - **Fix:** Add a `QuoteParamValue` helper for `CN=` parameters and enforce per-company hourly/daily outbound mail quotas in `EngagementEndpoints` / `notif-svc`.

14. **`[Low]` `SEC-14` — `nginx.conf` CSP Missing `default-src`/`connect-src` & Privileged Nginx Image**
    - **Repository / Files:** `job-platform-web` — [nginx.conf](file:///d:/dut-pbl6-2026/job-platform-web/nginx.conf#L1-L58), [Dockerfile](file:///d:/dut-pbl6-2026/job-platform-web/Dockerfile#L1-L18).
    - **Detail:** CSP lacks explicit `default-src 'self'` and `connect-src 'self'`, and the runtime stage uses `nginx:alpine` (running master process as `root`).
    - **Fix:** Add explicit `default-src 'self'; connect-src 'self'; img-src 'self' data: https:; style-src 'self' 'unsafe-inline'` (verified against deployed API origin) and consider `nginxinc/nginx-unprivileged:alpine`.

15. **`[Low]` `SEC-15` — `job-platform-crawler` Container Runs as `root`**
    - **Repository / File:** `job-platform-crawler` — [Dockerfile](file:///d:/dut-pbl6-2026/job-platform-crawler/Dockerfile#L1-L6).
    - **Detail:** No `USER` instruction is configured in the runtime image.
    - **Fix:** Create and switch to a non-root user (`useradd` + `USER`) before `CMD`.

---

## 4. Prioritized Remediation Roadmap

| Priority | IDs | Repository | Target Files | Recommended Action |
|:---:|:---|:---|:---|:---|
| **P0** | `SEC-1`, `SEC-2` | `job-platform-infra` | `docker/caddy/Caddyfile`, `terraform/main.tf`, `docker-compose.prod.yml` | Forward `{client_ip}`, tighten NSG, set Redis `--maxmemory 192mb --maxmemory-policy volatile-lru`. |
| **P0** | `SEC-9` | `job-platform-notif-svc` | `InboundEmailEndpoint.cs` | Validate signature/timestamp headers before reading stream; enforce bounded body read. |
| **P0** | `SEC-10` | `job-platform-ai-svc` | `app/parsing/docx_parser.py` | Validate ZIP entry count and uncompressed sizes before calling `python-docx`. |
| **P1** | `RB-1` | `job-platform-auth-svc`, `job-platform-infra` | `OAuthConsentTokenService.cs`, `OAuthEndpoints.cs`, `Caddyfile` | Single-use `jti` consumption, opaque/encrypted consent payload, exclude `/oauth*` from compression. |
| **P1** | `RB-2`, `SEC-6` | `job-platform-notif-svc` | `EmailInboxEndpoint.cs`, `NotificationHistoryEndpoint.cs` | Mask internal team emails from candidates, redact expired bodies at read time, align history token policy. |
| **P1** | `RB-3`, `RB-4`, `SEC-13` | `job-platform-app-svc` | `EngagementDtos.cs`, `ApplicationEndpoints.cs`, `IcsBuilder.cs` | Split `CandidateInterviewDto`, anonymize `ChangedBy` GUIDs, quote `CN=`, add mail quotas. |
| **P1** | `SEC-4`, `SEC-5` | `job-platform-auth-svc` | `AuthService.cs`, `InternalUserEndpoints.cs` | Revoke access token `jti` on single logout, expire sibling reset tokens, protect `Admin` role. |
| **P2** | `RB-5`, `SEC-11`, `SEC-8` | `job-platform-ai-svc`, `job-platform-gateway` | `scorer.py`, `normalize.py`, `main.py`, `appsettings.json` | Avoid raw CV excerpts / broaden PII redaction, rate-limit `POST /api/ai/session`, tighten AI & profile routes. |
| **P2** | `SEC-7`, `SEC-12`, `SEC-3` | `job-platform-job-svc`, `job-platform-search-svc`, `job-platform-infra` | `InternalCompanyEndpoints.cs`, `SearchEndpoints.cs`, `scripts/deploy/` | Verify Admin JWT for `support-decision`, cap `q`/CSV filters, add encrypted off-box backups. |
| **P3** | `SEC-14`, `SEC-15` | `job-platform-web`, `job-platform-crawler` | `nginx.conf`, `Dockerfile` | Add `default-src`/`connect-src` CSP directives and adopt non-root runtime users. |
