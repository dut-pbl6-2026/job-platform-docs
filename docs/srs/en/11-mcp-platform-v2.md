# Software Requirements Specification (SRS)

[English](11-mcp-platform-v2.md) | [Tiếng Việt](../vi/11-mcp-platform-v2.vi.md)

## Vietnam Job Platform - Microservices Architecture

**Version:** 2.0
**Date:** December 22, 2026
**Project:** Vietnam Job Platform (Nền tảng việc làm Việt Nam)

---

## Part 11: MCP Platform v2.0 - AI Agent Access, CV Builder and Recruiter Collaboration

### 11.1 Purpose and scope

This part specifies the v2.0 extension that lets AI agents use the platform through the Model Context Protocol (MCP), adds a profile-synced CV builder with Typst rendering, and turns the recruiter workspace into a collaborative hiring tool.

In scope:

- A new `job-platform-mcp` service with OAuth 2.1 authorization for **candidates** (`User`) and **recruiters** (`Recruiter`).
- **No MCP surface for administrators.** Admin routes, admin scopes and admin tools are excluded at the manifest, token and middleware layers.
- CV builder backed by profile data, a promotable CV supplement, template rendering and PDF/JSON/Markdown export.
- Hiring teams, assignments, threaded notes, pipeline stages, tasks/checklists, interviews and an email inbox/outbox.

Out of scope: an Admin MCP, autonomous AI recruiting decisions, and any third-party LLM call by the platform itself.

### 11.2 Services and repositories

| Repository | Responsibility | Technology |
|:---|:---|:---|
| `job-platform-mcp` (**new**) | MCP resource server, OAuth edge, tool/resource/prompt catalog, audit | .NET 10, MCP C# SDK, port 5007 |
| `job-platform-auth-svc` | OAuth 2.1 authorization server: metadata, DCR, PKCE, consent, tokens, token exchange | .NET 10 |
| `job-platform-profile-svc` | Profile sections, CV aggregate and supplement, Typst renderer | .NET 10 |
| `job-platform-app-svc` | Hiring teams, assignments, notes, pipeline stages, tasks, checklists | .NET 10 |
| `job-platform-notif-svc` | Email outbox, inbound webhook, threads, attachments, retention | .NET 10 |
| `job-platform-web` | CV builder, collaboration workspace, tasks and inbox screens | React 19 |
| `job-platform-gateway` | `/mcp` route and anonymous OAuth discovery routes | YARP |
| `job-platform-shared` | MCP scopes, error codes and event contracts | .NET class library |
| `job-platform-infra` | Compose services, renderer container, fonts and secrets | YAML / Shell |
| `job-platform-docs` | This specification and its Vietnamese mirror | Markdown |

### 11.2.1 MCP surface

| Surface | Requirement |
|:---|:---|
| Tools | Every non-admin action a candidate or recruiter can perform manually, with server-side permission checks. |
| Resources | Readable URIs for the caller's profile and one email thread (`jobplatform://profile/me`, `jobplatform://email/threads/{threadId}`). |
| Prompts | Guided workflows: CV improvement, applicant triage, email reply drafting. |
| Elicitation | Explicit user confirmation before destructive or irreversible actions (send email, submit application, change stage). |
| Completion | Argument autocomplete from real data (for example email thread ids). |
| Structured output | Every tool returns a typed schema. |

### 11.3 Actors and authorization

| Actor | Role | MCP access |
|:---|:---|:---|
| Candidate | `User` | Own profile, CV, applications, saved jobs, own email threads |
| Recruiter | `Recruiter` | Company jobs and applications, collaboration, tasks, interviews, company email |
| Company owner/admin | `Recruiter` with ownership | Same MCP scopes as a recruiter; company-level checks stay in the services |
| Administrator | `Admin` | **None** - rejected before tool dispatch |

Resource scopes (the token carries a subset; the server enforces a role ceiling as well):

| Scope group | Examples |
|:---|:---|
| Profile and CV | `profile:read`, `profile:write`, `cv:read`, `cv:write`, `cv:generate` |
| Jobs and applications | `jobs:read`, `jobs:write`, `applications:candidate:read/write`, `applications:recruiter:read/write` |
| Collaboration | `collaboration:read/write`, `interviews:read/write` |
| Email and files | `email:read`, `email:send`, `files:read`, `notifications:read` |

### 11.4 Functional requirements

#### 11.4.1 OAuth 2.1 and MCP access (`MCP-AUTH`)

