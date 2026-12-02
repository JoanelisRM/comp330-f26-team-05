# Postmortem: Cycle 1 Release Baseline and Review Control Gaps

**Incident ID:** None. This is a review of the Cycle 1 release (A4–A5), not of a single runtime incident; no incident was recorded in `incident-response-notes.md`. Tracking issue: #109
**Date:** 2026-10-29 to 2026-11-10 (A4 construction to A5 release)
**Postmortem Date:** 2026-12-01
**Status:** Final
**Owners:** Hamza Bashar (Quality & Review Lead, author) · Khaja Shabbir Ahmed (backup / reviewer)

This record is blameless. People are named only as owners of evidence or actions. Status is as of `main` at `187f385`.

## Executive Summary

Cycle 1 shipped a working local slice: students submit support requests, staff list them and move them Open → In Progress → Resolved, with role checks and an audit log. On the released code, 36 automated tests and a 12-step end-to-end run over HTTP passed, and no defect was found by a user.

What went wrong was the **control of the release**, not the code that shipped. Approved fixes were never merged, so 9 of the 10 open defects stayed open. The release tag pointed to a commit that was neither the tested code nor the final code. Changes were pushed after reviewers approved and merged without a second review. Most work arrived in the last hours before each gate.

The A5 instructor assessment gave 85/100 with a professional gate of **PROCEED WITH CONDITIONS**, and set three conditions: reconcile the code and release baselines, require renewed approval after a change, and resolve or explicitly defer pending fixes. The corrective actions below answer each of them and feed the Cycle 2 maturity targets.

## Impact

