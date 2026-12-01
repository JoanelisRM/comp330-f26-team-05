# Task Plan (Updated for Assignment 6 / Cycle 2 Operational Maturity & Final Release)

- **Planning Lead:** Khaja Shabbir Ahmed (`@Shabbir04`) · **Cycle 2 Re-Estimation Owner:** Sydel Ugwu (`@Sugwu123`)
- **Backup / Reviewer:** Nova Kurul (`@selkianova`)
- **Gate:** A6 - Final Cycle 2 Release & Operational Maturity (`a6-final-release`)
- **Related Issue:** [Issue #110 - A6: Cycle 2 Re-Estimation / Maturity Backlog](https://github.com/JoanelisRM/comp330-f26-team-05/issues/110)
- **Last Updated:** 2026-12-01

## Prior Cycle Summary (Completed)
- **Assignment 2 (`a2-planning-estimate`):** Completed `TASK-014` through `TASK-028` (scope, traceability, task plan, estimates, risk register, ADR-002, AI-use log).
- **Assignment 3 (`a3-architecture-review`):** Completed architecture diagram, component responsibility map (PR #27), API contracts (`API-001..005`), and initial ADRs.
- **Assignments 4 & 5 (`a4-construction-integration`, `a5-cycle1-release`):** Completed `TASK-101` through `TASK-111`, Java 17 / Maven vertical slice, GitHub Actions CI (`ci.yml`), A4 review remediations (`CRF-001..014`, PR #95), `Cycle1AcceptanceTest`, and Cycle 1 release presentation.

## Active Task Plan: Cycle 2 Operational Maturity & Final Release (Assignment 6)

| Task / Issue | Deliverable / Maturity Target | Primary Owner | Backup / Reviewer | Authoritative GitHub Location | Dependencies | Status |
|---|---|---|---|---|---|---|
| **[Issue #105](https://github.com/JoanelisRM/comp330-f26-team-05/issues/105)** | A6: Assignment 6 Final Evidence README | Sydel Ugwu | Nova Kurul | `/docs/release/assignment6-final-release-package.md` | All A6 deliverables | In Review |
| **[Issue #106](https://github.com/JoanelisRM/comp330-f26-team-05/issues/106)** | A6: Final Release Notes | Joanelis Rivera Matos | Sydel Ugwu | `/docs/release/final-release-notes.md` | `#110`, `#116`, defect/test summaries | In Progress |
| **[Issue #107](https://github.com/JoanelisRM/comp330-f26-team-05/issues/107)** | A6: Final Release Baseline Evidence (`a6-final-release`) | Joanelis Rivera Matos | Sydel Ugwu | GitHub Release & Tag `a6-final-release` | All A6 PRs merged & CI green | Planned |
| **[Issue #108](https://github.com/JoanelisRM/comp330-f26-team-05/issues/108)** | A6: Changed-File Summary Since Assignment 5 | Joanelis Rivera Matos | Sydel Ugwu | `/docs/release/changed-files-since-a5.md` | Final A6 PRs merged | In Progress |
| **[Issue #110](https://github.com/JoanelisRM/comp330-f26-team-05/issues/110)** | A6: Cycle 2 Re-Estimation / Maturity Backlog | Sydel Ugwu | Nova Kurul | `/docs/planning/re-estimation.md`; `/docs/planning/task-plan.md` | `cycle2-handoff.md`, A4 assessment | In Review |
| **[Issue #116](https://github.com/JoanelisRM/comp330-f26-team-05/issues/116)** | A6: Runbook / Operational Readiness Evidence | Sydel Ugwu | Nova Kurul | `/docs/operations/runbook.md` | `ADR-0003`, `runtime-logging-evidence.md` | In Review |
| **[Issue #122](https://github.com/JoanelisRM/comp330-f26-team-05/issues/122)** | A6: Final Presentation Materials Index & Demo Script | Joanelis Rivera Matos | Sydel Ugwu | `/docs/release/presentation-index.md`; `/docs/release/demo-script.md` | `#105`, `#106`, `#116` | In Progress |
| **MAT-001 / MAT-002** | Data Layer Hardening (`CRF-006`, `CRF-007`, `CRF-010`) & End-to-End Acceptance Test (`Cycle1AcceptanceTest`) | Sydel Ugwu | Hamza Bashar | `SupportRequestRepository.java`, `InMemorySupportRequestRepository.java`, `Cycle1AcceptanceTest.java` (PR #95) | A4 baseline | Completed & Approved |
| **A6 Governance, QA & Postmortem** | Postmortem, Final CI/Test Evidence, Defect Review, Security/Governance Checklist, Risk Register & AI-Use Log Finalization | Nova Kurul, Hamza Bashar, Khaja Shabbir Ahmed | Team 05 | `/docs/operations/postmortem-cycle1.md`, `/docs/testing/`, `/docs/quality/`, `/docs/security/`, `/docs/ai/ai-use-log.md` | Code & docs complete | In Progress |