| ID | Requirement |
|:---|:---|
| MCP-AUTH-01 | The MCP server MUST publish OAuth Protected Resource Metadata (RFC 9728) and answer `401` with `WWW-Authenticate: Bearer resource_metadata="..."`. |
| MCP-AUTH-02 | auth-svc MUST publish authorization-server metadata (RFC 8414) and support authorization-code + PKCE S256 only. |
| MCP-AUTH-03 | Dynamic client registration MUST be supported for AI agents, alongside pre-registered first-party clients. Redirect URIs MUST be https or loopback http, with exact matching. |
| MCP-AUTH-04 | The `resource` parameter (RFC 8707) MUST be required and the access token audience MUST equal the MCP resource URL. |
| MCP-AUTH-05 | The consent screen MUST show the client name and plain-language scopes, filtered by the user's role ceiling. |
| MCP-AUTH-06 | Refresh tokens MUST rotate; reuse MUST revoke the whole token family. |
| MCP-AUTH-07 | Token exchange (RFC 8693) SHOULD issue short-lived per-service tokens so an MCP token cannot be replayed against the full REST surface. |
| MCP-AUTH-08 | An `Admin` token MUST be refused with `403`, and no Admin scope MUST exist. |

#### 11.4.2 CV builder and rendering (`CVB`)

| ID | Requirement |
|:---|:---|
| CVB-01 | The profile MUST support projects, certifications, languages, awards, volunteer work, publications, custom sections, links and rich-text descriptions. |
| CVB-02 | One CV per candidate: content is assembled live from the profile at read time; only layout, template, style, order and locale are stored. |
| CVB-03 | A CV supplement MUST hold CV-only entries, and any entry MUST be promotable into its profile section.
| CVB-04 | Templates MUST exist in Vietnamese and English variants; every generated CV records the template version.
| CVB-05 | Style options (accent colour, font size, margin) MUST be stored as validated JSON and consumed by the renderer.
| CVB-06 | Exports MUST be PDF (Typst), JSON (machine/AI) and Markdown (human). |
| CVB-07 | Rendering MUST run in an isolated worker: confined root, no system fonts, no host package cache, timeout, input/output limits.
| CVB-08 | CV files MUST be private and served only by signed URL or authenticated download.

#### 11.4.3 Collaboration (`COLLAB`)

| ID | Requirement |
|:---|:---|
| COLLAB-01 | Recruiters MUST be able to create hiring teams per job with Owner/Reviewer/Observer roles. |
| COLLAB-02 | Applications MUST be assignable to one or more recruiters. |
| COLLAB-03 | Notes MUST be threaded, support Team/Private visibility, and extract `@[Name](userId)` mentions.
| COLLAB-04 | Pipeline stages MUST be configurable per job, ordered and typed (Active/Hired/Rejected).
| COLLAB-05 | An activity feed MUST record team, note, stage and task changes.
| COLLAB-06 | All recruiters of a company MUST see its jobs; applications are worked by the assigned hiring team, and company owners/admins see everything. |

#### 11.4.4 Tasks and checklists (`TASK`)

| ID | Requirement |
|:---|:---|
| TASK-01 | Tasks MUST support assignee, due date, priority, status and Personal/Team visibility.
| TASK-02 | Tasks MUST carry checklist items with completion audit fields.
| TASK-03 | Stage checklist templates MUST be reusable and MAY auto-create tasks when an application enters a stage.
| TASK-04 | The system MUST expose a "My Tasks" queue with status and overdue filters.
| TASK-05 | A reminder policy MUST identify due tasks once; the delivery worker is a follow-up.

#### 11.4.5 Interviews (`INTV`)

| ID | Requirement |
|:---|:---|
| INTV-01 | Recruiters MUST be able to schedule, reschedule and cancel interviews; participants MUST be able to read them.
| INTV-02 | The candidate MUST be able to download an `.ics` file for any interview.
| INTV-03 | Times MUST be stored in UTC and displayed in the viewer's local timezone with the timezone named.
| INTV-04 | Interview feedback/scorecards SHOULD be captured when the app-svc endpoint exists.

#### 11.4.6 Email inbox/outbox (`EMAIL`)

| ID | Requirement |
|:---|:---|
| EMAIL-01 | Outgoing email MUST go through a durable outbox with an idempotency key and exponential retry.
| EMAIL-02 | Inbound email MUST be accepted only through a signature-verified provider webhook.
| EMAIL-03 | Inbound mail MUST be idempotent by provider message id and matched to a thread by reply-to alias, then references.
| EMAIL-04 | Attachments MUST be size-limited and stored privately with metadata in the database.
| EMAIL-05 | Message bodies MUST be retained for one year and then redacted.
| EMAIL-06 | The MCP MUST expose list/read/reply email tools, and a reply MUST require elicitation.

