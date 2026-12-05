# Risk Register

**Owner:** Khaja Shabbir Ahmed (Planning & Process Lead) · **Backup:** Nova Kurul
**Gate:** A6 — Final Cycle 2 Release · **Last updated:** 2026-12-04 · **Tracking issues:** #17 (A3), #54 (A4), #86 (A5), #114 (A6), #120 (A6)

**Final outcomes at the release tag.** R-006, R-021 and R-024 outcomes at `a6-final-release` (`b706888`) were added on 2026-12-04, after the tag; the version in the tag shows the status of 2026-11-24 / 2026-12-02.

## Risk Register

| ID | Risk | Likelihood | Impact | Mitigation | Contingency / Response | Owner | Status | Related Evidence |
|---|---|---|---|---|---|---|---|---|
| R-001 | If Microsoft Teams stays unreliable for some members, then messages and decisions will be missed and deadlines will slip. | Medium | Medium | Backup urgent channel; task decisions recorded in GitHub Issues/PRs, not only chat | Escalate through the backup channel; follow the 72-hour unresponsiveness rule in the charter | Khaja Shabbir Ahmed | Open | `docs/team/team-charter.md`, `docs/team/working-agreements.md` |
| R-002 | If members new to team Git workflow push directly to `main` or keep long-lived branches, then work will be lost or conflict. | Medium | Medium | Branch + PR rules and required review in working agreements | Revert the breaking change; pair with the member on the next PR | Hamza Bashar | Open | `docs/team/working-agreements.md` |
| R-003 | If new features are added to Cycle 1 without re-estimating, then the vertical slice will not be finished and tested on time. | Medium | High | Deferred-scope list; any scope change needs a PR to `scope.md` and a re-estimate | Cut or defer the newest item first | Khaja Shabbir Ahmed | Materialized | `scope.md`; Q-006 answer (PR #28) adds student edit/cancel with no requirement or estimate; not in the Cycle 1 release (LIM-007, deferred to Cycle 2) |
| R-004 | If AI-generated content is committed without review, then the team will submit work it cannot explain or defend. | Medium | High | AI policy, AI-use log, required PR review | Remove or rewrite the content; record the finding in AI verification notes | Nova Kurul | Materialized | `docs/ai/ai-policy.md`, `docs/ai/ai-use-log.md`; PRs #60–#62: AI-assisted code logged as verified, but the branch did not compile (RF-01; fixed in PR #67, now on `main`) |
| R-005 | If the requirements baseline stays unwritten, then scope, tasks, estimates and traceability cannot be confirmed. | High | High | Treat requirements as the first A1/A2 dependency; Planning Lead backs up the requirements owner | Planning Lead and requirements owner pair to draft REQ-001..003 | Hamza Bashar | Mitigated | REQ-001..006 and acceptance criteria written (commit ffe1842); remaining open questions tracked as R-017 |
| R-006 | If a phase-gate tag points to the wrong commit, then the graded version will not match the team's final work. | Medium | High | Tag only after every gate PR is merged; Team Lead runs `git ls-remote --tags origin` and confirms the tag equals `main` before submitting; for A4 and A5, tag first and then push, using lowercase `a4-construction-integration` / `a5-cycle1-release` (both packages list the commands in the wrong order and mix upper and lower case) | Before the deadline: delete the wrong tag and recreate it on the correct commit. After a submission: preserve the tag and tell the instructor | Joanelis Rivera Matos | Materialized (A1, A2, A3, A5); mitigated in A6 | Tag `a1-project-launch`; A5 release notes and demo script (PR #92) write the tag as `A5-cycle1-release`. A6: one tag, `a6-final-release`, created once on the last merge `b706888`, CI run #70 passed; the A6 release notes still write it as `A6-final-release` |
| R-007 | If members are not yet productive in Java/Maven, then implementation (A4) will take much longer than estimated. | Medium | High | Early setup task; share a working build on every machine before A4 | Simplify the slice or pair experienced with less-experienced members | Sydel Ugwu | Open | `README.md` (Prerequisites); ADR-001 confirms Java/Maven; `pom.xml` (PR #57) builds with JDK 17 + Maven 3.10 on Khaja's machine (2026-10-29); Maven did not run on Joanelis's machine for #76, so the reviewer ran it; CI now runs the tests for every PR |
| R-008 | If weekly availability is lower than planned (other courses, jobs), then milestones will slip. | High | Medium | Plan from stated capacity; internal targets 2–3 days before Sakai deadlines | Use backup owners; defer scope rather than skip review/testing | Khaja Shabbir Ahmed | Open | `schedule.md`, `estimates.md` |
| R-009 | If 14 A2 deliverables across five people depend on requirements that are not yet written, then several deliverables will be rushed or inconsistent by the Tuesday deadline. | High | High | Internal deadline 11 PM Tuesday; requirements and slice confirmed first; planning files build on the A1 baseline | Submit with gaps clearly marked as open rather than invented; re-estimate in A3 | Khaja Shabbir Ahmed | Closed | `task-plan.md` (TASK-014..028); A2 is past |
| R-010 | If several members edit the same planning files at the same time, then PRs will conflict and changes may be lost. | High | Medium | One owner per file; small PRs merged quickly; pull `main` before starting | Resolve conflicts keeping both sides; owner checks the merged file | Hamza Bashar | Materialized | PR #2 conflict in `ai-use-log.md`; all 11 PRs opened on 2026-10-29 add rows to `ai-use-log.md` |
| R-011 | If the Team Lead is unavailable after the A2 deadline (surgery the following Wednesday), then early A3 coordination and any post-deadline fixes will slow down. | Medium | Medium | Backup Team Lead (Sydel) covers coordination that week; A2 tag and submission finished before Wednesday | Backup owners act for their artifacts; defer non-urgent decisions to the weekend | Sydel Ugwu | Closed | `docs/team/roles.md`; the A2/A3 period is past |
| R-012 | If the Cycle 1 build tasks (TASK-101..109) are estimated before the architecture decision, then A4 estimates will be unreliable. | Medium | Medium | Mark build estimates as low confidence; revisit after ADR-001 and A3 | Record changes in `re-estimation.md` | Hamza Bashar | Closed | `task-plan.md` Part 2, `estimates.md`; build estimates revisited after ADR-001 in A3 (`re-estimation.md`) |
| R-013 | Because requests are kept in memory only (Q-003), every submitted request is lost when the application stops or restarts; a restart during a demo or test run would look like data loss. | High | Medium | Accepted Cycle 1 tradeoff; storage stays behind the internal Data Layer interface (API-004) so persistence can be added later; demo and test scripts must not restart mid-run | If persistence becomes required, add a file or embedded store behind API-004 and re-estimate | Sydel Ugwu | Accepted | Q-003, API-004, REQ-005, ADR-001 |
| R-014 | If the web framework, localhost transport and role-passing mechanism are not decided early in A4, then no build task can start and build estimates stay unreliable. | High | High | Make the decision ADR (TASK-111) the first A4 task; time-box it | Fall back to the simplest option the whole team can run, and record it | Sydel Ugwu | Materialized | ADR-001 open items, API-001..003 "(proposed)"; ADR-0003 (PR #56) still unmerged on 2026-11-09, although the A5 release README cites it; the code has matched it since PR #97 (merged 2026-11-10) |
| R-015 | If component names stay different across `architecture.md` (template names: Web Client, Application Service, Identity Provider) and ADR-001 / API contracts (Presentation / Logic / Data Layer), then code and reviews will put responsibilities in the wrong place. | High | Medium | Complete ARA-003; use one set of names in architecture, component map, contracts, diagram and tests | Reviewer blocks PRs that introduce a third naming scheme | Joanelis Rivera Matos | Mitigated | ARF-003 / ARA-003 in `architecture-review.md`; PR #28 (merged 2026-10-29) aligned `architecture.md` with `component-responsibilities.md` |
| R-016 | If role checks get spread across the Presentation and Data layers, then simulated roles will be hard to replace with real login later (REQ-006). | Medium | High | Single role check in the Logic Layer (API-005, TASK-110); code review checks for role logic outside it | Refactor role checks into API-005 before A5 | Hamza Bashar | Mitigated | REQ-006, API-005, ADR-001; on `main`, role decisions are only in `RoleCheckService`, called only from `SupportRequestService` (TC-010 review; `RoleCheckServiceTest`, PR #71) |
| R-017 | If open requirement questions (Q-002 reopening, Q-004 duplicates, Q-005 student status view, Q-006 edit/cancel, Q-007 who changed status) are answered during implementation, then contracts, tests and estimates will need rework. | Medium | Medium | Answer Q-002 and Q-007 before TASK-105 starts; defer the rest explicitly | Record the decision and run re-estimation | Hamza Bashar | Materialized | `assumptions-open-questions.md`, API-003; Q-002 and Q-006 resolved (PR #28); Q-007 was open while status-change code reached `main` (PR #61); answered in PR #70 (merged 2026-10-29) |
| R-018 | If ADR-001 and ADR-002 remain "Proposed", then there is no accepted architecture baseline to build against, and later changes cannot be traced to a decision. | Medium | Medium | Team records acceptance (date and reviewers) on both ADRs before construction starts | Treat the A3 tag as the provisional baseline and record differences | Sydel Ugwu | Materialized | ADR-001, ADR-002 status lines (both still "Proposed" on 2026-11-09); flagged in the A4 instructor assessment |
| R-019 | If there is no working CI workflow, then broken or untested code can be merged, and A4 cannot show CI results on a pull request. | High | High | Replace the starter `ci.yml` with a workflow that runs `mvn -B test` on every pull request and on pushes to `main` (#47); merge only when the check passes | Until CI works, the reviewer runs `mvn test` locally and pastes the result into the PR | Nova Kurul | Mitigated | CI added in PR #72 (2026-10-29); runs on every PR and push to `main`, all passing (run #18 on `706f9bf`: 31/31); merges are still not blocked by it (R-021) |
| R-020 | If one PR also contains another PR's commits, then merging it merges code that was never reviewed on its own, and reviewers cannot tell what each PR changed. | High | Medium | One task per PR, branched from `main`; merge stacked PRs in chain order (#57 → #58 → #61 → #62 → #60) and re-check each diff after the previous merge | If merged out of order, re-review the combined diff before tagging | Sydel Ugwu | Materialized | PRs #58, #61, #62 and #60 each contain all commits of the PR before them in the chain; #61 merged on 2026-10-29 before #57 and #58 were approved; #58 findings CRF-006, CRF-007 and CRF-010 fixed in PR #95 (open) |
| R-021 | If many PRs must be reviewed, fixed and merged just before a gate, then reviews will be rushed and PRs will merge before an approval and a passing check. | High | High | Agree a merge order; each assigned reviewer reviews within 24 hours; merge only after an approval and a passing CI check; tag only after the last merge (R-006 check) | List anything not merged in `known-limitations.md` rather than merge it unreviewed | Joanelis Rivera Matos | Materialized | A4: #57 and #67 merged without review, #75 merged with changes requested; A5: #99 merged without a review (2026-11-10); A6: #124 merged with a Comment review, not an approval (2026-11-24); #125 and #127 merged with later commits not re-approved; #128 and #130 approved about 20 minutes before the tag and not merged; four of seven released A6 PRs approved on their final commit (`workflow-traceability.md`); first A6 PR opened 2026-11-23, ten days after the A6 issues were created; A4 instructor assessment condition 4; no branch protection |
| R-022 | If the HTTP layer keeps hand-written JSON parsing and output, then ordinary input (quotes, extra query parameters) will keep breaking requests and responses. | Medium | Medium | HTTP-level tests for each API-001..003 case; or adopt a JSON library after a dependency review (ADR) | Limit the demo to plain-text values and document it | Sydel Ugwu | Open | RF-02..RF-06 in `known-limitations.md`; 8 HTTP tests (`CampusConnectAppSubmitTest`) cover quotes, backslashes and malformed bodies; 5 more in PR #97 |
| R-023 | If release documents describe fixes that are not on `main`, then the release evidence cannot be trusted and the presented release will not match the tagged code. | Medium | High | Before the tag, check every "fixed" or "reconciled" claim in the release documents against `main` and its tests | Correct the claim, or finish the fix in a reviewed PR before the tag | Khaja Shabbir Ahmed | Materialized | A5 release README (PR #93) and `cycle2-handoff.md` said role transport and `PATCH`-only were reconciled while `main` still accepted `?role=` and `POST` (fixed in PR #97, merged 2026-11-10) |
| R-024 | If Cycle 2 maturity targets are not turned into issues with owners and started early, then the final release will describe risks instead of reducing them. | High | High | Create an issue, owner and estimate for each target at the start of Cycle 2; start with the smallest high-value targets | Record each target's outcome honestly in `cycle2-maturity-summary.md` | Khaja Shabbir Ahmed | Materialized | `cycle2-maturity-summary.md`: on 2026-11-24, 0 of 10 targets done on `main`; on 2026-12-02, 2 of 10; at the tag, 3 of 10 (MT-01, MT-02 documentation; MT-05 the tag), no code target done, and the code targets never had issues; A6 issues #105–#123 cover evidence documents only |

## Risk Evaluation

- **Likelihood:** Low = unlikely this cycle; Medium = could reasonably happen; High = already showing signs or very likely.
- **Impact:** Low = minor rework; Medium = delays one task or milestone; High = threatens a phase gate or release claim.
- Risks rated High on either scale are reviewed at every team meeting.

## Risk Triggers / Indicators

| Risk ID | Trigger / Indicator | Monitoring Evidence |
|---|---|---|
| R-001 | A message goes unanswered for more than 24 hours | Teams chat, issue comments |
| R-002 | A commit appears on `main` without a PR, or a branch is open more than a week | Commit history, PR list |
| R-003 | A new feature appears in an issue or PR that is not in `scope.md` | Issues, PRs, `scope.md` history |
| R-004 | A PR contains content the author cannot explain, or AI use is not logged | PR review comments, AI-use log |
| R-005 | `requirements.md` still contains starter-kit content near a gate deadline | `docs/requirements/` history |
| R-006 | `git ls-remote --tags` shows a gate tag not on the latest gate commit | GitHub tags page |
| R-007 | A member cannot build and run the project locally | Setup issue, team meeting notes |
| R-008 | Tasks pass their target date, or members report reduced availability | Task plan, Projects board |
| R-009 | Any A2 deliverable not started by Sunday 2026-09-27, or requirements still templates on Monday | Projects board, `docs/requirements/` history |
| R-010 | GitHub shows "This branch has conflicts" on a PR | PR page |
| R-011 | Team Lead messages go unanswered during recovery week | Teams chat |
| R-012 | Build estimates change by more than 50% after A3 | `re-estimation.md` |
| R-013 | Any test or demo plan that includes stopping the application mid-run | Test plan, demo script |
| R-014 | No framework ADR merged by the end of the first A4 week | `docs/decisions/` |
| R-015 | A PR uses a component name not in the agreed list | PR review comments |
| R-016 | Role logic found outside the Logic Layer in review | PR review comments |
| R-017 | TASK-105 starts while Q-002 or Q-007 is still Open | `assumptions-open-questions.md` |
| R-018 | An ADR still says "Proposed" at the start of A4 | ADR status lines |
| R-019 | A PR shows no status checks, or the CI run fails | PR checks tab, Actions tab |
| R-020 | A PR's commit list includes commits from another open PR | PR "Commits" tab |
| R-021 | A PR waits more than 24 hours for review, or PRs are still open two days before the target date | PR list |
| R-022 | A request containing quotes or extra query parameters gives a wrong value or invalid JSON | HTTP tests, PR review |
| R-023 | A release document says "fixed" or "reconciled" without naming the PR and test that prove it on `main` | Release package, release notes, handoff |
| R-024 | A week into the cycle, a target has no issue, owner or pull request | Issues list, `cycle2-maturity-summary.md` |

## Materialized Risks

| Risk ID | Date | What Occurred | Resulting Action / Issue | Impact |
|---|---|---|---|---|
| R-006 | 2026-09-24 | `a1-project-launch` tag found pointing at the Initial commit (808a359, 2026-09-08) instead of the final A1 work | Team Lead to move the tag after all A1 PRs merge (TASK-010) | Graded A1 version would miss all launch evidence if not fixed |
| R-006 | 2026-09-25 | Tag still points at 808a359 after the A1 window | Raised with the Team Lead; still open | Same as above; also needed as a lesson for the `a2-planning-estimate` tag |
| R-010 | 2026-09-25 | PR #2 conflicted with PR #1 in `ai-use-log.md` | Resolved by keeping both rows (commit c88d2e8) | Minor; about 10 minutes of rework |
| R-005 | 2026-09-24 | Requirements files are still starter-kit templates at the end of the A1 window | Requirements baseline tracked as TASK-005/TASK-006; planning uses proposed REQ IDs | Scope, estimates and traceability remain provisional |
| R-006 | 2026-09-29 | A GitHub Release created the `a2-planning-estimate` tag on the Initial commit (808a359) | Tag recreated on `ffe1842` (final A2 commit, committed 22:59) shortly before the 23:55 deadline | Without the fix, A2 would have been graded as the starter kit |
| R-009 | 2026-10-16 | `a3-architecture-review` created on 6c0c830 while issues #8, #11, #13, #16, #17, #19 were still open and PR #22 was unmerged | Deliverables completed afterwards are not part of the A3 submission; remaining work tracked in `task-plan.md` | Incomplete A3 package; individual evidence missing for owners of open issues |
| R-015 | 2026-10-16 | Tagged `architecture.md` still contains the starter-kit components table, including an external Identity Provider that contradicts ASM-001 / ADR-002 | ARA-003 open | Reviewers see two inconsistent component models |
| R-003 | 2026-10-29 | The Q-006 answer (PR #28) lets students edit and cancel requests; nothing in `scope.md`, the requirements, contracts or estimates covers it | Team to defer it to Cycle 2 in `scope.md`, or add a requirement and re-estimate | Answer and system disagree (LIM-007) |
| R-004 | 2026-10-29 | AI-assisted code in PRs #60–#62 is logged as verified against tests, but it does not compile (RF-01) | Fix before merge; AI-log entries to describe the verification actually done | No tests could have run on that code |
| R-014 | 2026-10-29 | ADR-0003 (transport and simulated role) is still an open PR while code PRs #60–#62 already implement it | Review and merge PR #56 before the code PRs | Decision and code may disagree |
| R-017 | 2026-10-29 | Q-007 (who changed status) is still Open while status-change code exists in PRs #60–#62 | Answer Q-007 or defer it explicitly (LIM-008); answered in PR #70 (merged 2026-10-29) | Possible rework of the status update and its tests |
| R-018 | 2026-10-29 | ADR-001 and ADR-002 still say "Proposed" during A4 construction | Team to record acceptance on both ADRs | Code is being built against an unaccepted baseline |
| R-019 | 2026-10-29 | PRs #55–#65 show no status checks; `ci.yml` is still the starter workflow | #47 | A4 needs CI results on at least one PR |
| R-020 | 2026-10-29 | The code PRs form one stack: #57 → #58 → #61 → #62 → #60, each containing all commits of the one before | Merge in that order and re-check each diff after the previous merge | Merging #60 first would merge four PRs that were not reviewed on their own |
| R-020 | 2026-10-29 | PR #61 merged to `main` (`7ee567c`, 20:27) and brought in #57 and #58's commits. #57 had no review; Hamza's #58 review (changes requested) came after the merge. | Fixes for the #58 review findings go in a new PR; reviewers check the merged code on `main` before the tag | Code on `main` that was not approved on its own |
| R-021 | 2026-10-30 | PR #75 merged while a review still requested changes; #57 and #67 had merged in A4 without a review | A5 rule: merge only after an approval and a passing CI check (A4 instructor condition 4) | Review evidence weakened; cited in the A4 assessment |
| R-023 | 2026-11-09 | The A5 release README (PR #93) and `cycle2-handoff.md` said role transport and `PATCH`-only were reconciled while `main` still accepted `?role=` and `POST` | Code fixed in PR #97 (issue #96, merged 2026-11-10); release documents to be re-checked against `main` before the tag | The presented release would not have matched the tagged code |
| R-006 | 2026-11-10 | `a5-cycle1-release` was created on `b3613ae` (the #99 merge, 2026-11-09 23:26) before PR #97 merged and while #92, #95, #98 and #88 were still open | Recreate the tag on the final `main` commit after the last A5 merge and before the deadline; check with `git ls-remote --tags origin` (#81) | Without the fix, the graded release would miss the RF-06 fix and the final release documents |
| R-006 | 2026-11-10 | The A5 tag `a5-cycle1-release` stayed on `b3613ae`; a second tag, `a5-cycle1-release_`, was created on the final A5 commit `1bb17f4` instead of moving the first | Preserve the submitted tags; for A6, create `a6-final-release` once, after the last merge, and check it with `git ls-remote --tags origin` (MT-05) | The graded A5 tag did not include the RF-06 fix or the final A5 documents |
| R-024 | 2026-12-03 | The release was tagged with no Cycle 2 code change: MT-03, MT-04 and MT-07..MT-10 not done, MT-06 approved but not merged | All seven recorded as deferred in `cycle2-maturity-summary.md` and `known-limitations.md` | The final release describes the Cycle 1 risks instead of reducing them |
| R-021 | 2026-12-03 | Six of the seven released A6 PRs merged in the last two days; three without an approval of their final commit; two approved PRs (#128, #130) missed the tag | Recorded in `workflow-traceability.md`; branch protection (MT-04) is the open fix | Runbook and A6 README not in the release |

## Closed or Accepted Risks

| Risk ID | Final Status | Reason | Evidence |
|---|---|---|---|
| R-005 | Mitigated | Requirements written and referenced by traceability and contracts | Commit ffe1842; PR #4 |
| R-013 | Accepted | In-memory storage chosen for Cycle 1 (Q-003) | `assumptions-open-questions.md` |
| R-015 | Mitigated | `architecture.md` components now match the component map and the contracts | PR #28 (merged 2026-10-29) |
| R-019 | Mitigated | CI runs the build and tests on every PR and push to `main` | PR #72; `docs/testing/ci-evidence.md` |
| R-016 | Mitigated | Role decisions are in one place in the Logic Layer | TC-010; `RoleCheckServiceTest` (PR #71) |
| R-009, R-011, R-012 | Closed | The A2/A3 situations they describe are past; the A3 tag incident is recorded under Materialized Risks | `task-plan.md`, `re-estimation.md` |

## Final Residual Risks (A6)

The risks that remain in the final release, by category, with the person who owns each one after the course.

| Category | Residual Risk | Related | Owner | Mitigation in the Final Release | Next Action |
|---|---|---|---|---|---|
| Security | Anyone can act as staff, because the role is a simulated header | LIM-002, R-016 | Sydel Ugwu | Synthetic data only; server listens on localhost only; one central role check (`RoleCheckService`) | Real authentication (MT-08) |
| Governance | A pull request can merge without an approval or a passing CI check | R-020, R-021, QA-002 | Joanelis Rivera Matos | Team practice; exceptions are recorded in the release workflow evidence | Branch protection on `main` (MT-04) |
| Governance | The release tag points to the wrong commit | R-006 | Joanelis Rivera Matos | Done right in A6: one tag on the last merge, checked against the tested code (MT-05) | Keep the A6 practice; write the tag name exactly in the release notes |
| Operational | All requests are lost when the application stops; start and recovery are manual; there is no health check | LIM-001, R-013 | Sydel Ugwu, Nova Kurul | Do not restart during a demo; console audit log shows every action; failure and recovery steps in `failure-recovery-notes.md`; FT-103 confirms the restart behaviour | Durable storage (MT-07); merge the runbook (#128, not in the release); health endpoint |
| AI | AI-drafted code or documents contain a mistake that nobody catches | R-004, R-023 | Nova Kurul | Every AI use is logged with its human check; reviewers run the tests themselves; overclaims found in A5 were corrected | Keep the review-and-verify step for every AI-assisted change |
| Technical | Two High data-layer findings (silent overwrite, `clear()` on the interface) are still on `main`; JSON is built and parsed by hand | CRF-006, CRF-007, R-022 | Sydel Ugwu | IDs come only from `nextRequestId()`, so no caller triggers CRF-006 today; HTTP tests cover quotes and malformed input | Merge PR #95 (MT-03); a JSON library |
| User-facing | No web page; students cannot see, edit or cancel their own requests | LIM-004, LIM-006, LIM-007 | Joanelis Rivera Matos, Hamza Bashar | The demo uses the console runner and HTTP requests | Browser page (MT-10); answer Q-005 and Q-006 |

## Risk Review

- The Planning & Process Lead reviews this register at each weekly team meeting and before every phase-gate submission.
- Risk owners update the status of their own risks when triggers occur.
- New risks are added through a PR so the change is reviewable.

### Review Log

| Date | What Changed | Action | Owner |
|---|---|---|---|
| 2026-09-24 | Initial register (R-001..R-008) | A1 baseline | Khaja Shabbir Ahmed |
| 2026-09-25 | Added R-009..R-012 for A2; R-005 owner moved to Hamza (requirements owner in A2); R-006 and R-010 recorded as materialized | A2 update | Khaja Shabbir Ahmed |
| 2026-10-21 | A3 update: added architecture risks R-013..R-018; R-005 → Mitigated; R-006 mitigation changed to match instructor guidance (preserve submitted tags, recreate only before the deadline); recorded A2 and A3 tag incidents | Issue #17 | Khaja Shabbir Ahmed |
| 2026-10-29 | A4 update: added R-019..R-022 (CI, overlapping PRs, review crunch, hand-written JSON); R-003, R-004, R-014, R-017, R-018 materialized; R-015 → Mitigated; R-010 likelihood raised; new `docs/release/known-limitations.md` | Issue #54 | Khaja Shabbir Ahmed |
| 2026-10-29 | After PR #61 merged: R-020 merge recorded as materialized; R-004, R-014, R-017 evidence brought up to date with `main` | PR #66 review (CRF-019) | Khaja Shabbir Ahmed |
| 2026-11-09 | A5 update: R-019 and R-016 → Mitigated; R-009, R-011, R-012 → Closed (A2/A3 past); R-021 → Materialized (merges before approval); added R-023 (release claims not on `main`); R-006 covers the A5 tag; R-003, R-014, R-018, R-020, R-022 evidence brought up to date | Issue #86 | Khaja Shabbir Ahmed |
| 2026-11-10 | After PR #97 merged: R-014 and R-023 updated; R-006 recorded again (A5 tag created before the last merges); #99 added to R-021 | Issue #86 | Khaja Shabbir Ahmed |
| 2026-11-24 | A6 update: added R-024 (Cycle 2 targets not started) and the final residual risks by category; R-006 (A5 tag outcome) and R-021 (A6 timing) updated | Issue #114 | Khaja Shabbir Ahmed |
| 2026-12-04 | Final outcomes at the tag `a6-final-release` (`b706888`), recorded after the tag: R-006 mitigated in A6; R-021 and R-024 materialized in A6; residual risks updated | Issue #120 | Khaja Shabbir Ahmed |
