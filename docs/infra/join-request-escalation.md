# Runbook: escalated company join requests

> **Status:** Draft · **Mirror:** [`join-request-escalation.vi.md`](join-request-escalation.vi.md)
> **Owner:** `job-platform-job-svc` (`InternalCompanyEndpoints.SupportDecisionAsync`) · **SRS:** AUTH-01-13, AUTH-01-14

## 1. When this is needed

A work-email sign-up whose domain belongs to a verified company becomes a join request to that company
(AUTH-01-12). If the company admin does not decide within the waiting period (`COMPANY_JOIN_REQUEST_TTL_DAYS`,
default 7), the requester can press "Gửi yêu cầu hỗ trợ" once: the request becomes **Escalated**.

Nothing in the product handles an Escalated request. SRS AUTH-01-14 keeps the decision as an internal tool
with no public endpoint, and there is no admin screen. The account has one join request for life (unique
`UserId`), so the requester cannot try again: platform support must decide by hand with this runbook.

## 2. Find the waiting requests

Run in the `job-platform-infra` checkout on the host (prod compose project `job-platform-prod`):

```bash
docker compose -f docker-compose.prod.yml --env-file envs/.env.prod \
  exec postgres psql -U postgres -d job_platform_job -c '
SELECT r."Id", r."CompanyId", c."Name" AS company, r."UserId",
       r."RequesterName", r."RequesterEmail", r."CreatedAt", r."ExpiresAt"
FROM "CompanyJoinRequests" r JOIN "Companies" c ON c."Id" = r."CompanyId"
WHERE r."Status" = '"'"'Escalated'"'"'
ORDER BY r."CreatedAt";'
```

Read-only. `RequesterName`/`RequesterEmail` exist from job-svc with the join-request requester details
(job-svc PR 71); they are null for older requests. Then read the account in auth-svc:

```bash
docker compose -f docker-compose.prod.yml --env-file envs/.env.prod \
  exec postgres psql -U postgres -d job_platform_auth -c \
  'SELECT "Id", "Email", "FullName", "Role", "CompanyId", "IsActive" FROM "Users" WHERE "Id" = '"'"'<UserId>'"'"';'
```

## 3. Decide

Before approving, **confirm the person's identity and their right to represent the company** outside the
platform (for example by phone with the company, or from a reply to the company's public contact address).
The email domain alone proves only that they could receive mail at that domain.

What each decision does:

| Decision | Effect |
|---|---|
| `approve` | auth-svc links the account to the company (it becomes a Recruiter). job-svc then makes the requester the **company admin** (`Companies."CreatedBy"`) in place of the current admin and revokes the previous admin's unused invite codes. Status `SupportApproved`. |
| `reject` | Status `SupportRejected`. Final: the account cannot send another join request. |

Approval transfers the company to the requester. Use it only when the current admin is gone (left the
company, lost access) and the company has confirmed the requester takes over.

The call goes straight to job-svc on the internal `backend` network, never through the gateway. The .NET
images have no curl, so use a throwaway curl container on that network:

```bash
set -a; . envs/.env.prod; set +a   # JOB_INTERNAL_TOKEN_FOR_AUTH
docker run --rm --network job-platform-prod_backend curlimages/curl:8.11.1 -sS -X POST \
  "http://job:5002/api/internal/company-join-requests/<Id>/support-decision" \
  -H "Authorization: Bearer ${JOB_INTERNAL_TOKEN_FOR_AUTH}" \
  -H "Content-Type: application/json" \
  -d '{"decision":"approve","reason":"<how identity was confirmed>","operator":"<your name>"}'
```

| Response | Meaning | Next step |
|---|---|---|
| `200` with `"status":"SupportApproved"` / `"SupportRejected"` | Done | Tell the requester; they sign in again to get the Recruiter role |
| `409 JOIN_REQUEST_STATE_INVALID` | Not Escalated any more, or decided at the same time | Re-run the query in section 2 |
| `404` | No request (`JOIN_REQUEST_NOT_FOUND`) or no company (`COMPANY_NOT_FOUND`) with that id | Check the id |
| `409 ACCOUNT_ALREADY_HAS_COMPANY` | The account already belongs to another company | Request stays Escalated; reject it or sort out the other company first |
| `503 AUTH_LINK_UNAVAILABLE` | auth-svc could not link the account | Request stays Escalated; retry later (the link is idempotent) |
| `401` | Wrong or missing token | Check `JOB_INTERNAL_TOKEN_FOR_AUTH` in `envs/.env.prod` |
| `422 SUPPORT_DECISION_INVALID` | `decision` not `approve`/`reject`, or `operator` missing or over 128 characters | Fix the body |

`reason` and `operator` are written to the job-svc log with the decision (event "Support decision"). Keep the
reason specific: it is the only audit trail.

## 4. Keep an eye on the queue

Run the query in section 2 at least weekly while the platform is in use. An Escalated request has no
deadline and no notification, so it waits until someone looks.

If escalations become regular, build the admin screen instead (job-svc `GET /api/admin/company-join-requests`
and a decision endpoint behind the gateway `Admin` policy, plus a page under `/admin`). That changes
AUTH-01-14 ("no public endpoint"), so it needs an SRS update first.