### 11.5 Key interfaces

| Service | Method and path | Notes |
|:---|:---|:---|
| MCP | `POST /mcp` | Streamable HTTP, OAuth bearer (sessions kept only for clients that send `initialize`) |
| MCP | `GET /.well-known/oauth-protected-resource[/mcp]` | Resource metadata |
| auth | `GET /.well-known/oauth-authorization-server` | AS metadata |
| auth | `POST /oauth/register` | Dynamic client registration |
| auth | `GET/POST /oauth/authorize[/login|/decision]` | PKCE + consent |
| auth | `POST /oauth/token` | code, refresh, token exchange |
| profile | `GET/PUT /api/cv`, `GET/POST/PUT/DELETE /api/cv/supplements`, `GET /api/cv/export?format=pdf|json|markdown` | CV aggregate and exports |
| app | `GET/POST /api/applications/{id}/notes|tasks|assignments` | Collaboration |
| app | `GET/POST /api/jobs/{id}/hiring-teams|pipeline-stages`, `GET /api/tasks/mine` | Teams, stages, task queue |
| notif | `GET /api/notifications/email/threads[/{id}]`, `POST .../{id}/reply` | Inbox and reply |
| notif | `POST /api/internal/email/inbound` | Signed provider webhook |

### 11.6 Data model additions

| Database | Tables |
|:---|:---|
| `auth_db` | `oauth_clients`, `oauth_authorization_codes`, `oauth_consents`, `oauth_refresh_tokens`, `oauth_audit_log` |
| `profile_db` | `projects`, `certifications`, `languages`, `awards`, `volunteer_experiences`, `publications`, `custom_sections`, `custom_section_entries`, `profile_links`, `cv_documents`, `cv_supplements` |
| `app_db` | `hiring_teams`, `hiring_team_members`, `application_assignments`, `application_notes`, `note_mentions`, `pipeline_stages`, `recruiter_tasks`, `checklist_items`, `stage_checklist_templates`, `stage_checklist_template_items` |
| `notif_db` | `email_threads`, `email_messages`, `email_attachments`, `email_outbox`, `inbound_email_receipts` |
| `mcp_db` | `tool_audit`, `idempotency_keys` |

### 11.7 Non-functional requirements

| ID | Requirement |
|:---|:---|
| MCP-NFR-01 | No Admin access through MCP, enforced by scope registry, manifest test and middleware. |
| MCP-NFR-02 | Read tools p95 < 500 ms; PDF render p95 < 10 s with progress reporting. |
| MCP-NFR-03 | Every MCP tool call is audited (caller, client, tool, redacted arguments hash, status, duration). |
| MCP-NFR-04 | Typst runs without network, with a confined root, curated fonts, timeout and size limits. |
| MCP-NFR-05 | Email bodies are private to thread participants and expire after one year. |
| MCP-NFR-06 | Coverage stays above 70% per repository; this document and its Vietnamese mirror change together. |

### 11.8 Verification

- Contract tests per repository; manifest parity test between tools/resources/prompts and the gateway routes.
- Authorization tests: candidate cannot call recruiter tools; recruiter cannot cross companies; Admin is refused.
- Renderer tests: all templates in both locales, sandbox escape, timeout, oversized input/output.
- End-to-end: candidate builds a CV through MCP and applies; recruiter assigns, notes, schedules, emails; candidate replies by email.
- Database-backed endpoint tests run in CI with PostgreSQL; they are part of the definition of done.

### 11.9 Implementation notes

Where the build differs from the text above:

- MCP keeps a session for clients that open one with `initialize`, so write approvals can be asked. Running more than one replica needs sticky sessions.
- Company membership stays on the user record; there is no `company_members` table.
- MCP reaches the platform only through the gateway, with a token exchanged for at most 60 seconds.
- CV PDFs are rendered by a separate container (`cv-renderer`) with no outbound network.
- The product is branded Vialo. Repository, service and token identifiers keep the `job-platform` name.

Not delivered yet:

- MCP scopes and error codes are defined in the auth and MCP services, not in the shared package.
- Task reminders are stored but never sent.
- A new hiring-team member sees an email thread from the next message on.
- Mail triggered by Kafka events does not go through the outbox.
- Recruiters get no mail for a new application: `application.submitted` carries no recruiter id.
