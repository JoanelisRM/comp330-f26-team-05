# CampusConnect Operational Runbook & Readiness Evidence (Cycle 2)

- **Deliverable:** Runbook / Operational Readiness Evidence (COMP 330, Assignment 6)
- **Authoritative GitHub Location:** `/docs/operations/runbook.md`
- **Primary Owner:** Sydel Ugwu (`@Sugwu123`, Architecture & Development Lead)
- **Backup Owner / Reviewer:** Nova Kurul (`@selkianova`, Operations & Evidence Lead)
- **Related Issue:** [Issue #116 - A6: Runbook / Operational Readiness Evidence](https://github.com/JoanelisRM/comp330-f26-team-05/issues/116)
- **Related Evidence on `main`:** `/pom.xml`, `/.github/workflows/ci.yml`, `/docs/decisions/ADR-001-tech-stack.md`, `/docs/decisions/ADR-002-cycle-1-scope-tradeoffs.md`, `/docs/observability/observability-plan.md`, `/docs/operations/failure-recovery-notes.md`, `/docs/testing/ci-evidence.md`, `/docs/testing/final-test-evidence.md`, `/docs/release/known-limitations.md`
- **Release Baseline:** `a6-final-release`
- **Last Updated:** 2026-12-03

## 1. System Overview, Dependencies & Operating Assumptions

CampusConnect is a layered Java 17 / Maven application implementing the student support request workflow (`Presentation` -> `Logic` -> `Data`, plus `Observability/Logging`) for Team 05.

### Dependencies & Supply-Chain Footprint
- **Java Development Kit (JDK):** OpenJDK 17 or newer (required for `com.sun.net.httpserver.HttpServer`, Java records, and switch expressions).
- **Build Tool:** Apache Maven 3.9+ (`mvn`).
- **External Runtime Dependencies:** **None** (zero third-party runtime packages, minimizing supply-chain exposure).
- **Test-Only Dependency:** `org.junit.jupiter:junit-jupiter:5.10.2` (Eclipse Public License v2.0, `test` scope only).

### Operating Assumptions & Boundaries
- **Localhost Only:** The HTTP/JSON server binds strictly to `127.0.0.1` (default port `8080`) and is not exposed to public networks.
- **Synthetic Data Only (`REQ-004`):** No real Loyola student data, university IDs, emails, or credentials are entered, stored, or logged.
- **Volatile In-Memory Store (`Q-003`):** All requests live in `InMemorySupportRequestRepository` while the JVM runs and reset cleanly on restart.
- **Simulated Roles (`REQ-006`, PR #97):** `X-Simulated-Role` (`STUDENT` or `STAFF`) is a local demonstration header enforced centrally by `RoleCheckService` (`API-005`), not production SSO authentication.

## 2. Setup, Verification, and Run Instructions

### 2.1 Clone Repository & Check Tooling
```bash
git clone https://github.com/JoanelisRM/comp330-f26-team-05.git
cd comp330-f26-team-05
java -version
mvn -version
```

### 2.2 Run Automated Unit & HTTP Tests
```bash
mvn -B clean test
```
Expected result on `main`: `BUILD SUCCESS` with **36 passing JUnit 5 tests across 5 test classes**:
- `InMemorySupportRequestRepositoryTest`
- `RoleCheckServiceTest`
- `RequestStatusTest`
- `CampusConnectAppSubmitTest`
- `CampusConnectAppRoleTransportTest`

*(Note: Additional end-to-end acceptance tests in `Cycle1AcceptanceTest` and repository duplicate-ID hardening `CRF-006` were prepared and approved in unmerged PR #95 and are tracked as pending until merged.)*

### 2.3 Run Deterministic Diagnostic Verification (`--demo` Mode)
```bash
mvn compile exec:java
```
Executes the Cycle 1 verification flow (valid submission, whitespace rejection, `STUDENT` role denial, staff list, `OPEN -> IN_PROGRESS -> RESOLVED` transitions, and disallowed `RESOLVED -> OPEN` reopen) and emits structured `AuditLogger` output to `stdout`.

### 2.4 Launch Localhost HTTP/JSON Server
```bash
mvn compile exec:java -Dexec.args="--serve 8080"
```
To use an alternate port when `8080` is occupied:
```bash
mvn compile exec:java -Dexec.args="--serve 8081"
```

### 2.5 Live Smoke-Test Commands (`API-001` through `API-005`)
```bash
curl -i -X POST http://127.0.0.1:8080/api/requests   -H "Content-Type: application/json"   -H "X-Simulated-Role: STUDENT"   -d '{"category":"Academic Advising","title":"Lab conflict","description":"Synthetic smoke test request"}'

curl -i -X GET http://127.0.0.1:8080/api/requests   -H "X-Simulated-Role: STAFF"

curl -i -X PATCH http://127.0.0.1:8080/api/requests/REQ-1001/status   -H "Content-Type: application/json"   -H "X-Simulated-Role: STAFF"   -d '{"newStatus":"IN_PROGRESS"}'
```

## 3. Common Failure Symptoms, Diagnosis Steps & Recovery Paths

For additional failure-mode and recovery analysis, see `/docs/operations/failure-recovery-notes.md`.

| Failure Symptom / HTTP Code | Detection Signal (`AuditLogger` / Console) | Root Cause | Diagnosis Steps | Recovery / Resolution Path |
|---|---|---|---|---|
| **HTTP `400 Bad Request` (`VALIDATION_ERROR`)** | `level=WARN` / `event=SUBMISSION_REJECTED` or `TRANSITION_REJECTED` | Missing, empty (`""`), or whitespace-only (`"   "`) `category`, `title`, `description`, or unrecognized `newStatus` value. | Read `missingFields` in JSON body and `details=` in `AuditLogger` output. | Resubmit with non-blank text for all three required fields (`REQ-001`) or valid status enum (`OPEN`, `IN_PROGRESS`, `RESOLVED`). |
| **HTTP `403 Forbidden` (`ROLE_DENIED`)** | `level=WARN` / `event=ROLE_DENIED` | Missing/blank `X-Simulated-Role` header, invalid role string, `STAFF` calling `POST /api/requests`, or `STUDENT` calling `GET` / `PATCH` endpoints. | Confirm HTTP request includes `X-Simulated-Role` header (`?role=` query fallback was removed in merged PR #97). | Send `X-Simulated-Role: STUDENT` for `POST /api/requests` and `X-Simulated-Role: STAFF` for `GET` / `PATCH`. |
| **HTTP `404 Not Found` (`NOT_FOUND`)** | `level=WARN` / `event=TRANSITION_REJECTED` | Non-existent `requestId`, wrong endpoint path, or JVM restart cleared in-memory records (`Q-003`). | Call `GET /api/requests` (`X-Simulated-Role: STAFF`) to inspect active `REQ-####` IDs in memory. | Re-create synthetic test records after a restart or correct the `requestId` in the `PATCH` URL. |
| **HTTP `409 Conflict` (`INVALID_TRANSITION`)** | `level=WARN` / `event=TRANSITION_REJECTED` | Staff tried to skip `IN_PROGRESS` (`OPEN -> RESOLVED`), repeat the current status, or reopen a `RESOLVED` request (`Q-002`). | Check current status via `GET /api/requests` and inspect the transition error in `AuditLogger`. | Follow the forward-only lifecycle `OPEN -> IN_PROGRESS -> RESOLVED` (`REQ-003`). |
| **Duplicate `requestId` overwrite risk (`CRF-006`)** | Tracked in unmerged PR #95 (`pending`) | On current `main`, calling `repository.save(...)` manually with an existing ID would overwrite that key; production code avoids this by calling `nextRequestId()`. | Verify callers always allocate IDs via `SupportRequestRepository.nextRequestId()`. | Do not reuse existing IDs; once PR #95 merges, duplicate IDs will throw `IllegalArgumentException`. |
| **`java.net.BindException: Address already in use`** | JVM startup crash on `HttpServer.create` | Another process on the host is bound to `127.0.0.1:8080`. | Run `lsof -i :8080` (macOS/Linux) to identify the PID holding port `8080`. | Stop the conflicting process or start CampusConnect on another port (`-Dexec.args="--serve 8081"`). |
| **Maven compiler version error during `mvn test`** | `Fatal error compiling: invalid target release: 17` | Shell `JAVA_HOME` points to JDK < 17. | Run `java -version` and `mvn -version` to check active JDK. | Set `JAVA_HOME` to OpenJDK 17+ and re-run `mvn -B clean test`. |

## 4. Runtime Observability & Rollback Procedure

### Structured Audit Log Format (`Q-007`)
`AuditLogger` (`src/main/java/edu/luc/comp330/campusconnect/observability/AuditLogger.java`) emits one structured line per operation:
```text
<ISO-8601-UTC> | level=<INFO|WARN|ERROR> | event=<EVENT_TYPE> | role=<STUDENT|STAFF|NONE> | requestId=<REQ-####|N/A> | outcome=<SUCCESS|REJECTED|DENIED|ERROR> | details=<Message>
```
See `/docs/observability/observability-plan.md`, `/docs/testing/ci-evidence.md`, and `/docs/testing/final-test-evidence.md` for full observability and verification details on `main`.

### Rollback Procedure
Because every phase gate is immutably tagged in Git (`a4-construction-integration`, `a5-cycle1-release`, `a6-final-release`), an engineer can roll back to the prior verified Cycle 1 release baseline in two commands:
```bash
git checkout a5-cycle1-release
mvn -B clean test
```

## 5. Supportability & Component Ownership

| Operational Area | Primary Owner | Backup Owner |
|---|---|---|
| Architecture, Data Layer (`API-004`) & Runbook | Sydel Ugwu (`@Sugwu123`) | Nova Kurul (`@selkianova`) |
| GitHub Actions CI (`ci.yml`), Observability & AI Governance | Nova Kurul (`@selkianova`) | Hamza Bashar (`@hbashar786`) |
| Automated Test Suites, Code Review & Defect Tracking | Hamza Bashar (`@hbashar786`) | Sydel Ugwu (`@Sugwu123`) |
| Planning, Risk Register & HTTP Endpoint Verification | Khaja Shabbir Ahmed (`@Shabbir04`) | Joanelis Rivera Matos (`@JoanelisRM`) |
| Final Release Notes, Baseline Tagging & Presentation | Joanelis Rivera Matos (`@JoanelisRM`) | Sydel Ugwu (`@Sugwu123`) |
