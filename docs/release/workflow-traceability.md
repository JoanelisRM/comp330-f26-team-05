# Final Workflow Traceability (A6)

**Owner:** Khaja Shabbir Ahmed (Planning & Process Lead) · **Backup / Reviewer:** Hamza Bashar
**Gate:** A6 — Final Cycle 2 Release · **Tracking issue:** #121 · **Written:** 2026-12-04

**Post-release record.** This file was written **after** the `a6-final-release` tag and is **not part of the tagged release**. It describes the release as tagged: `a6-final-release` → `b706888`. Pull requests merged after the tag are listed separately (section 5) and are not counted as released. Times are Central (CST, UTC−6), from GitHub.

This file connects the A6 issues, branches, commits, pull requests, CI runs, review outcomes, release and operational evidence into one workflow history. The full A5 workflow history is in [`release-workflow-evidence.md`](release-workflow-evidence.md).

## 1. Release Baseline

| Item | Value | How It Was Checked |
|---|---|---|
| Tag | `a6-final-release` (lowercase), lightweight tag on `b706888` | `git ls-remote --tags origin` |
| Tagged commit | `b706888`, the merge of PR #131, 2026-12-03 23:53 | `git log --first-parent origin/main` |
| GitHub Release | "Final Release", published 2026-12-03 23:54 by Joanelis Rivera Matos, target `main`; no description | GitHub Releases page |
| CI on the tagged commit | `Java CI with Maven` run #70, push to `main`, Success | Actions tab |
| Application code at the tag | Same as `e9f93e6` (PR #97, A5) | `git diff e9f93e6 b706888 -- src pom.xml .github` is empty |
| Last tested commit | `180a07a` (FT-101 36/36, FT-102 17/17, FT-103, CI run #64) | [`final-test-evidence.md`](../testing/final-test-evidence.md) |
| Merges between the tested commit and the tag | #133 (`2099af3`), #131 (`b706888`), both documents only | `git diff 180a07a b706888 -- src pom.xml .github` is empty, the check given in the release manifest |
| Tags | One A6 tag, created once, after the last merge. Compare A5: two tags (`a5-cycle1-release` on `b3613ae`, `a5-cycle1-release_` on `1bb17f4`) | `git ls-remote --tags origin` |

## 2. A6 Issue → Branch → PR → Review → CI → Merge

All A6 issues were created on 2026-11-13. "Final approval" means an approval on the commit that was merged. Ten pull requests were opened for A6; the pull-request CI check passed on the final commit of every one of them.

| Issue(s) | Deliverable | Branch | PR (author) | Review Outcome | PR CI | Merged → Commit (`main` CI) |
|---|---|---|---|---|---|---|
| #112, #115, #118, #119 | CI/CD, observability, security/governance, AI-use log | `a6-nova-final-evidence` | #124 (Nova Kurul) | Comment by Joanelis on `86fadf7`; **no approval** | #44 pass | 2026-11-24 23:37 → `981e2aa` (#49 pass) |
| #114, #123 | Final risks; maturity target disposition | `a6/maturity-and-risks-114-123` | #125 (Khaja Shabbir Ahmed) | Approved by Hamza on `cd37c65`; **two later commits** (merge of `main`, review fixes `a42c05a`) merged without re-approval | #54 pass | 2026-12-02 02:58 → `187f385` (#56 pass) |
| #110 (part) | Task plan; Cycle 2 re-estimation | `a6/task-plan-reestimation` | #126 (Khaja Shabbir Ahmed) | Approved by Hamza on `0f9d4d8`; re-approved on the final commit `8c619d4` after fixes | #57 pass | 2026-12-02 19:33 → `7ddbe55` (#62 pass) |
| #109, #117 | Postmortem; failure and recovery notes | `docs/postmortem-failure-notes-109-117` | #127 (Hamza Bashar) | Approved by Khaja on `b48be73`; review fixes `aaad105` **merged without re-approval**; checked by Khaja after the merge (comment, 2026-12-02 19:36) | #59 pass | 2026-12-02 18:17 → `88df11e` (#60 pass) |
| #113 | Final defect review | `docs/final-defect-review-113` | #132 (Hamza Bashar) | Changes requested by Khaja on `cc03592`; approved on the final commit `7ae04e7` | #63 pass | 2026-12-03 07:54 → `180a07a` (#64 pass) |
| #111 | Final test evidence and release manifest | `docs/final-test-evidence-111` | #133 (Hamza Bashar) | Changes requested by Khaja on `2b338a7`; approved on the final commit `f5adce1` | #66 pass | 2026-12-03 08:15 → `2099af3` (#67 pass) |
| #106, #108, #122 | Final release notes; changed-file summary; presentation materials | `A6/Joanelis/ReleaseNotes-PresentationMaterials-ReleaseBaselineEvidence-ChangedFileSummary` | #131 (Joanelis Rivera Matos) | Approved by Sydel on the final commit `fab2fa1` | #58 pass | 2026-12-03 23:53 → `b706888` (#70 pass), **tagged** |
| #116 | Runbook (MT-06) | `sydel/issue-116-a6-runbook` | #128 (Sydel Ugwu) | Changes requested by Nova on `fe8a05a`; approved on `8ec0396` at 2026-12-03 23:33 | #68 pass | **Not merged at the tag** |
| #105 | A6 final evidence README | `sydel/issue-105-a6-final-readme` | #130 (Sydel Ugwu) | Changes requested by Nova on `4373dcb`; approved on `83c3d10` at 2026-12-03 23:34 | #69 pass | **Not merged at the tag** |
| #110 | Maturity backlog and task plan (second version) | `sydel/issue-110-a6-re-estimation` | #129 (Sydel Ugwu) | Changes requested by Nova; closed without merging on 2026-12-03 22:46, because #126 already covered #110 | #52 pass | Closed |
| #107 | Release baseline (tag and GitHub Release) | — | — | — | — | Tag and Release created (section 1); issue still open |
| #120, #121 | Traceability; workflow traceability | `a6/final-traceability-120-121` | This PR, after the tag | — | — | Post-release record |

### Review Outcomes

| Outcome | Pull Requests | Count |
|---|---|---:|
| Approved on the commit that was merged | #126, #131, #132, #133 | 4 |
| Approved, but later commits merged without re-approval | #125, #127 (#127 checked after the merge) | 2 |
| Merged with a comment, no approval | #124 | 1 |
| Approved but not merged before the tag | #128, #130 | 2 |
| Closed without merging | #129 | 1 |

Of the seven A6 pull requests in the release, four were merged on an approval of their final commit. Three were not: the same gap seen in A4 and A5 (R-021). Every merge had a passing CI check, but nothing enforced either rule, because `main` has no branch protection (MT-04 not done). Four PRs had changes requested, fixed and then approved on the new commit (#132, #133, #128, #130), which is the intended workflow.

### Issues at the Tag

| State | Issues |
|---|---|
| Closed by a merged PR (13) | #106, #108, #109, #111, #112, #113, #114, #115, #117, #118, #119, #122, #123 |
| Open (6) | #105 and #116 (PRs approved, not merged); #107 (tag and Release exist); #110 (#126 merged without "Closes #110"; #129 closed); #120 and #121 (this post-release PR) |

## 3. Commit History on `main` (A6)

First-parent history from the A5 release (`1bb17f4`) to the A6 tag. Every commit is a pull-request merge; no commit was pushed directly to `main`.

| Merge Commit | Date | PR | Changed |
|---|---|---|---|
| `981e2aa` | 2026-11-24 23:37 | #124 | Documents (observability, security, CI evidence, AI log) |
| `187f385` | 2026-12-02 02:58 | #125 | Documents (risks, limitations, maturity summary) |
| `88df11e` | 2026-12-02 18:17 | #127 | Documents (postmortem, failure notes) |
| `7ddbe55` | 2026-12-02 19:33 | #126 | Documents (task plan, re-estimation) |
| `180a07a` | 2026-12-03 07:54 | #132 | Documents (defect review, failure notes) — tested commit |
| `2099af3` | 2026-12-03 08:15 | #133 | Documents (final test evidence) |
| `b706888` | 2026-12-03 23:53 | #131 | Documents (README, release notes, presentation index, changed files) — **tagged** |

No A6 merge changed `src/`, `pom.xml` or `.github/`. The release is the A5 code with Cycle 2 documentation.

## 4. Operational and Release Evidence

| Evidence | File | PR | In the Release? |
|---|---|---|---|
| Observability plan (MT-01) | [`observability-plan.md`](../observability/observability-plan.md) | #124 | Yes |
| Security and governance checklist (MT-02) | [`security-governance-checklist.md`](../security/security-governance-checklist.md) | #124 | Yes |
| CI evidence | [`ci-evidence.md`](../testing/ci-evidence.md) | #124 | Yes |
| Postmortem | [`postmortem-cycle1.md`](../operations/postmortem-cycle1.md) | #127 | Yes |
| Failure modes and recovery | [`failure-recovery-notes.md`](../operations/failure-recovery-notes.md) | #127, #132 | Yes |
| Defect review | [`defect-review.md`](../quality/defect-review.md) | #132 | Yes |
| Final tests, restart check, release manifest | [`final-test-evidence.md`](../testing/final-test-evidence.md) | #133 | Yes |
| Final release notes | [`final-release-notes.md`](final-release-notes.md) | #131 | Yes |
| Presentation index; changed-file summary | [`final-presentation-index.md`](final-presentation-index.md); `changed-files since-a5.md` | #131 | Yes |
| Risks, limitations, maturity disposition | [`risk-register.md`](../planning/risk-register.md), [`known-limitations.md`](known-limitations.md), [`cycle2-maturity-summary.md`](cycle2-maturity-summary.md) | #125 | Yes (status as of 2026-12-02; final status added after the tag in this PR) |
| Runbook (MT-06) | `docs/operations/runbook.md` | #128 | **No**: the file at the tag is the starter-kit template |
| A6 evidence README | `docs/release/assignment6-final-release-package.md` | #130 | **No** |
| Traceability; workflow traceability | [`traceability.md`](../planning/traceability.md), [`traceability-summary.md`](traceability-summary.md), this file | This PR | **No**: written after the tag |

## 5. Merges After `180a07a` (Release Manifest Follow-Up)

The release manifest in `final-test-evidence.md` points here for every merge after the tested commit `180a07a`.

| Merge | PR | Before or After the Tag | Changes Code? |
|---|---|---|---|
| `2099af3` | #133 | Before | No |
| `b706888` | #131 | Before (tagged) | No |

Anything merged after `b706888` (for example #128, #130 or this PR) is **not** in the tagged release. If such a merge is listed here later, it must be marked "after the tag".

## 6. Workflow Gaps

| Gap | Evidence | Related |
|---|---|---|
| Three of the seven released A6 PRs were merged without an approval of their final commit | #124, #125, #127 (section 2) | R-021, PM-02 |
| No branch protection on `main` | GitHub branch settings (`protected: false`) | MT-04, R-020 |
| Two approved PRs missed the tag, so the runbook (MT-06) and the A6 README are not in the release | #128, #130 approved 20 minutes before the tag | MT-06, R-021 |
| Issues not closed although their work is merged or done | #107, #110 | R-023 |
| Release notes write the tag as `A6-final-release` and give no commit; the GitHub Release has no description | `final-release-notes.md`; Releases page | R-006 |
| Late start: the first A6 PR was opened on 2026-11-23, ten days after the issues; six of the seven released PRs merged in the last two days | Section 2 | R-021, R-024, PM-06 |
| Older PRs from A3–A5 still open at the tag | #22, #56, #60, #62, #63, #65, #95 | R-014 |

## Change History

| Date | Change |
|---|---|
| 2026-12-04 | First version (#121), written after the `a6-final-release` tag on `b706888` |
