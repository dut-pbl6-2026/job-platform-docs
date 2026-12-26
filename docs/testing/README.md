# Testing: E2E (forgot/reset password, personal profile) and load

The test code lives in [job-platform-infra](https://github.com/dut-pbl6-2026/job-platform-infra) (`tests/e2e` for Playwright, `tests/load` for k6); run instructions are there. This folder keeps the test design and recorded results.

| File | Contents |
|:--|:--|
| `test-cases.xlsx` / `test-cases.csv` | Test case table (22 cases: 20 Automation, 1 Automation that records a defect, 1 Manual) |
| `CROSS_BROWSER.md` | Cross-browser and device results (historical) |
| `k6/README.md` | Load-test scenarios, pass criteria and results |

The Playwright specs are `password-reset.spec.ts` (11 UI tests for AUTH-01-07/08) and `profile.spec.ts` (10 UI tests for PROFILE-01). Every test records a trace and a screenshot (video on failure) as evidence for the report.

**Resolved (PROF-UI-09):** the web app now calls `/api/profiles/*`, matching the gateway route; it no longer falls back to mock data for profile calls.
