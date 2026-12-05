# Traceability

**Owner:** Khaja Shabbir Ahmed (Planning & Process Lead) · **Backup / Reviewer:** Hamza Bashar
**Gate:** A6 — Final Cycle 2 Release · **Last updated:** 2026-12-04 · **Tracking issues:** #120 (A6), #88 (A5), #43 (A4)

**Post-release record.** This update was written **after** the `a6-final-release` tag (`b706888`) and is not part of the tagged release; the version in the tag is the A5 version of this file. Everything below describes the release **as tagged**. Work merged after the tag is not counted.

**Basis.** The tagged commit `b706888`; `git diff e9f93e6 b706888 -- src pom.xml .github` is empty, so the application code is the A5 code (PR #97). Final tests ran on `180a07a`, which has the same code: FT-101 `mvn test` 36/36, FT-102 17 HTTP steps 17/17, FT-103 restart, CI run #64 ([`final-test-evidence.md`](../testing/final-test-evidence.md)); CI run #70 passed on the tagged commit. Defect dispositions are from [`defect-review.md`](../quality/defect-review.md) (#132); workflow history from [`workflow-traceability.md`](../release/workflow-traceability.md) (#121).

**Status key**

- **Verified:** the code is in the release, and every acceptance criterion was checked on it.
- **Verified, partly manual:** verified on the release code, but some acceptance criteria were checked by hand only; their automated test is in PR #95, which is not in the release.

## 1. Requirement Traceability

Test case (TC) and run (RUN) IDs are in [`test-cases.md`](../testing/test-cases.md) and [`test-evidence/2026-10-29-local-test-runs.md`](../../test-evidence/2026-10-29-local-test-runs.md); FT IDs and steps in `final-test-evidence.md`; LIM IDs in [`known-limitations.md`](../release/known-limitations.md).

| Requirement | Acceptance Criteria | Issue / Task | PR → Commit | Automated Tests (FT-101) | Final HTTP Run (FT-102 steps) | Status | Limitations / Findings |
|---|---|---|---|---|---|---|---|
| REQ-001 Student submits a request | AC-REQ-001-01, -02 | #33 (TASK-103), #31 (TASK-102) | #61 → `49adb8e`; #67 → `a06910c`..`8eb2296` | `CampusConnectAppSubmitTest` (8) | 2, 3, 15, 17 | Verified | LIM-005, LIM-009; RF-01, RF-03..RF-05 fixed |
| REQ-002 Staff view the list | AC-REQ-002-01..-04 | #34 (TASK-104), #31 | #76 → `8ba1ca0` | `RoleCheckServiceTest` (-03); `headerRoleWorksWithAnyQueryParameters` (a listed request appears) | 1, 4, 5, 11, 16 | Verified, partly manual: -02 (empty list) and -04 (new request visible) by FT-102 only | LIM-004; RF-02 fixed |
| REQ-003 Status: Open → In Progress → Resolved only | AC-REQ-003-01..-05 | #35 (TASK-105), #96 | #58 → `a897b31`; #73 → `0dfec52`; #97 → `a8a2872` | `RequestStatusTest` (9); `RoleCheckServiceTest` (-04); `statusChangeWithPatchSucceeds`, `statusChangeWithPostIsRejectedAndStatusUnchanged` | 6, 7, 8, 9, 10, 12, 13, 14 | Verified, partly manual: -05 (change visible in the list) by FT-102 only | LIM-007, LIM-008, LIM-010; RF-07, CRF-024 accepted |
| REQ-004 Synthetic data only | AC-REQ-004-01 | #31, #33 | #58 → `a897b31` | None that can fail (CRF-009, accepted) | All steps use synthetic data | Verified by inspection: TC-011 on `e9f93e6` (RUN-010) | — |
| REQ-005 Nothing lost while running | AC-REQ-005-01 | #31, #39 (TASK-109) | #58 → `a897b31`; #67 → `553f205` | `InMemorySupportRequestRepositoryTest` (5); `storageFailureReturns500AndNeverSuccess` | 4, 12 (no restart); FT-103: a restart loses everything | Verified, partly manual: the list after a change by FT-102 only (automated in #95); holds within one run only (FT-103) | LIM-001 |
| REQ-006 Role logic in one place | AC-REQ-006-01 | #32 (TASK-110), #29 (TASK-111), #96 | #57 → `663fbd0`; #71 → `0627263`; #97 → `a8a2872` | `RoleCheckServiceTest` (9); `CampusConnectAppRoleTransportTest` (5) | 5, 6, 11, 16, 17 | Verified (TC-010 code review) | LIM-002; RF-06 fixed; ADR-0003 not in the release (#56) |

**Summary:** all six requirements are verified on the release code. Three (REQ-002, REQ-003, REQ-005) rely on the manual HTTP run for some criteria, because the automated tests for them are in PR #95, which was not merged (MT-03). REQ-004 is verified by inspection, not by a test.

## 2. Requirement to Demo Step, Release Note and Release Baseline

The demo path is FT-102 steps 1, 2, 4, 7, 8 and 12 ("Demo Path" in `final-test-evidence.md`). Release-note entries are the "What Shipped" rows in [`final-release-notes.md`](../release/final-release-notes.md) (#131).

| Requirement | Demo Step (FT-102) | Release Note Entry | Release Baseline |
|---|---|---|---|
| REQ-001 | 2 (student submits); 3 (missing fields rejected) | "Simulated student can submit a synthetic support request" | `a6-final-release` → `b706888` |
| REQ-002 | 1 (empty list); 4 (staff sees the request); 5 (student denied) | "Simulated staff can view the list of submitted support requests" | `a6-final-release` |
| REQ-003 | 7, 8 (Open → In Progress → Resolved); 9 (backward move refused) | "Simulated staff can update a request's status along OPEN -> IN_PROGRESS -> RESOLVED" | `a6-final-release` |
| REQ-004 | Synthetic data in every step | Listed under the submit capability (REQ-004) | `a6-final-release` |
| REQ-005 | 12 (list after the changes, no restart) | Listed under submit and status update (REQ-005); LIM-001 in Known Limitations | `a6-final-release` |
| REQ-006 | 5, 6 (student denied list and status change) | Listed under all three capabilities (REQ-006); LIM-002 in Known Limitations | `a6-final-release` |

The release notes write the tag as `A6-final-release` and give no commit hash; the tag is lowercase `a6-final-release` on `b706888` (section 4).

## 3. Defect Traceability

The full disposition of all 38 defects is in `defect-review.md` (#132): 22 Fixed, 9 Deferred, 3 Accepted, 3 Removed from scope, 1 Open. The ones that affect requirements:

| Defect | Requirement | Found | Fix: Issue → PR → Commit | Regression Proof | Release Disposition |
|---|---|---|---|---|---|
| RF-06 / CRF-003 / CRF-023: role read from `?role=`; `POST` accepted for status changes | REQ-006, REQ-003 | RUN-005 (A4); #56 review | #96 → #97 → `a8a2872` (approved before merge) | `CampusConnectAppRoleTransportTest` (3 of 5 fail on the old code); FT-102 steps 11, 14 | Fixed |
| RF-02: staff list returned only a count | REQ-002 | RUN-005 (A4) | #34 → #76 → `0fae726` | `headerRoleWorksWithAnyQueryParameters`; FT-102 step 4 | Fixed |
| RF-01, RF-03..RF-05: compile error and JSON handling | REQ-001 | RUN-003, RUN-005 (A4) | #33 → #67 → `a06910c`..`8eb2296` | `CampusConnectAppSubmitTest` (6 of 8 fail on the old code); every CI build | Fixed |
| RF-07: unknown status gives a misleading message | REQ-003 | FM-08 (A6) | — | FT-102 step 13 | Accepted |
| CRF-006, CRF-007, CRF-010: Data Layer findings | REQ-005 | #58 review (A4) | #95 (approved, not merged) | Tests in #95 only | Deferred (MT-03) |
| CRF-009: synthetic flag always true | REQ-004 | A4 review | — | TC-011 inspection (RUN-010) | Accepted |

## 4. Release Baseline

- **Tag:** `a6-final-release` (lowercase) → `b706888`, the merge of PR #131 on 2026-12-03 at 23:53, the last merge before the tag. The GitHub Release "Final Release" was published at 23:54. One tag, created once.
- **Check:** `git ls-remote --tags origin` shows `a6-final-release` on `b706888`; CI run #70 passed on it; `git diff 180a07a b706888 -- src pom.xml .github` is empty, so the tested code is the released code.
- **Not in the release:** PRs #128 (runbook, MT-06) and #130 (A6 README) were approved shortly before the tag but not merged; PR #95 (MT-03) and #56 (ADR-0003) were approved but not merged. This file, `traceability-summary.md` and `workflow-traceability.md` were written after the tag.
- **A5 for comparison:** `a5-cycle1-release` → `b3613ae` and `a5-cycle1-release_` → `1bb17f4` (R-006).

## 5. Task and Issue Traceability

### Cycle 1 Build Tasks (A4)

| Task | Issue | Owner / Backup | PR | Commits | Status at the Tag |
|---|---|---|---|---|---|
| TASK-111 Framework, transport and role ADR | #29 (open) | Sydel Ugwu / Hamza Bashar | #56 (approved, not merged) | — | ADR not in the release; code matches it since #97 |
| TASK-101 Maven skeleton | #30 (closed) | Sydel Ugwu / Nova Kurul | #57 (through #61) | `663fbd0` | Done |
| TASK-102 Data Layer | #31 (closed) | Sydel Ugwu / Hamza Bashar | #58 (through #61); #95 (not merged) | `a897b31` | Done; CRF-006/007 deferred |
| TASK-110 Role check in one place | #32 (closed) | Hamza Bashar / Khaja Shabbir Ahmed | #71 | `663fbd0`, `0627263` | Done |
| TASK-103 Submit request | #33 (closed) | Khaja Shabbir Ahmed / Sydel Ugwu | #61, #67 | `49adb8e`; `a06910c`..`8eb2296` | Done |
| TASK-104 Staff list | #34 (closed) | Joanelis Rivera Matos / Khaja Shabbir Ahmed | #76 | `0fae726` (merge `8ba1ca0`) | Done |
| TASK-105 Status change | #35 (closed) | Hamza Bashar / Joanelis Rivera Matos | #70, #73, #97 | `a897b31`, `49adb8e`, `0dfec52`, `a8a2872` | Done |
| TASK-106 Unit tests | #36 (open) | Hamza Bashar / Sydel Ugwu | #71, #73; #62 (never merged) | `0627263`, `0dfec52` | Done on `main`; issue still open |
| TASK-107 CI | #37 (closed) | Nova Kurul / Hamza Bashar | #72 | merge `fca18d9` | Done |
| TASK-108 Logging | #38 (open) | Nova Kurul / Joanelis Rivera Matos | #60 (never merged) | `49adb8e` (`AuditLogger`) | Logger in the release; issue still open |
| TASK-109 End-to-end run | #39 (closed) | Joanelis Rivera Matos / Khaja Shabbir Ahmed | #102 (A5), #133 (A6) | — | Done: FT-002 (A5) and FT-102 on `180a07a` (A6) |

### A5 Deliverables

| Issue | Deliverable | Owner / Backup | PR | Status |
|---|---|---|---|---|
| #79 | A5 release evidence README | Sydel Ugwu / Nova Kurul | #93 | Merged |
| #80, #90 | Release notes; presentation index and demo script | Joanelis Rivera Matos / Sydel Ugwu | #92 | Merged (2026-11-10) |
| #81 | Release baseline | Khaja Shabbir Ahmed / Hamza Bashar | Tags | Closed: two tags (section 4) |
| #82 | Changed-file summary since A4 | Sydel Ugwu / Nova Kurul | #94 | Merged |
| #83 | Final testing evidence | Hamza Bashar / Khaja Shabbir Ahmed | #102 | Merged |
| #84, #87 | CI/CD final evidence; AI-use log final update | Nova Kurul / Joanelis Rivera Matos | #99 | Merged (without a review) |
| #85 | Defect review summary | Hamza Bashar / Khaja Shabbir Ahmed | #101 | Merged |
| #86 | Known limitations and residual risks | Khaja Shabbir Ahmed / Hamza Bashar | #98 | Merged |
| #88 | Traceability update | Khaja Shabbir Ahmed / Hamza Bashar | #100, #104 | Merged |
| #89 | Release workflow evidence | Hamza Bashar / Khaja Shabbir Ahmed | #103 | Merged (2026-11-10) |
| #91 | Cycle 2 evidence handoff | Joanelis Rivera Matos / Sydel Ugwu | #93 | Merged |
| #96 | RF-06 fix | Khaja Shabbir Ahmed / Hamza Bashar | #97 | Merged |

### A6 Deliverables

Issues #105–#123, with branch, PR, review outcome, CI run and merge commit for each, are in [`workflow-traceability.md`](../release/workflow-traceability.md) section 2. At the tag: 13 of 19 issues closed by merged PRs; #105 and #116 have approved PRs that were not merged; #107 and #110 are done but still open; #120 and #121 are this post-release update.

## 6. Decision Traceability

| Decision | Affects | Status at the Tag |
|---|---|---|
| ADR-001 Local Java layered architecture | All code | Proposed (R-018) |
| ADR-002 Cycle 1 scope tradeoffs | Deferred capabilities in `scope.md` | Proposed (R-018) |
| ADR-0003 Localhost transport and simulated role | REQ-006, `CampusConnectApp`, `RoleCheckService` | PR #56 approved, not merged; code matches it since #97 (R-014) |
| Q-002 No reopening | REQ-003 | Answered (PR #28); enforced (`RequestStatusTest`); LIM-010; reopening was MT-09 (not started) |
| Q-003 In-memory storage | REQ-005 | Answered; LIM-001; FT-103 confirms data is lost on restart |
| Q-006 Students may edit or cancel | REQ-001, REQ-003 | Answered (PR #28) but not built (LIM-007) |
| Q-007 Who changed status | REQ-003 | Answered (PR #70); LIM-008 |
| CRF-024 `404` instead of `405` for the wrong method | REQ-003 | Accepted (#132 review) |

## 7. Traceability Gaps at the Tag

| Gap | Owner | Next Action |
|---|---|---|
| Automated tests for AC-REQ-002-02, AC-REQ-002-04 and AC-REQ-003-05 are only in PR #95; in the release they are checked by hand (FT-102) | Sydel Ugwu (MT-03) | Merge #95 and re-run the tests |
| ADR-0003 (#56) not merged; ADR-001 and ADR-002 still "Proposed" | Sydel Ugwu | Merge #56; record acceptance |
| The runbook (MT-06, #128) and the A6 README (#130) were approved but not merged before the tag | Sydel Ugwu | Merge them and record them as after the tag |
| The changed-file summary lists `runbook.md` and `assignment6-final-release-package.md` as added in A6 and this file as updated, but at the tag those were not in `main`; it lists the postmortem under `docs/release/` (it is in `docs/operations/`) | Joanelis Rivera Matos, Sydel Ugwu | Correct the summary, or note that it describes PRs not in the release |
| The release notes write the tag as `A6-final-release` with no commit; the presentation index lists mostly A5 files | Joanelis Rivera Matos | Use `a6-final-release` (`b706888`); add the A6 evidence files |
| At the tag, this file was the A5 version (CRF-028: #89 shown as open) and `traceability-summary.md` was the starter template | Khaja Shabbir Ahmed | Fixed after the tag in this update |
| Issues #107 and #110 are done but still open | Joanelis Rivera Matos (#107), Sydel Ugwu (#110) | Close with a link to the tag and to #126 |
| Older PRs #22, #56, #60, #62, #63, #65, #95 still open | Their authors | Merge or close them |

## Change History

| Date | Gate | Change |
|---|---|---|
| 2026-09-24 | A1 | Initial planning traceability baseline created |
| 2026-09-29 | A2 | Corrected REQ-002 alignment; connected requirements to build and verification tasks, proposed owners, reserved estimate IDs, and planned evidence; updated ownership and recorded unresolved dependencies |
| 2026-10-29 | A4 | Rewritten against `main` `0c5f605`: requirements to acceptance criteria, tasks, code, tests and limitations; tasks to issues, branches, PRs and commits; decisions and open gaps. A2 planning-only sections removed (kept in the `a2-planning-estimate` tag). Issue #43 |
| 2026-11-10 | A5 | Updated against `main` `e9f93e6`: added demo step, release-note entry and release baseline for each requirement; defect traceability for RF-06, RF-02 and RF-01..05; A5 deliverables; REQ-002, REQ-003 and REQ-004 statuses updated. Issue #88 |
| 2026-11-10 | A5 | Follow-up after #101 and #102 merged (review CRF-026, CRF-027 on #100): REQ-005 → Verified, partly manual (FT-002); TC-013 done; #83, #85, #88 merged and #89 in review; basis moved to `aaf77c8`. Issue #88 |
| 2026-12-04 | A6 | Post-release update against the tag `a6-final-release` (`b706888`), written after the tag: final tests FT-101..FT-103, FT-102 steps per requirement, final release notes, A6 tag, defect dispositions from #132, A6 deliverables linked to `workflow-traceability.md`, gaps at the tag; CRF-028 fixed (#89 merged through #103). Issue #120 |

## Maintenance

- Update this file in the same PR as changes to requirements, tasks, decisions or tests.
- Change a status only after the check has run on `main`, and name the evidence.
- Keep work in open PRs separate from work on `main`, and work after a tag separate from the tagged release.
- Disclose AI-assisted changes in `docs/ai/ai-use-log.md` and record the human review.
- The Planning & Process Lead reviews traceability at each phase gate.
