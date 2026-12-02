# Release Notes

## Release Identification

**Release Date:**  12/03/2026 

**Release Gate / Milestone:** Cycle 6 

**Git Tag / Commit:**  A6-final-release 

**Deployment / Environment:** Localhost 

## Release Summary

Current release includes updated documentation of the system and a code demo with simple base testing. 

## What Shipped

| Capability | Related Requirements | Release Status |
|---|---|---|
| Simulated student can submit a synthetic support request | REQ-001, REQ-004, REQ-005, REQ-006 | Included |
| Simulated staff can view the list of submitted support requests | REQ-002, REQ-006 | Included |
| Simulated staff can update a request's status along OPEN -> IN_PROGRESS -> RESOLVED | REQ-003, REQ-005, REQ-006 | Included |

## Changes After Cycle 1

| Area | Change | Why It Matters | Related Evidence |
|---|---|---|---|
| AI Evidence | Added new AI-Use logs | Records AI-assisted work with human verification | docs/ai |
| Release notes | Added final release notes that coincides with the release of cycle 2 | Documents the system's current capabilities and any limitations present | docs/release | 
| Observability | Added/updated files detailing the system’s internal state through the use of logs and metrics | Provides documentation on how the system is currently running | docs/observability |
| Operations | Added documentation on the process and tools used to deploy, run, and monitor the system | Improves overall supportability and aids in better understanding the system | docs/operations |

## Known Limitations

| Limitation ID | Summary | Impact |
|---|---|---|
| LIM-001 | Data is lost when the application stops or restarts. | A restart during a demo or test run looks like data loss. |
| LIM-002 | There is no real login. | Role checks prove the workflow rules but not security. |
| LIM-003 | There is no hosted deployment. | Only the person running it can use it. |
| LIM-004 | There is no browser page as the Presentation Layer is a JSON HTTP API plus a console demo runner | Users need `curl` or the demo runner |
| LIM-005 | Duplicate submissions are not detected | Staff may see the same request twice. |
| LIM-006 | Students cannot view the status of requests they submitted. | Students must ask staff for the status. |
| LIM-007 | Students cannot edit or cancel a request. | The answer and the system disagree. |
| LIM-008 | Only the current status and the time of the last change are kept. | A status change cannot be traced to a person afterwards. |
| LIM-009 | Category is free text, so any non-blank value is accepted. | Categories can be inconsistent. |
| LIM-010 | A resolved request cannot be reopened, and a status cannot move backwards (Open → In Progress → Resolved only). | A request resolved by mistake has to be submitted again. |

## Final Release Judgement

While there haven't been any updates to the overall code, the documentation that has been added to the current cycle serves as a serviceable end point for this final release. As long as any engineers and the team can understand the current state of the code, this release is ready to go. 
