# Final Test Evidence — Final Release (Cycle 2)

**Owner:** Hamza Bashar (Quality & Review Lead) · **Backup / Reviewer:** Khaja Shabbir Ahmed
**Gate:** A6 — Final Cycle 2 Release · **Tracking issues:** #111 (A6), #83 (A5)
**Last updated:** 2026-12-03 · **Tested commit:** `main` at `180a07a`

This file is the final test and validation record for the release. Every result in the A6 sections was produced on `main` at `180a07a` on 2026-12-03, by Hamza Bashar on macOS with a local JDK and Maven, using synthetic data only. The A5 results (FT-001..FT-004 on `321aef6`) are summarised under Regression; the full A5 version of this file is in git history (`4149af2`).

## Release Manifest

The A5 assessment asked for "one authoritative release manifest" linking the code, the tested commit and the tag. This is it.

| Item | Commit | Notes |
|---|---|---|
| Last change to application code | `e9f93e6` (2026-11-10, PR #97) | No later commit changes `src/`, `pom.xml` or `.github/` |
| Tested commit | `180a07a` (2026-12-03, PR #132) | FT-101..FT-104 below |
| Merges between them | #98, #100, #102, #101, #103, #104, #92, #124, #125, #127, #126, #132 | Documents only. Checked with `git diff e9f93e6 180a07a -- src pom.xml .github` (no output) |
| A5 tags | `a5-cycle1-release` → `b3613ae`; `a5-cycle1-release_` → `1bb17f4` | `b3613ae` is before `e9f93e6` and lacks the RF-06 fix; `1bb17f4` has the final code but not the A6 documents. Neither is the A6 release |
| A6 tag `a6-final-release` | Not created yet | Must point at `180a07a` or a later commit that changes documents only (MT-05, #107) |

**Code freeze rule.** The code is frozen at `e9f93e6`. If any change to `src/`, `pom.xml` or `.github/` merges before the tag (for example PR #95), then:

1. the PR needs a fresh approval on its final commit, not an earlier one (PM-02);
2. FT-101 and FT-102 are run again on the new `main` commit and recorded here;
3. this manifest, `defect-review.md` and the release notes are updated before the tag.

A document-only merge after `180a07a` does not need a re-run. This file cannot list its own merge or later ones; every merge after `180a07a` is listed in the workflow traceability (PR #121), and the tag check is: `git diff 180a07a <tag> -- src pom.xml .github` must be empty.

## Summary

| Evidence ID | Type | What Ran | Result |
|---|---|---|---|
| FT-101 | Unit and integration (automated) | `mvn test` on `180a07a`, 2026-12-03 07:57 CST | 36 run, 0 failures, 0 errors, 0 skipped, BUILD SUCCESS |
| FT-102 | System, manual, demo path, negative tests | 17 HTTP requests to the running server on `180a07a`, 2026-12-03 07:58 CST | 17 of 17 as expected |
| FT-103 | Operational: restart | Server stopped after FT-102, restarted on `180a07a`, then list, 2026-12-03 08:02 CST | `200`, `"count":0`: all requests lost, as documented (LIM-001) |
| FT-104 | CI | `Java CI with Maven` run #64, push to `main` at `180a07a`, 2026-12-03 ~07:54 CST | Success (22 s); 2 deprecation warnings |
| FT-105 | Regression | FT-101/FT-102 compared with A5 (FT-001/FT-002) | No change in any result |
| FT-106 | AI validation | Checks on AI-assisted work | See AI Validation |

## FT-101 — Automated Tests (Unit and Integration)

Command: `mvn test` · Finished: 2026-12-03T07:57:45-06:00 · Total time: 4.594 s

| Test Class | Level | Tests | Failures | Errors | Skipped |
|---|---|---:|---:|---:|---:|
| `RoleCheckServiceTest` | Unit (Logic) | 9 | 0 | 0 | 0 |
| `RequestStatusTest` | Unit (Model) | 9 | 0 | 0 | 0 |
| `InMemorySupportRequestRepositoryTest` | Unit (Data) | 5 | 0 | 0 | 0 |
| `CampusConnectAppRoleTransportTest` | Integration (HTTP through all layers) | 5 | 0 | 0 | 0 |
| `CampusConnectAppSubmitTest` | Integration (HTTP through all layers) | 8 | 0 | 0 | 0 |
| **Total** | | **36** | **0** | **0** | **0** |

```text
[INFO] Tests run: 36, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
[INFO] Finished at: 2026-12-03T07:57:45-06:00
```

Maven reported "Nothing to compile - all classes are up to date", because the code was already compiled locally. The source is identical to `e9f93e6` (see manifest), and CI builds from a clean checkout (FT-104).

## FT-102 — End-to-End Run on the Final Commit

**Setup:** server started with `mvn -q exec:java -Dexec.args="--serve 8080"` on `180a07a`; requests sent with `curl` to `http://127.0.0.1:8080/api/requests`; no restart during the run. Steps 1–12 repeat the A5 run (FT-002). Steps 13–17 are new negative tests for A6.

| Step | Request | Role | Expected | Actual | Result |
|---|---|---|---|---|---|
| 1 | `GET` list, nothing submitted | `STAFF` | `200`, empty list | `200`, `"count":0`, "No requests have been submitted" | Pass |
| 2 | `POST` with category, title, description | `STUDENT` | `201`, system ID, Open | `201`, `REQ-1001`, `OPEN` | Pass |
| 3 | `POST` with only a category | `STUDENT` | `400`, missing fields listed | `400`, `["title","description"]` | Pass |
| 4 | `GET` list | `STAFF` | `200`, the request | `200`, `REQ-1001`, `OPEN` | Pass |
| 5 | `GET` list | `STUDENT` | `403` | `403 ROLE_DENIED` | Pass |
| 6 | `PATCH` status to `IN_PROGRESS` | `STUDENT` | `403`, unchanged | `403 ROLE_DENIED`; still Open at step 7 | Pass |
| 7 | `PATCH` to `IN_PROGRESS` | `STAFF` | `200` | `200`, `IN_PROGRESS` | Pass |
| 8 | `PATCH` to `RESOLVED` | `STAFF` | `200` | `200`, `RESOLVED` | Pass |
| 9 | `PATCH` to `OPEN` (backward) | `STAFF` | `409`, unchanged | `409 INVALID_TRANSITION` | Pass |
| 10 | `PATCH` on `REQ-9999` | `STAFF` | `404` | `404 NOT_FOUND` | Pass |
| 11 | `GET ?role=STAFF`, no header | none | `403` | `403 ROLE_DENIED` | Pass |
| 12 | `GET` list, no restart | `STAFF` | `200`, Resolved | `200`, `REQ-1001`, `RESOLVED` | Pass |
| 13 | `PATCH` with `{"newStatus":"DONE"}` | `STAFF` | `400`, unchanged | `400 VALIDATION_ERROR`, message "Target status must not be null" | Pass (RF-07: message misleading, accepted) |
| 14 | `POST` on the status route | `STAFF` | Refused | `404 Endpoint not found` | Pass (CRF-024: `404`, not `405`, accepted) |
| 15 | `POST` with body `not json at all` | `STUDENT` | `400` | `400`, all three fields listed | Pass |
| 16 | `GET` list with role `ADMIN` | `ADMIN` | `403` | `403 ROLE_DENIED` | Pass |
| 17 | `POST` a request | `STAFF` | `403` (only students submit) | `403 ROLE_DENIED` | Pass |

Selected responses:

```text
== 9 RESOLVED to OPEN
{"status":"INVALID_TRANSITION","missingFields":[],"message":"Invalid status transition from RESOLVED to OPEN (allowed: OPEN -> IN_PROGRESS -> RESOLVED)"}
HTTP 409
== 12 final list (STAFF)
{"status":"SUCCESS","count":1,"requests":[{"id":"REQ-1001","title":"Synthetic wifi issue","summary":"Synthetic test request","submittedAt":"2026-12-03T13:58:53.575150Z","status":"RESOLVED"}]}
HTTP 200
== 13 unknown status value
{"status":"VALIDATION_ERROR","missingFields":["newStatus"],"message":"Target status must not be null"}
HTTP 400
== 15 malformed JSON
{"status":"VALIDATION_ERROR","missingFields":["category","title","description"],"message":"Validation failed; missing or whitespace-only fields: [category, title, description]"}
HTTP 400
== 17 staff cannot submit
{"status":"ROLE_DENIED","missingFields":[],"message":"Role 'STAFF' is not authorized for action 'SUBMIT_REQUEST' (requires STUDENT)"}
HTTP 403
```

### Demo Path

Steps 1, 2, 4, 7, 8 and 12 are the demonstration path: empty list → student submits → staff sees it → In Progress → Resolved → list shows Resolved. All passed on the final commit without a restart.

### Runtime Log During the Run

The server wrote one audit line per request, except step 14:

```text
level=INFO  | event=SUBMISSION_CREATED   | role=STUDENT | requestId=REQ-1001 | outcome=SUCCESS  | details=Created synthetic support request (category='IT Help') with status OPEN
level=WARN  | event=TRANSITION_REJECTED  | role=STAFF   | requestId=REQ-1001 | outcome=REJECTED | details=Invalid status transition from RESOLVED to OPEN (allowed: OPEN -> IN_PROGRESS -> RESOLVED)
level=WARN  | event=TRANSITION_REJECTED  | role=STAFF   | requestId=REQ-1001 | outcome=REJECTED | details=Target status must not be null
level=WARN  | event=SUBMISSION_REJECTED  | role=STUDENT | requestId=N/A      | outcome=REJECTED | details=Validation failed; missing or whitespace-only fields: [category, title, description]
level=WARN  | event=ROLE_DENIED          | role=ADMIN   | requestId=N/A      | outcome=DENIED   | details=Missing or unrecognized simulated role 'ADMIN' for action 'LIST_REQUESTS' (requires STAFF)
level=WARN  | event=ROLE_DENIED          | role=STAFF   | requestId=N/A      | outcome=DENIED   | details=Role 'STAFF' is not authorized for action 'SUBMIT_REQUEST' (requires STUDENT)
```

(6 of 16 lines shown; timestamps 2026-12-03T13:58:53Z removed for width.)

### Observations

| ID | Observation | Evidence | Effect |
|---|---|---|---|
| FT-OBS-01 | Status-route errors include an empty `"missingFields":[]` | Steps 6, 9, 10, 17 | Cosmetic (accepted, `defect-review.md`) |
| FT-OBS-02 | List uses `id`/`summary`/`status`; other responses use `requestId`/`description`/`requestStatus` | Steps 2 and 4 | Client handles two sets of names (accepted) |
| FT-OBS-03 | **New:** a request that matches no route (unknown path or wrong method) is refused but not logged | Step 14: 17 requests, 16 audit lines; the `404` path at `CampusConnectApp.java:159` returns without logging | An operator cannot see probing or client mistakes on unknown routes. Recorded for `failure-recovery-notes.md` and the observability plan |
| FT-OBS-04 | An unknown status value is logged as `TRANSITION_REJECTED`, not as a validation failure | Step 13 log line | Same cause as RF-07 |

## FT-103 — Restart (Operational)

After FT-102 (which ended with `REQ-1001` Resolved), the server was stopped with `Ctrl+C` and started again with the same command on `180a07a`.

```text
$ curl -s -w "\nHTTP %{http_code}\n" -H "X-Simulated-Role: STAFF" http://127.0.0.1:8080/api/requests
{"status":"SUCCESS","count":0,"requests":[],"message":"No requests have been submitted"}
HTTP 200
```

Server log: `2026-12-03T14:02:56Z | level=INFO | event=REQUEST_LIST_VIEWED | role=STAFF | ... | Returned 0 synthetic support request(s) to STAFF view`.

**Result:** the request from FT-102 is gone. This confirms LIM-001 and failure mode FM-04 on the final code: a restart loses every request, and the server starts cleanly with an empty list. Expected and accepted for this release; durable storage is MT-07.

## FT-104 — CI

| Run | Trigger | Commit | Result | Duration |
|---|---|---|---|---|
| `Java CI with Maven` #64 | Push to `main` (Merge pull request #132) | `180a07a` | **Success** (job `build`) | 22 s total; `build` 17 s |

Read from the Actions tab on 2026-12-03 at 08:03 CST. This is CI on the same commit as FT-101..FT-103, built from a clean checkout.

The run reported two warnings, which do not affect the result but should be fixed before GitHub removes support:

| Warning | Effect | Next Action |
|---|---|---|
| Node.js 20 is deprecated; `actions/checkout@v3` and `actions/setup-java@v3` are forced to run on Node.js 24 | None today | Update to `actions/checkout@v5` and `actions/setup-java@v5`. First recorded as a CI limitation in the A4 `ci-evidence.md` (tag `a4-construction-integration`, line 96); that row was dropped when PR #99 replaced the file |
| `setup-java` v3 is deprecated and will no longer receive updates | None today; a future runner change could break the build | Same |

CI builds from a clean checkout with JDK 17 and runs `mvn -B package` and `mvn test` on every pull request to `main` and every push to `main` (`.github/workflows/ci.yml`, unchanged since PR #72).

## FT-105 — Regression (A5 → A6)

| Check | A5 (`321aef6`, 2026-11-10) | A6 (`180a07a`, 2026-12-03) | Change |
|---|---|---|---|
| Automated tests | 36 run, 0 failures (FT-001) | 36 run, 0 failures (FT-101) | None |
| End-to-end steps 1–12 | 12 of 12 (FT-002) | 12 of 12 (FT-102) | None; identical status codes and messages |
| New negative tests 13–17 | Not run | 5 of 5 | Added in A6 |

Regression tests for each fixed defect (from `defect-review.md`), all passing in FT-101:

| Defect | Regression Test |
|---|---|
| RF-02 | `headerRoleWorksWithAnyQueryParameters` |
| RF-03 | `quotesAndBackslashesInFieldsArePreserved` |
| RF-04 | `missingFieldsReturn400ListingEveryMissingField` |
| RF-05 | `validSubmissionReturns201WithSystemAssignedIdStatusAndTime` |
| RF-06, CRF-003 | `roleInQueryStringIsIgnored`, `roleInQueryStringCannotSubmit` (and FT-102 step 11) |
| CRF-001, CRF-023 | `statusChangeWithPostIsRejectedAndStatusUnchanged`, `statusChangeWithPatchSucceeds` |
| CRF-004 | `staffOrMissingRoleCannotSubmit` (and FT-102 step 17) |
| RF-01 | Every CI build (FT-104) |

## FT-106 — AI Validation

CampusConnect has no AI feature, so there is no model behaviour to test. AI validation here means checking the AI-assisted work that went into the release.

| AI-Assisted Work | How It Was Validated | What the Validation Caught |
|---|---|---|
| Test classes `RoleCheckServiceTest`, `RequestStatusTest` (A4) | Run by the author before the PR; run in CI on every push; reviewed | — |
| `curl` scripts for FT-002 and FT-102 | Run by Hamza against the real server; every response compared with the contract | — |
| Defect review (#85, #113) | Reviewed by Khaja against `main` | RF-02 detection timing, #67 test count (A5); CRF-009 wrongly marked Fixed, trend split between A5 and A6 (A6) |
| Postmortem and failure notes (#109, #117) | Reviewed by Khaja against PRs, tags and code | A wrong cross-reference (FT-OBS-03 cited before it existed) |
| Failure-mode and CRF-006/CRF-007 reproductions | Labelled as Claude's runs, not graded evidence; the negative tests were repeated by Hamza in FT-102 | — |

Every AI-assisted change is in `docs/ai/ai-use-log.md` with the human check. In two of the five, the human review found errors in the AI draft, and every AI-assisted item in this table was reviewed before it merged. That is not true of the whole repository: #99 merged with no review and #124 with a comment only (R-021).

## Acceptance Criteria Coverage on the Final Commit

| Criterion | Automated (FT-101) | Manual (FT-102) | Status |
|---|---|---|---|
| AC-REQ-001-01 valid submission | `validSubmissionReturns201WithSystemAssignedIdStatusAndTime`, `clientSuppliedIdStatusAndTimeAreIgnored` | Step 2 | Verified |
| AC-REQ-001-02 missing fields rejected | `missingFieldsReturn400ListingEveryMissingField`, `whitespaceOnlyFieldsCountAsMissing`, `malformedBodyReportsAllFieldsMissing` | Steps 3, 15 | Verified |
| AC-REQ-002-01 staff list content | `headerRoleWorksWithAnyQueryParameters` (request ID listed) | Step 4 (ID, title, time, status) | Verified; fields beyond the ID by manual step only |
| AC-REQ-002-02 empty list | None on `main` (in PR #95) | Step 1 | Verified manually only |
| AC-REQ-002-03 student cannot list | `RoleCheckServiceTest`; `roleInQueryStringIsIgnored` | Steps 5, 11, 16 | Verified |
| AC-REQ-002-04 new submission visible | None on `main` (in PR #95) | Steps 2, 4 | Verified manually only |
| AC-REQ-003-01, -02 forward transitions | `RequestStatusTest`; `statusChangeWithPatchSucceeds` | Steps 7, 8 | Verified |
| AC-REQ-003-03 invalid transitions rejected | `RequestStatusTest` | Steps 9, 13 | Verified |
| AC-REQ-003-04 student cannot change status | `RoleCheckServiceTest` | Step 6 | Verified |
| AC-REQ-003-05 change visible in list | None on `main` (in PR #95) | Step 12 | Verified manually only |
| AC-REQ-004-01 synthetic data only | Not testable (CRF-009, accepted) | Synthetic data only | Verified by inspection (TC-011, RUN-010) |
| AC-REQ-005-01 state kept during the run | `InMemorySupportRequestRepositoryTest` | Steps 4, 12 | Verified (within one run; see FT-103) |
| AC-REQ-006-01 role checks in one place | Code review (TC-010) | — | Verified by review |

## What Was Not Tested

| Gap | Why | Risk | Owner / Next Action |
|---|---|---|---|
| Automated tests for AC-REQ-002-02, AC-REQ-002-04, AC-REQ-003-05 | In PR #95, not merged | Pass manually; a future change could break them unnoticed | Sydel Ugwu (MT-03) |
| Automated end-to-end test over HTTP | `Cycle1AcceptanceTest` calls services (CRF-025) | HTTP path checked end to end by hand only | Future work |
| Concurrent requests, load, long runs | Out of scope (LIM-001, OA-05) | Accepted for a single-user demo | Future work |
| Behaviour after restart beyond an empty list | No persistence | Accepted (LIM-001) | MT-07 |
| Real authentication | Simulated role (LIM-002) | Accepted for synthetic data on localhost | MT-08 |

## Evidence Integrity

- FT-101 and FT-102 were run by Hamza Bashar; the output above is copied from his terminal. `git log --oneline -1` showed `180a07a` before the runs.
- The manifest's document-only claim was checked with `git diff` on `src/`, `pom.xml` and `.github/`.
- Each run was done once.
- AI assistance: Claude prepared the `curl` steps and drafted this file from the terminal output. Disclosed in `docs/ai/ai-use-log.md`.

## Change History

| Date | Change |
|---|---|
| 2026-11-10 | A5 final test evidence (#83), FT-001..FT-004 on `321aef6` |
| 2026-12-03 | A6 final test evidence (#111): release manifest, FT-101..FT-106 on `180a07a`, negative tests, regression and AI validation |
| 2026-12-03 | #133 review: CI action versions corrected to v5; A4 source cited for the CI limitation; FT-106 conclusion limited to what the table shows; FT-OBS-03 wording; manifest points to #121 for later merges |