| Area | Impact |
|---|---|
| Users (demo) | **Not affected.** The demo path worked and no defect was found in use |
| Data integrity | Two High findings (CRF-006 silent overwrite, CRF-007 `clear()` on the interface) stayed on `main`. The released code cannot trigger them: it generates its own IDs and never calls `clear()`. The fix (PR #95) was not in the release |
| Security | No change. The simulated role (LIM-002) was a known, accepted limitation; the RF-06 fix (role in the URL) merged after the graded tag |
| Release baseline | Three commits for one release: graded tag `a5-cycle1-release` on `b3613ae` (31 tests, without the RF-06 fix); tested code `321aef6` (36 tests); second tag `a5-cycle1-release_` on `1bb17f4`. No record linked them |
| Review evidence | Changes after approval on #98, #101, #102 and #103; #99 merged with no review |
| Phase gate | A5: 85/100, PROCEED WITH CONDITIONS |

## Detection

| Problem | How It Was Detected | Should It Have Been Detected Sooner? |
|---|---|---|
| Approved fixes not merged | Defect review (#85), counting open findings against `main` | Yes. An approved PR still open after 24 hours should have been flagged |
| Tag on the wrong commit | Release workflow evidence (#89), comparing `git tag` with `git log`; Khaja's traceability update (#100) | Yes. `git ls-remote --tags origin` before submitting would have shown it |
| Changes after approval | Reviewer comment on #101; release workflow evidence (#89) | Yes. The PR timeline shows commits after the last approval |
| Unreviewed merge #99 | Pull request list (no review decision) | Yes, at merge time |
| Late work | Merge times in `git log` | Yes. No mid-cycle check existed |

All of these were found by the team's own evidence work, not by a user or by the instructor. But they were found after the tag, too late to fix the graded release.

## Timeline

Times are CST.

| Time | Event / Observation | Action / Decision |
|---|---|---|
| 2026-10-15 | Architecture review: 3 findings accepted; PR #21 merged before the fixes were applied | Actions ARA-001..003 left open |
| 2026-10-29 | Stacked PR #61 merges #57 and #58 before their reviews finish (R-020) | Review continues on merged code |
| 2026-10-29 | #61 does not compile: 74 errors (RF-01), found by a local run | Fixed in #67 |
| 2026-10-29 | Review of #58 raises CRF-006..CRF-010 on code already on `main` | Fixes requested in a new PR; no owner or date set |
| 2026-10-29 23:52 | CI runs on `main` for the first time (PR #72), the night of the A4 tag | CI used from then on |
| 2026-11-09 19:53 | Fix PR #95 opened, about five hours before the A5 deadline | Reviewed and approved |
| 2026-11-09 23:26 | #99 merged by its author with no review; `a5-cycle1-release` created on `b3613ae` | Tag not checked against open PRs |
| 2026-11-10 00:28 | #97 (RF-06 code fix) merges, after the tag | Tested later on `321aef6` |
| 2026-11-10 00:45–00:48 | FT-001 (36/36) and FT-002 (12/12) on `321aef6` | Recorded in `final-test-evidence.md` |
| 2026-11-10 01:07–02:41 | #102, #101, #103, #104 merge; fixes on #101, #102, #103 pushed after approval | Merged without re-review |
| 2026-11-10 20:06 | #92 merges; second tag `a5-cycle1-release_` on `1bb17f4` | First tag left in place |
| After A5 | #95 still open: approved, conflict in `ai-use-log.md` | Carried into Cycle 2 as MT-03 |

## Technical Cause

| Problem | Observed Symptom | Direct Cause |
|---|---|---|
| P1 Approved fixes not merged | 9 of 10 open defects wait on #95 and #56 | #95 opened five hours before the deadline, then blocked by a conflict in `ai-use-log.md`, which every PR edits at the same line |
| P2 Tag on the wrong commit | Graded tag missing the RF-06 fix and five PRs | Tag created when the last known PR merged, with other PRs still open; no freeze and no check of the tag commit |
| P3 Merged after approval without re-review | Merged code differs from the approved code | GitHub keeps an old approval after new commits, and approval is not required, because `main` has no branch protection |
| P4 Late work | Most merges in the last hours | No internal deadline before the gate and no mid-cycle check |
| P5 Runtime defects RF-01, RF-03..RF-05 | Compile errors, cut-off values, invalid JSON | JSON built and parsed by hand in `CampusConnectApp` (ADR-0003 chose no JSON library) |
| P6 Documents claimed unmerged fixes | Release README and handoff described #95 as shipped (R-023); #99 replaced reviewed CI evidence with unsupported claims | Documents written from the plan, not checked against `main`; #99 had no reviewer to catch it |

The root cause of each was confirmed by asking "why" until the answer was something the team controls:

| Problem | Root Cause |
|---|---|
| P1 | No owner and date for merging review fixes, and a shared file that makes every waiting PR conflict |
| P2 | No code freeze and no release manifest linking the tag, the tested commit and later changes |
| P3 | Review was a habit, not a control: nothing tied an approval to the exact code being merged |
| P4 | No internal deadline ahead of the gate |
| P5 | Parsing was not treated as a risk to test first |
| P6 | Claims were not checked against `main` in review; one PR had no review |

## Contributing Factors

- **No branch protection on `main`.** Merging without approval, or after changes, was always possible (P3, P6).
- **One shared `ai-use-log.md` table.** Every PR adds a row at the same place, so any PR that waits will conflict (P1).
- **Stacked pull requests in A4 (R-020).** Code reached `main` before review, so fixes needed second PRs (P1).
- **CI arrived late.** Before 2026-10-29, build failures were only found by hand (RF-01).
- **Many small PRs on the last night.** Reviewers had little time, and re-review felt like a formality (P3, P4).

### Presentation Feedback

Questions from the A5 presentation that pointed to weaknesses:

| Question | What It Showed |
|---|---|
| "You're doing authorization, not authentication. Did you think about both?" | The system checks what a role may do, but nothing proves who the user is (LIM-002) |
| "How hard is SQL to work with?" | Data loss on restart (LIM-001) is the most visible gap |

Both were already known limitations. The feedback confirmed they are the right first targets for future work (MT-07, MT-08), and that the release must describe itself as "simulated role, synthetic data, localhost only".

## What Went Well

- **Every defect was found by the team before release.** All 31 findings came from review, local runs or tests (`defect-review.md`).
- **Testing covered failure paths, not only success.** FT-002 steps 3, 5, 6, 9, 10 and 11 test rejection, denial, invalid transitions and unknown IDs; the instructor named this as a strength.
- **Reviewers ran the code.** Local `mvn test` on #62 and #95; RUN-001..RUN-010.
- **Fixes came with tests.** #67 (8 tests), #97 (5 tests), #95 (5 tests).
- **The team recorded its own process failures.** `release-workflow-evidence.md` lists #99 and the changes after approval; the instructor named this as a strength.

## What Did Not Go Well

- Approved fixes (#95, #56) were not merged, so the release carried 9 avoidable open defects (P1).
- The release tag did not match the tested or final code, and no manifest explained the difference (P2).
- Changes after approval were merged without a second review, on four PRs (P3).
- Work arrived in the last hours of each gate, and the same pattern started again in A6 (R-024) (P4).
- Hand-written JSON caused four runtime defects (P5).
- Release documents described fixes that were not on `main` (P6).

## Where We Got Lucky

- CRF-006 and CRF-007 are High, but the released code path could not trigger either one.
- RF-01 (74 compile errors) was caught by a reviewer's local run before CI existed.
- The demo did not need the RF-06 fix, which was missing from the graded tag.

## Corrective Actions

Linked to the Cycle 2 maturity targets in `cycle2-maturity-summary.md`. Status must be updated before the `a6-final-release` tag.

| Action ID | Corrective Action | Owner | Priority | Status | Related Evidence |
|---|---|---|---|---|---|
| PM-01 | Freeze the final code at one commit; run the full suite and end-to-end negative tests on it; publish a release manifest linking the tag commit, the tested commit and every later change | Hamza Bashar (#111), Joanelis Rivera Matos (#107) | High | Open | P2; MT-05; instructor condition 1 |
| PM-02 | Re-request review after any push to an approved PR; turn on branch protection requiring an approval and a passing check, and dismissing stale approvals | Joanelis Rivera Matos | High | Open | P3; MT-04; instructor condition 2 |
| PM-03 | Merge PR #95, or record it as deferred with owner, impact and acceptance criterion | Sydel Ugwu | High | Open | P1; MT-03; instructor condition 3 |
| PM-04 | Create the final tag once, after the last merge, and check it with `git ls-remote --tags origin` | Joanelis Rivera Matos | High | Open | P2; MT-05; R-006 |
| PM-05 | Every "fixed" or "Done" in a release document names the PR and test on `main` | All document owners, checked in review | Medium | In use in A6 (#125, #126) | P6; R-023 |
| PM-06 | Internal deadline two days before the gate, with a mid-cycle check of planned against merged work | Khaja Shabbir Ahmed | Medium | Accepted by owner (#127 review); not yet in place | P4; R-021; R-024 |
| PM-07 | Use a JSON library, or keep parsing in one tested helper | Sydel Ugwu | Low | Deferred (future work) | P5; R-022 |

## Engineering Evidence to Update

| Artifact / Evidence | Required Change | Owner | Status |
|---|---|---|---|
| `docs/testing/final-test-evidence.md` | Final run on the frozen commit, with the release manifest | Hamza Bashar (#111) | Open |
| `docs/quality/defect-review.md` | Final disposition of CRF-006/007/010 depending on PR #95 | Hamza Bashar (#113) | Open |
| `docs/planning/risk-register.md` | R-006, R-021 and R-024 outcomes at the final tag | Khaja Shabbir Ahmed (#114) | Merged (#125, `187f385`) |
| `docs/release/cycle2-maturity-summary.md` | Final status of MT-03, MT-04, MT-05 | Khaja Shabbir Ahmed (#123) | Merged (#125, `187f385`) |
| `docs/team/working-agreements.md` | Add the re-review rule (PM-02) to the Definition of Done | Joanelis Rivera Matos | Open |

## Recurrence Prevention / Detection

| Problem | Prevention | Detection |
|---|---|---|
| P1 | Owner and date for every review fix | An approved PR still open after 24 hours |
| P2 | Code freeze and release manifest (PM-01); tag once (PM-04) | `git ls-remote --tags origin` shows a commit older than the last merge |
| P3 | Branch protection with stale-approval dismissal (PM-02) | A PR timeline shows commits after the last approval |
| P4 | Internal deadline (PM-06) | A target with no PR a week before the gate (R-024) |
| P6 | Claims checked against `main` in review (PM-05) | A release document says "fixed" without a PR number |

These reduce the chance of recurrence; they do not rule it out. Without branch protection, P3 depends on each person following the rule.

## Lessons Learned

1. **Approved is not done.** A fix counts only when it is merged and tested on `main`.
2. **A release is a commit, not a moment.** Freeze it, test it, tag it, and record anything that changes after.
3. **An approval applies to the code the reviewer saw.** Any later push needs a new review, however small.
4. **CI and review check different things.** CI shows the code builds and passes tests; review shows it is the right change.
5. **Honest records protect the team.** Recording our own process failures was named as a strength.

## Evidence References

- Defects: [`defect-review.md`](../quality/defect-review.md) (RF-01..RF-06, CRF-001..CRF-025); [`code-review-a4.md`](../reviews/code-review-a4.md)
- Tests: [`final-test-evidence.md`](../testing/final-test-evidence.md) (FT-001, FT-002); `test-evidence/2026-10-29-local-test-runs.md` (RUN-001..RUN-010)
- Workflow: [`release-workflow-evidence.md`](../release/release-workflow-evidence.md); PRs #21, #56, #58, #61, #67, #72, #92, #95, #97–#104
- Risks and limits: [`risk-register.md`](../planning/risk-register.md) (R-006, R-020..R-024); [`known-limitations.md`](../release/known-limitations.md) (LIM-001, LIM-002)
- Decisions: ADR-0003 (PR #56, not merged)
- Tags: `a5-cycle1-release` → `b3613ae`; `a5-cycle1-release_` → `1bb17f4`
- A5 instructor assessment (team sections only)
- Failure modes: [`failure-recovery-notes.md`](failure-recovery-notes.md) (#117)