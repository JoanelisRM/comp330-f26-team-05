# Defect Review

**Owner:** Hamza Bashar (Quality & Review Lead) · **Backup / Reviewer:** Khaja Shabbir Ahmed
**Gate:** A6 — Final Cycle 2 Release · **Tracking issues:** #113 (A6 final defect review), #85 (A5)
**Last updated:** 2026-12-02 · **Status as of:** `main` at `7ddbe55`

This is the final defect review for the course. Every defect found in Cycle 1 and Cycle 2 has a final disposition, an owner and, where it was fixed, the test or check that proves it stays fixed. The A5 version of this file (`7a6efe2`) is replaced; its history is kept in git.

## Review Scope

**Review date:** 2026-12-02
**Period:** A4 (2026-10-29) to A6 (2026-12-02)
**Code reviewed:** application code on `main` is unchanged since `e9f93e6` (PR #97, 2026-11-10). Every merge since then changed documents only. The test results below therefore apply to the current `main`.
**Defects reviewed:** 38

| ID range | What it is | Where it is recorded |
|---|---|---|
| RF-01..RF-06 | Runtime findings from local builds and HTTP checks (A4) | [`known-limitations.md`](../release/known-limitations.md), `test-evidence/2026-10-29-local-test-runs.md` |
| RF-07 | Runtime finding from the A6 failure-mode check | [`failure-recovery-notes.md`](../operations/failure-recovery-notes.md) (FM-08) |
| CRF-001..CRF-023 | Code review findings (A4) | [`code-review-a4.md`](../reviews/code-review-a4.md); PRs #56, #58, #62, #66, #74 |
| CRF-024, CRF-025 | Code review findings (A5) | PR #97 (CRF-024), PR #95 (CRF-025) |
| CRF-026..CRF-031 | Document review findings (A5–A6) | PRs #100 (CRF-026, CRF-027), #104 (CRF-028), #125 (CRF-029, CRF-030), #126 (CRF-030, CRF-031) |

Not counted as defects: known limitations LIM-001..LIM-010, which are accepted scope rather than faults, and the A5 test observations FT-OBS-01 and FT-OBS-02 (see Observations).

### Disposition Rules

| Disposition | Meaning |
|---|---|
| **Fixed** | The fix is on `main` and a test, inspection or check proves it |
| **Deferred** | Not fixed on `main`. Has an owner, impact, reproduction evidence and an acceptance criterion for closing it |
| **Accepted** | Left as is for this release on purpose; impact is low and stated |
| **Removed from scope** | The defective artifact never reached `main`, so the defect is not in the release |
| **Open** | Fixed on a branch, or not yet fixed, with the release still to be tagged |

A fix in an approved but unmerged pull request is **not** Fixed.

## Defect Summary

| Measure | Count |
|---|---:|
| Total defects reviewed | 38 |
| Fixed | 22 |
| Deferred | 9 |
| Accepted | 3 |
| Removed from scope | 3 |
| Open | 1 |
| Critical | 0 |
| High | 4: RF-01, RF-02 (Fixed); CRF-006, CRF-007 (Deferred, cannot be triggered by the released code) |

Five of the nine deferred defects wait on one pull request, #95 (approved, merge conflict in `ai-use-log.md`), three wait on #56 (ADR-0003), and CRF-008 needs a design decision. Merging #95 would close four of its five; CRF-025 also needs an acceptance test over HTTP. The one open defect, CRF-028, is a document finding that Khaja will fix in #120.

## Final Disposition of Each Defect

| ID | Summary | Severity | Disposition | Owner | Evidence / Regression Proof |
|---|---|---|---|---|---|
| RF-01 | Build failed: 74 compile errors in `CampusConnectApp.java` | High | Fixed | Khaja Shabbir Ahmed | PR #67. CI builds every PR and push to `main`; CI run #62 on `7ddbe55` passed (#132 review) |
| RF-02 | `GET /api/requests` returned a count, not the requests | High | Fixed | Joanelis Rivera Matos | PR #76. Test `headerRoleWorksWithAnyQueryParameters`; FT-002 step 4 |
| RF-03 | Value with an escaped quote was cut off; invalid JSON | Medium | Fixed | Khaja Shabbir Ahmed | PR #67. Test `quotesAndBackslashesInFieldsArePreserved` |
| RF-04 | Validation-error response was not valid JSON | Medium | Fixed | Khaja Shabbir Ahmed | PR #67. Test `missingFieldsReturn400ListingEveryMissingField` |
| RF-05 | Submit response left out `submittedAt` and `description` | Medium | Fixed | Khaja Shabbir Ahmed | PR #67. Test `validSubmissionReturns201WithSystemAssignedIdStatusAndTime` |
| RF-06 | Role could be passed in the URL (`?role=`) | Low | Fixed | Khaja Shabbir Ahmed | PR #97. Tests `roleInQueryStringIsIgnored`, `roleInQueryStringCannotSubmit`; FT-002 step 11 |
| RF-07 | Unknown status value (`"DONE"`) returns 400 with the message "Target status must not be null" | Low | Accepted | Hamza Bashar (reported) | Request is correctly refused and status unchanged; only the message is wrong. Reproduced 2026-12-01 (FM-08) |
| CRF-001 | Status endpoint accepted `POST` as well as `PATCH` | Medium | Fixed (code) | Khaja Shabbir Ahmed | PR #97. Test `statusChangeWithPostIsRejectedAndStatusUnchanged`. ADR-0003 text waits on #56 |
| CRF-002 | Invalid transition listed as "409 / 400" in ADR-0003 | Low | Deferred | Sydel Ugwu | ADR fixed in `47b4379`, PR #56 not merged. Code returns `409` (FT-002 step 9) |
| CRF-003 | Role in the URL leaks into history and logs | Medium | Fixed (code) | Khaja Shabbir Ahmed | PR #97 (same tests as RF-06). ADR-0003 text waits on #56 |
| CRF-004 | Staff-submit rule left open in ADR-0003 | Low | Deferred | Sydel Ugwu | ADR fixed in `47b4379`, PR #56 not merged. Code denies staff: test `staffOrMissingRoleCannotSubmit` |
| CRF-005 | ADR-0003 said "Verified" before tests ran | Low | Deferred | Sydel Ugwu | ADR fixed in `47b4379`, PR #56 not merged |
| CRF-006 | `save` silently replaces a request with the same ID | High | Deferred (mitigated) | Sydel Ugwu | See Deferred Defects |
| CRF-007 | `clear()` on the production interface can wipe all requests | High | Deferred (mitigated) | Sydel Ugwu | See Deferred Defects |
| CRF-008 | Data Layer generates IDs; API-001 says the Logic Layer does | Low | Deferred | Sydel Ugwu | Behaviour is correct; code and contract disagree |
| CRF-009 | `synthetic` is always `true`, so the REQ-004 test cannot fail | Low | Accepted | Khaja Shabbir Ahmed | `synthetic` is still hard-coded (`SupportRequest.java:35`), so the unit test still cannot fail. REQ-004 is verified by inspection instead: TC-011, Pass (RUN-010, PR #100) |
| CRF-010 | Missing Data Layer tests: unknown / `null` / blank ID, empty list, duplicate save | Medium | Deferred | Sydel Ugwu | 3 tests in PR #95, not merged |
| CRF-011 | Rejected-transition test labelled with a success criterion | Low | Removed from scope | Sydel Ugwu | The file was in PR #62, which never merged; `test-strategy.md` on `main` is correct |
| CRF-012 | Student-denied test mapped to a code-review criterion | Low | Removed from scope | Sydel Ugwu | Same as CRF-011 |
| CRF-013 | "Implemented & Passing" claims with no evidence linked | Low | Removed from scope | Sydel Ugwu | Same as CRF-011 |
| CRF-014 | Missing Logic Layer tests (list content, empty list, state after changes, unknown ID) | Medium | Deferred | Sydel Ugwu, Hamza Bashar | Backward and same-status moves covered by `RequestStatusTest` (#73); the rest in `Cycle1AcceptanceTest` (#95, not merged). Covered manually by FT-002 steps 1, 4, 10, 12 |
| CRF-015..CRF-019 | Out-of-date statements in the risk register and known limitations (5) | Low | Fixed | Khaja Shabbir Ahmed | `38ba88a`, PR #66 |
| CRF-020..CRF-022 | Missing PRs and wrong owners in traceability (3) | Low | Fixed | Khaja Shabbir Ahmed | `fef4b2a`, `a99c99a`, PR #74 |
| CRF-023 | Code did not match ADR-0003 (`POST`, `?role=`) | Medium | Fixed | Khaja Shabbir Ahmed | PR #97; `CampusConnectAppRoleTransportTest` (5 tests) |
| CRF-024 | Wrong method on the status route returns `404`, not `405` | Low | Accepted | Khaja Shabbir Ahmed | Request is still refused (FM-10, reproduced 2026-12-01). Changing it would touch the HTTP contract for no user benefit in this release. Agreed in #132 review |
| CRF-025 | `Cycle1AcceptanceTest` calls the services, not HTTP | Low | Deferred | Sydel Ugwu | Belongs to #95; HTTP paths covered by `CampusConnectAppSubmitTest`, `CampusConnectAppRoleTransportTest` and FT-002 |
| CRF-026 | Traceability said #83 and #85 had no PR | Low | Fixed | Khaja Shabbir Ahmed | PR #104 |
| CRF-027 | Traceability did not cite the TC-013 run (FT-002) | Low | Fixed | Khaja Shabbir Ahmed | PR #104; `traceability.md` cites FT-002 |
| CRF-028 | Traceability still shows #89 as "Open (approved)" after #103 merged | Low | Open | Khaja Shabbir Ahmed | `traceability.md` lines 90 and 116 on `7ddbe55`; fix planned in #120 |
| CRF-029 | Maturity summary not updated after #124 merged | Low | Fixed | Khaja Shabbir Ahmed | PR #125 |
| CRF-030 | Owners of MT-03, MT-07, MT-09 differed between files | Low | Fixed | Khaja Shabbir Ahmed | PR #125 (`cycle2-maturity-summary.md`) and PR #126 (`task-plan.md`, `re-estimation.md`, merged `7ddbe55`) |
| CRF-031 | Task plan showed #124 work as "In review" after it merged | Low | Fixed | Khaja Shabbir Ahmed | PR #126 (merged `7ddbe55`) |

## Deferred Defects

The A5 assessment asked that open fixes be resolved or explicitly deferred "with issue owner, impact, reproduction evidence and acceptance criterion". These are the deferred defects in that form.

| ID | Owner | Impact if It Happened | Why It Cannot Happen in This Release | Reproduction Evidence | Acceptance Criterion to Close |
|---|---|---|---|---|---|
| CRF-006 | Sydel Ugwu | A request is silently replaced by another with the same ID; the first is lost | The only production call to `save` is in `SupportRequestService` (line 101), with an ID from `nextRequestId()`, which never repeats in one run | Calling `save` twice with `REQ-1001` on the `main` code leaves 1 request, titled with the second one (reproduced 2026-12-02) | PR #95 merged; test `saveRejectsDuplicateRequestIdWithoutOverwritingExistingRecord` passes in CI on `main` |
| CRF-007 | Sydel Ugwu | Any caller can delete every request | No production code calls `SupportRequestRepository.clear()` | Calling `clear()` on the `main` code leaves 0 requests (reproduced 2026-12-02) | PR #95 merged; `clear()` gone from the interface |
| CRF-010 | Sydel Ugwu | Edge cases in the Data Layer are untested | Covered manually: FT-002 steps 1 (empty list) and 10 (unknown ID) | No automated test on `main` for unknown / `null` / blank ID or duplicate save | PR #95 merged; 3 repository tests pass in CI |
| CRF-014 | Sydel Ugwu, Hamza Bashar | Logic Layer list behaviour has no automated test | Covered manually by FT-002 steps 1, 4, 10, 12 | — | PR #95 merged; `Cycle1AcceptanceTest` passes in CI |
| CRF-025 | Sydel Ugwu | Acceptance test skips the HTTP layer | HTTP behaviour is tested separately (13 HTTP tests) | — | An acceptance test over HTTP (future work) |
| CRF-002, CRF-004, CRF-005 | Sydel Ugwu | ADR-0003 (transport and simulated role) is not on `main`, so the release has no decision record for these choices | The code behaves as the reviewed ADR says (RF-06, CRF-023 tests) | — | PR #56 merged |
| CRF-008 | Sydel Ugwu | Code and API-001 disagree on which layer assigns IDs | Behaviour is correct either way | — | Move ID generation, or update API-001 |

The reproductions of CRF-006 and CRF-007 were run by Claude on a local build of the `main` source with a short Java program, while drafting this file. They show the defects are real on `main`, not that they can be reached through the released HTTP API.

## Observations (Not Counted)

| ID | Observation | Disposition |
|---|---|---|
| FT-OBS-01 | Error responses on the status route include an empty `"missingFields":[]` | Accepted; cosmetic |
| FT-OBS-02 | The list uses `id`, `summary`, `status`; submit and status responses use `requestId`, `description`, `requestStatus` | Accepted; a client must handle both. Future work |

## Defect Distribution

| Category | Defect IDs | Count | Observation |
|---|---|---:|---|
| Presentation Layer | RF-01..RF-07, CRF-023, CRF-024 | 9 | All in `CampusConnectApp.java`; RF-01, RF-03..RF-05 from hand-written JSON |
| Data Layer | CRF-006, CRF-007, CRF-008 | 3 | Both High defects; all three wait on Data Layer work |
| Interface contract / ADR | CRF-001..CRF-005 | 5 | Code is fixed; the ADR is not on `main` |
| Test gaps | CRF-009, CRF-010, CRF-014, CRF-025 | 4 | Edge cases came after success paths |
| Document accuracy | CRF-011..CRF-013, CRF-015..CRF-022, CRF-026..CRF-031 | 17 | Largest group; mostly documents going out of date after another PR merged |

## Trend

| Gate | New Defects | Highest Severity | Kind |
|---|---:|---|---|
| A4 | 29 (RF-01..RF-06, CRF-001..CRF-023) | High (4) | Build, behaviour, contract and test gaps |
| A5 | 5 (CRF-024..CRF-028) | Low | Small contract and test-scope points; three document-currency findings |
| A6 | 4 (RF-07, CRF-029..CRF-031) | Low | One misleading message; three document-currency findings |

No High defect has been found since 2026-10-29. Since A5, almost every new finding is about documents going out of date when another pull request merges, not about the code. Three of the four A6 findings are of this kind.

## Recurring Patterns

| Pattern | Evidence | Significance |
|---|---|---|
| Fixes approved but not merged | 9 deferred defects wait on #95 and #56; unchanged since A5 | The largest single quality gap in the final release, and the third A5 condition not yet met |
| Documents restate the status of other PRs | CRF-026..CRF-031 | Every merge makes several documents stale; reviews keep catching it |
| Hand-written JSON | RF-01, RF-03..RF-05 | Fixed and tested, but the design choice remains (R-022) |

## Improvement Actions

Actions from the A5 review (QA-) and the postmortem (PM-), with their status at this review.

| Action | Improvement | Owner | Status |
|---|---|---|---|
| QA-001 / PM-03 | Merge PR #95 and PR #56, or record them as deferred | Sydel Ugwu | Not done; recorded as deferred above with acceptance criteria |
| QA-002 / PM-02 | Branch protection: approval, passing CI, dismiss stale approvals | Joanelis Rivera Matos | Not done (MT-04) |
| QA-003 / PM-07 | JSON library, or one tested parsing helper | Sydel Ugwu | Deferred (future work) |
| QA-004 | Run TC-011 | Khaja Shabbir Ahmed | Done (RUN-010, PR #100) |
| QA-005 / PM-05 | Status claims name a commit or PR | All owners | In practice; CRF-026..CRF-031 show reviews enforcing it |
| QA-006 | Decide CRF-008 and CRF-024 | Sydel Ugwu, Khaja Shabbir Ahmed | Done: CRF-008 deferred; CRF-024 accepted (agreed in #132 review) |
| QA-007 | Fix the RF-07 message to name the invalid value | Unassigned | Future work |

## Review Conclusion

**Final state:** of 38 defects, 22 are fixed on `main` with test or inspection proof, 3 were removed from scope, 3 are accepted, 9 are deferred with owners and acceptance criteria, and 1 document finding is open. No Critical defect was found in the course. The two High defects that remain (CRF-006, CRF-007) are real on `main`, but the released code cannot reach them, and the fix is written, reviewed and approved in PR #95.

**Release judgment:** acceptable for the documented scope, a local demonstration with synthetic data, provided the release notes state that CRF-006 and CRF-007 are deferred. Merging PR #95 before the tag would close 4 deferred defects, including both Highs, at low cost (MT-03, estimated 0.5–2 hours). If it merges, this file must be updated and the tests re-run on the final commit (#111).

**Main lesson:** the code stopped producing serious defects after A4. What did not improve was finishing: an approved fix from A5 is still not merged at the end of A6.

AI assistance in preparing this file is recorded in `docs/ai/ai-use-log.md`.

## Change History

| Date | Change |
|---|---|
| 2026-11-10 | A5 defect review (#85) |
| 2026-12-02 | A6 final defect review (#113): final dispositions, regression proof, deferred-defect criteria, RF-07, CRF-026..CRF-031 |
| 2026-12-02 | #132 review: CRF-030/031 Fixed (#126); CRF-009 Accepted; CRF-024 acceptance agreed; trend split A5 = 5, A6 = 4; basis `7ddbe55` |