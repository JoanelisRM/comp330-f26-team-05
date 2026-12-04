# Cycle 2 Maturity Target Disposition

**Owner:** Khaja Shabbir Ahmed (Planning & Process Lead) · **Backup / Reviewer:** Hamza Bashar
**Gate:** A6 — Final Cycle 2 Release · **Last updated:** 2026-12-04 · **Tracking issue:** #123
**Status as of:** the release tag `a6-final-release` → `b706888` (CI run #70 passed; the application code is unchanged since A5).

**Final status, recorded after the tag.** The version of this file in the tag shows the interim status of 2026-12-02. The final dispositions below were added on 2026-12-04, after the tag, and describe the release as tagged.

This file answers one question for each Cycle 2 target: **why was it chosen, what proof was expected, and what actually happened?** A target counts as **Done** only when its proof is on `main`. Work in an open pull request is **In review**, and work that was not started is **Not done**.

## How the Targets Were Chosen

Every target comes from Cycle 1 evidence, not from a feature wish list:

| Source | What it showed |
|---|---|
| [`known-limitations.md`](known-limitations.md) | LIM-001 (data lost on restart), LIM-002 (simulated role), LIM-004 (no web page), LIM-010 (no reopening) |
| [`defect-review.md`](../quality/defect-review.md) | 9 open findings waiting on unmerged PRs; improvement actions QA-001..QA-006 |
| [`risk-register.md`](../planning/risk-register.md) | R-006 (tags on the wrong commit), R-021 (merges before approval), R-022 (hand-written JSON) |
| A4 instructor assessment | Conditions: review and CI before merge; end-to-end acceptance test; reconcile ADRs and code |
| A5 presentation (slide 6) and [`cycle2-handoff.md`](cycle2-handoff.md) | Cycle 2 priorities: durable storage, real authentication, controlled reopening, logging/health |

## Target Disposition

| ID | Target | Cycle 1 Evidence | Expected Proof | Owner | Disposition | Risk Reduced? |
|---|---|---|---|---|---|---|
| MT-01 | Document what the running system logs and how failures are seen | TASK-108; LIM-001; rubric (observability) | `docs/observability/observability-plan.md` | Nova Kurul | **Done** (PR #124, merged 2026-11-24 with a Comment review, not an approval). Documents the existing `AuditLogger` events and CI signals. No `/health` endpoint or log file was built | Partly: what can be observed is now written down; nothing new can be observed |
| MT-02 | Security and governance review of the final release | LIM-002; REQ-004; R-016; rubric (governance) | `docs/security/security-governance-checklist.md` with risk owners | Nova Kurul | **Done** (PR #124, merged 2026-11-24 with a Comment review, not an approval) | Partly: risks and owners are recorded; no control was changed |
| MT-03 | Merge the Data Layer fixes and the end-to-end acceptance test | CRF-006, CRF-007, CRF-010; QA-001; A4 condition 2 | PR #95 merged; 41 tests passing in CI on `main` | Sydel Ugwu / Hamza Bashar | **Not done; deferred.** PR #95 was approved in A5 but still had a merge conflict at the tag | No: CRF-006 and CRF-007 are deferred in the release (`defect-review.md`); three acceptance criteria are checked by hand only |
| MT-04 | Require an approval and a passing CI check before any merge to `main` | R-020, R-021; QA-002; A4 condition 4 | Branch protection rule on `main` | Joanelis Rivera Matos | **Not done; deferred.** `main` had no branch protection at the tag | No: three of the seven released A6 PRs merged without an approval of their final commit (`workflow-traceability.md`) |
| MT-05 | Release baseline on the correct commit | R-006 (A1, A2 and A5 tags) | `a6-final-release` on the final `main` commit, checked with `git ls-remote --tags origin` | Joanelis Rivera Matos (#107) | **Done.** One tag, `a6-final-release`, on `b706888`, the last merge before the tag; GitHub Release "Final Release"; CI run #70 passed; the code matches the tested commit `180a07a` | Yes: unlike A1, A2 and A5, the tag was created once, on the last merge. The release notes still write it as `A6-final-release` |
| MT-06 | Runbook: how to set up, run, diagnose and recover the system | Rubric (operational readiness); manual start (known limitations) | `docs/operations/runbook.md` | Sydel Ugwu (#116) | **Not in the release.** PR #128 was approved about 20 minutes before the tag but not merged; the file at the tag is the starter template | No, for the release. Failure and recovery steps are in `failure-recovery-notes.md` (#127) instead |
| MT-07 | Durable storage (SQLite) behind the Data Layer interface | LIM-001, R-013 | Restart test passes; LIM-001 resolved | Sydel Ugwu / Hamza Bashar | **Not started; deferred** (future work) | No: FT-103 confirms a restart loses all requests |
| MT-08 | Real authentication in place of the simulated role | LIM-002 | Login tests; `X-Simulated-Role` removed | Sydel Ugwu / Nova Kurul | **Not started; deferred** (future work) | No |
| MT-09 | Controlled reopening of resolved requests with an audit comment | LIM-010, Q-002 | Transition and audit tests | Hamza Bashar / Khaja Shabbir Ahmed | **Not started; deferred** (future work) | No |
| MT-10 | Browser page for students and staff | LIM-004 | Pages served by the existing server | No owner was assigned | **Not started; deferred** (future work) | No |

**Final summary (at the tag):** of 10 targets, **3 are done** (MT-01 and MT-02, both documentation; MT-05, the release tag), 1 was approved but missed the tag (MT-06), 2 were not done (MT-03, MT-04), and 4 were never started (MT-07..MT-10). All seven that are not done are deferred to future work and recorded in [`known-limitations.md`](known-limitations.md) and [`risk-register.md`](../planning/risk-register.md).

## Was the Intended Risk Reduction Achieved?

**For the code: no.** No Cycle 2 change reached the code. The release behaves exactly like the Cycle 1 release: data is lost on restart (LIM-001), the role is simulated (LIM-002), and the two High findings (CRF-006, CRF-007) are deferred.

**For the release process: partly.**
- **Release baseline (R-006): yes.** One tag on the last merge, with CI passing and the tested code matching the released code (release manifest in `final-test-evidence.md`).
- **Evidence and supportability: yes, as documents.** Observability plan and security checklist (#124), postmortem and failure/recovery notes (#127), final defect review (#132) and final test evidence with a restart check and release manifest (#133) are in the release. They describe how to observe, diagnose and recover the system; they do not change what it can do.
- **Review before merge (R-021): no.** Four of the seven released A6 PRs were approved on their final commit; three were not, and nothing enforced it (MT-04).

Cycle 2 improved how the release is **described and checked**, not how it **behaves**.

## Why the Code Targets Were Not Done

- **No issues for the code targets.** Storage, authentication, reopening and a web page were planned as Cycle 2 work, but no issue, owner or estimate was created for them; the A6 issues (#105–#123) covered evidence documents only (R-024).
- **Late start.** The first A6 pull request was opened on 2026-11-23, ten days after the A6 issues were created (2026-11-13); six of the seven released PRs merged in the last two days.
- **The same pattern as A4 and A5.** Work finished close to the gate left little time for review and merging (R-021); two approved PRs (#128, #130) missed the tag.

## Change History

| Date | Change |
|---|---|
| 2026-11-24 | First version for A6 (#123), as of `main` `1bb17f4` and open PR #124; interim status |
| 2026-12-02 | Review CRF-029: PR #124 merged, so MT-01 and MT-02 are Done; MT-06 in review (#128); basis moved to `981e2aa` |
| 2026-12-04 | Final status at the tag `a6-final-release` (`b706888`), recorded after the tag: MT-05 Done; MT-06 not in the release; MT-03, MT-04, MT-07..MT-10 deferred; risk reduction assessed (#120, #121) |
