# Release Traceability Summary

**Owner:** Khaja Shabbir Ahmed (Planning & Process Lead) · **Backup / Reviewer:** Hamza Bashar · **Tracking issue:** #120

**Post-release record.** At the `a6-final-release` tag this file was still the starter-kit template. It was filled in on 2026-12-04, **after** the tag, and is not part of the tagged release. It summarises the release as tagged; the full detail is in [`traceability.md`](../planning/traceability.md).

## Release Identification

**Release / Version:** Final Release (Cycle 2)
**Git Tag / Commit:** `a6-final-release` → `b706888` (merge of PR #131, 2026-12-03); GitHub Release "Final Release"
**Release Gate / Milestone:** A6 — Final Cycle 2 Release

The application code in the release is unchanged since `e9f93e6` (A5, PR #97); Cycle 2 changed documents only. Final tests ran on `180a07a`, which has the same code.

## Requirements Coverage

| Requirement | Acceptance Criteria | Architecture / Design | Implementation | Verification | Release Status | Limitation / Gap |
|---|---|---|---|---|---|---|
| REQ-001 Student submits a request | AC-REQ-001-01, -02 | API-001; ADR-001 (three layers) | `CampusConnectApp`, `SupportRequestService`; PRs #61, #67 | `CampusConnectAppSubmitTest` (8); FT-102 steps 2, 3, 15, 17 | Verified | LIM-005, LIM-009 |
| REQ-002 Staff view the list | AC-REQ-002-01..-04 | API-002 | `CampusConnectApp`, `SupportRequestService`; PR #76 | `RoleCheckServiceTest`; HTTP list test; FT-102 steps 1, 4, 5, 11, 16 | Verified (partly manual) | -02, -04 automated only in PR #95; LIM-004, LIM-006 |
| REQ-003 Forward-only status change | AC-REQ-003-01..-05 | API-003; Q-002 | `RequestStatus`, `SupportRequestService`; PRs #58, #73, #97 | `RequestStatusTest` (9); PATCH-only tests; FT-102 steps 6–10, 12–14 | Verified (partly manual) | -05 automated only in PR #95; LIM-007, LIM-008, LIM-010 |
| REQ-004 Synthetic data only | AC-REQ-004-01 | ADR-002 (no real data) | `SupportRequest` (`synthetic = true`); PR #58 | Inspection TC-011 on `e9f93e6` (RUN-010); no test can fail (CRF-009) | Verified by inspection | — |
| REQ-005 Nothing lost while running | AC-REQ-005-01 | API-004; Q-003 (in memory) | `InMemorySupportRequestRepository`; PRs #58, #67 | `InMemorySupportRequestRepositoryTest` (5); FT-102 steps 4, 12; FT-103 restart | Verified within one run (partly manual) | LIM-001: a restart loses all requests |
| REQ-006 Role logic in one place | AC-REQ-006-01 | API-005; ADR-0003 (PR #56, not merged) | `RoleCheckService`; PRs #57, #71, #97 | `RoleCheckServiceTest` (9); `CampusConnectAppRoleTransportTest` (5); TC-010 review; FT-102 steps 5, 6, 11, 16, 17 | Verified | LIM-002: the role is a simulated header |

## Acceptance-Criteria Coverage

Only the criteria whose evidence differs from the table above:

| Acceptance Criterion | Verification Evidence | Result | Notes |
|---|---|---|---|
| AC-REQ-002-02 Empty list | FT-102 step 1 | Passed | Manual only; automated test in PR #95 |
| AC-REQ-002-04 New submission visible | FT-102 steps 2, 4 | Passed | Manual only; automated test in PR #95 |
| AC-REQ-003-05 Change visible in the list | FT-102 step 12 | Passed | Manual only; automated test in PR #95 |
| AC-REQ-004-01 Synthetic data | TC-011 (RUN-010) | Passed | Inspection; the unit test cannot fail (CRF-009, accepted) |
| AC-REQ-005-01 State kept during the run | FT-102 steps 4, 12; FT-103 | Passed within one run | A restart loses everything (LIM-001) |

## Architectural Decision Coverage

| Decision | Release Impact | Implementation / Contract Evidence | Verification |
|---|---|---|---|
| ADR-001 Local Java layered architecture | Presentation, Logic and Data layers; localhost only | `presentation`, `logic`, `data` packages; API-001..API-005 | TC-010 review; all 36 tests. The ADR is still "Proposed" |
| ADR-002 Cycle 1 scope tradeoffs | Synthetic data; in-memory storage; no web page, search or AI | `scope.md`; LIM-001, LIM-004 | TC-011; known limitations |
| ADR-0003 Localhost transport and simulated role | Role only from `X-Simulated-Role`; `PATCH` only for status | `CampusConnectApp` since PR #97 | `CampusConnectAppRoleTransportTest`; FT-102 steps 11, 14. The ADR itself is in PR #56 and **not in the release** |

## Defect Traceability

From [`defect-review.md`](../quality/defect-review.md): 38 defects, 22 Fixed, 9 Deferred, 3 Accepted, 3 Removed from scope, 1 Open.

| Defect ID | Related Requirement / Criterion | Release Disposition | Verification / Limitation |
|---|---|---|---|
| RF-01, RF-03..RF-05 | REQ-001 | Fixed (PR #67) | `CampusConnectAppSubmitTest`; every CI build |
| RF-02 | REQ-002, AC-REQ-002-01 | Fixed (PR #76) | HTTP list test; FT-102 step 4 |
| RF-06, CRF-003, CRF-023 | REQ-006, REQ-003 | Fixed (PR #97) | `CampusConnectAppRoleTransportTest`; FT-102 steps 11, 14 |
| RF-07 | REQ-003 | Accepted (misleading message only) | FT-102 step 13 |
| CRF-006, CRF-007 (High) | REQ-005 | Deferred: fix in PR #95, not merged; not reachable through the released API | `defect-review.md` deferred-defect criteria |
| CRF-009 | REQ-004 | Accepted | TC-011 inspection |

## Traceability Gaps

| Gap | Affected Evidence | Release Impact | Owner / Follow-Up | Related Limitation |
|---|---|---|---|---|
| Three acceptance criteria checked by hand only | AC-REQ-002-02, -002-04, -003-05 | A future change could break them unnoticed | Sydel Ugwu: merge PR #95 (MT-03) | — |
| ADR-0003 not in the release | REQ-006 design record | The transport and role decision is only in an open PR | Sydel Ugwu: merge PR #56 | LIM-002 |
| Runbook not in the release | Operational readiness (MT-06) | The file at the tag is the starter template; the written runbook is in PR #128 | Sydel Ugwu: merge #128 | LIM-001 |
| Release notes give the tag as `A6-final-release` and no commit | Release identification | A reader must find the commit from the tag | Joanelis Rivera Matos | — |
| Traceability files not final at the tag | This file and `traceability.md` | Updated only after the tag | Khaja Shabbir Ahmed: this post-release update | — |

## Release Evidence Summary

All six Cycle 1 requirements are verified on the released code. REQ-001 and REQ-006 are covered by automated tests and the final HTTP run; REQ-004 by inspection; REQ-002, REQ-003 and REQ-005 partly by hand, because their remaining automated tests are in PR #95, which was not merged. No requirement is deferred, but the release keeps the Cycle 1 limitations: data is lost on restart (LIM-001) and the role is simulated (LIM-002). Two High defects (CRF-006, CRF-007) are deferred; they cannot be reached through the released API. Cycle 2 did not change the code, so the release claims are the Cycle 1 claims, now backed by final test evidence on the tagged code.

## Review Confirmation

| Reviewer | Date | Review Result / Notes |
|---|---|---|
| Hamza Bashar (backup) | Pending | Review of the post-release update (#120, #121) |
