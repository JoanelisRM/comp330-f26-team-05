# Operational Failure and Recovery Notes

**Owner:** Hamza Bashar (Quality & Review Lead) · **Backup / Reviewer:** Khaja Shabbir Ahmed
**Gate:** A6 — Final Cycle 2 Release · **Tracking issue:** #117
**Last updated:** 2026-12-01 · **Status as of:** `main` at `187f385` (application code unchanged since `e9f93e6`)

This file lists the ways the final release can fail, how an operator notices each one, and what to do about it. It covers the system as it is, within its documented limits: a local, single-machine demonstration with synthetic data. Setup and normal operation are in the runbook (`runbook.md`, #116); the signals themselves are described in [`observability-plan.md`](../observability/observability-plan.md).

## Operating Assumptions

The release is only supported under these conditions. If any of them is not true, the failure notes below may not apply.

| ID | Assumption | Why It Matters |
|---|---|---|
| OA-01 | Runs on one developer machine, bound to `127.0.0.1` only | Nothing outside the machine can reach it (LIM-003) |
| OA-02 | Synthetic data only; no real student information | Data loss and the simulated role are acceptable only because of this (LIM-002) |
| OA-03 | JDK 17 and Maven installed; port 8080 free (or another port given) | Otherwise the build or start fails (FM-01, FM-02) |
| OA-04 | An operator is watching the console | The audit log is the only runtime signal; there is no alerting or health check |
| OA-05 | One user at a time | The server handles requests one at a time on a single thread |
| OA-06 | Restarting the server loses all requests, and that is accepted for a demo | LIM-001; there is nothing to back up or restore |

## Failure Modes

**Verified** means the behaviour was reproduced on a local build of the `main` code on 2026-12-01 (see Verification). **From code** means it was read from the source and not run.

| ID | Failure | Trigger | What the Operator Sees | Effect | Recovery | Evidence |
|---|---|---|---|---|---|---|
| FM-01 | Build fails | A change that does not compile; wrong JDK | `mvn` prints `BUILD FAILURE`; CI check fails on the PR | No new version can start; the last good build still works | Do not merge. If already merged, revert the merge commit (see Rollback) | RF-01 in A4 (74 compile errors, RUN-003); CI since #72 |
| FM-02 | Port already in use | Another program, or a second copy, is using the port | `java.net.BindException: Address already in use`; the process exits | Server does not start | Stop the other process, or start on another port: `--serve 8081` | Verified |
| FM-03 | Invalid port argument | Non-numeric port, e.g. `--serve abc` | `NumberFormatException`; the process exits | Server does not start | Pass a number | Verified |
| FM-04 | Server stops or is restarted | `Ctrl+C`, terminal closed, crash, machine sleep | Requests fail with "connection refused" (curl exit code 7) | **All requests are lost**; after restart the list is empty and IDs start again at `REQ-1001` | Restart with the start command. Data cannot be recovered; requests must be submitted again | Verified; LIM-001 |
| FM-05 | Unexpected error while handling a request | A runtime exception in any layer, e.g. storage failure | HTTP `500` with `"status":"ERROR"`; log line `level=ERROR event=REQUEST_FAILED` with the exception type | That request fails; it is **never reported as a success** | Read the log line; retry. If it repeats, restart (FM-04 applies) and report a defect | Test `storageFailureReturns500AndNeverSuccess`; from code |
| FM-06 | Missing or wrong role | No `X-Simulated-Role` header, an unknown role, or the role put in the URL | HTTP `403 ROLE_DENIED`; `WARN ROLE_DENIED` log line naming the role and the action | Request refused; nothing changed | Send the correct header | FT-002 steps 5, 6, 11; `RoleCheckServiceTest` |
| FM-07 | Invalid input | Missing fields, whitespace, malformed JSON | HTTP `400 VALIDATION_ERROR` listing every missing field; `WARN SUBMISSION_REJECTED` | Request refused; nothing stored | Fix the request body | FT-002 step 3; `CampusConnectAppSubmitTest` |
| FM-08 | Unknown status value | `{"newStatus":"DONE"}` | HTTP `400`, but the message says "Target status must not be null" | Request refused; status unchanged | Use `IN_PROGRESS` or `RESOLVED`. The message is misleading; new finding, recorded here as FM-08 | Verified |
| FM-09 | Invalid transition or unknown request | Resolved → Open; an ID that does not exist | `409 INVALID_TRANSITION` or `404 NOT_FOUND`; `WARN TRANSITION_REJECTED` | Request refused; status unchanged | None needed; this is correct behaviour | FT-002 steps 9, 10; `RequestStatusTest` |
| FM-10 | Wrong HTTP method on the status route | `POST` instead of `PATCH` | `404 Endpoint not found` (not `405`) | Request refused | Use `PATCH` | Verified; CRF-024 (accepted, #132 review) |
| FM-11 | Audit log lost | The terminal is closed, or output was not saved | No record of what happened | Events cannot be investigated afterwards | Start with output saved: `... --serve 8080 \| tee campusconnect.log` | From code: the log only goes to the console |
| FM-12 | Memory grows over a long run | Many requests over a long time | Slower responses; eventually out of memory | Server stops (then FM-04) | Restart | From code: every request and every log entry is kept in memory with no limit. Not a risk for a demo |
| FM-13 | Slow request blocks others | One slow client | Other requests wait | Delay only | None needed for one user (OA-05) | From code: the JDK server's default handler runs on one thread |
| FM-14 | Release tag on the wrong commit | Tag created before the last merge | `git ls-remote --tags origin` shows a commit older than `main` | The graded release is not the tested code | Create the tag only after the last merge and check it; never move a submitted tag | R-006 (A1, A2, A5) |

## Detection Signals

| Signal | Where | What It Tells You |
|---|---|---|
| Startup line `listening on http://127.0.0.1:<port>` | Console | Server started; FM-02/FM-03 did not happen |
| `level=WARN` audit lines | Console | A request was refused (role, validation, transition); expected behaviour, not a fault |
| `level=ERROR event=REQUEST_FAILED` | Console | An unexpected error (FM-05); investigate |
| HTTP `500` | Client | Same as above, seen from the client |
| Connection refused | Client | Server is not running (FM-04) |
| Red CI check on a PR or on `main` | GitHub Actions | Build or test failure (FM-01) |
| Empty list after a restart | `GET /api/requests` | Expected after FM-04, not a separate fault |

There is no health endpoint. To check the server is up, send `GET /api/requests` with `X-Simulated-Role: STAFF` and expect `200`.

## Rollback and Recovery

**Rolling back a bad change.** The release is built from source, so rollback means returning the code to the last good commit:

1. Find the merge commit that introduced the problem: `git log --first-parent main`.
2. Revert it on a branch: `git revert -m 1 <merge-commit>`, open a PR, and wait for CI and an approval.
3. After it merges, stop the server, rebuild (`mvn -B package`) and start it again.

There is no data to roll back, because nothing is stored between runs. Do not move or delete a submitted tag; tag a new commit instead.

**Recovering after a crash or restart.** Start the server again and confirm the startup line. All requests from the previous run are gone (LIM-001), so the demo must start again from an empty list. For a presentation, do not restart the server between the submit and list steps.

## What the Release Cannot Recover From

| Situation | Why | Future Work |
|---|---|---|
| Any restart during use | No durable storage | MT-07 (SQLite) |
| Someone claiming to be staff | Role is a header, not a login | MT-08 (authentication) |
| Investigating an event after the terminal closed | Log is console only | Write the audit log to a file |
| Knowing the server is down without trying it | No health check or alerting | Health endpoint |

## Verification

Reproduced on 2026-12-01 against a local build of the `main` source (`981e2aa`), compiled with `javac` and started with `--serve 8091`:

| Failure Mode | Command | Result |
|---|---|---|
| FM-02 | Start a second server on the same port | `java.net.BindException: Address already in use` |
| FM-03 | `--serve abc` | `java.lang.NumberFormatException: For input string: "abc"`; process exits |
| FM-04 | Submit one request, stop the server, list; restart, list | Connection refused; after restart `"count":0` |
| FM-08 | `PATCH .../status` with `{"newStatus":"DONE"}` | `400`, message "Target status must not be null" |
| FM-10 | `POST .../status` | `404 Endpoint not found` |

These runs were done by Claude in a sandbox while drafting this file and are not graded test evidence. The final test evidence (#111) repeats the negative tests on the frozen release commit.

## Change History

| Date | Change |
|---|---|
| 2026-12-01 | First version (#117) |
| 2026-12-02 | Review fixes: FM-08 cited as its own finding; basis moved to `187f385` (#127 review) |
| 2026-12-02 | FM-10: CRF-024 now Accepted (#132 review) |