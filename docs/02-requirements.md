# 02 · Requirements

> IDs are stable. User stories, tests and commits reference them (e.g. `FR-APP-03`).
> **Source** column: `Brief` = the project author's brief · `Design` = added during design review (my recommendation, can be challenged) · `JD` = traceable to a line in the attached job description.

## 1. Business requirements

| ID | Requirement | Source |
|---|---|---|
| BR-01 | The system shall manage a placement season from student registration to placement reporting. | Brief |
| BR-02 | Eligibility decisions shall be automatic, consistent and explainable. | Brief |
| BR-03 | Application status shall only change through defined, authorised transitions, with full history. | Brief |
| BR-04 | Placement statistics shall be derived from recorded data, not entered manually. | Brief |
| BR-05 | Only trusted recruiters (approved by the placement office) may publish jobs. | Design |
| BR-06 | Academic data used for eligibility shall be verified by the placement office before a student can apply. | Design |

## 2. Functional requirements

### 2.1 User management and authentication (AUTH)

| ID | Requirement | Priority | Source |
|---|---|---|---|
| FR-AUTH-01 | A student can register with email, password, roll number, name, department and graduation year. | Must | Brief |
| FR-AUTH-02 | A recruiter can register with email, password, name, designation and a company (new or existing). The account starts as `PENDING_APPROVAL`. | Must | Brief + Design |
| FR-AUTH-03 | An admin can approve or reject a pending recruiter. Only approved recruiters can log in. | Must | Design |
| FR-AUTH-04 | The first admin account is created by a database migration; no public admin registration. | Must | Design |
| FR-AUTH-05 | Users log in with email and password and log out; the server session is invalidated on logout. | Must | Brief |
| FR-AUTH-06 | Passwords are stored as BCrypt hashes, never in plain text or reversible form. | Must | Brief |
| FR-AUTH-07 | Every endpoint enforces role-based access; a user can only read or change data they own or are responsible for. | Must | Brief |
| FR-AUTH-08 | A user can view their own profile and change their password. | Should | Brief |

### 2.2 Student management (STU)

| ID | Requirement | Priority | Source |
|---|---|---|---|
| FR-STU-01 | A student profile holds roll number, name, email, department, graduation year, CGPA, active backlogs, backlog history, skills, resume link and resume summary. | Must | Brief |
| FR-STU-02 | Validation: CGPA 0.00 to 10.00 (2 decimals); backlogs ≥ 0; active backlogs ≤ backlog history; graduation year within a configured range; roll number and email unique. | Must | Brief |
| FR-STU-03 | A new profile is `UNVERIFIED`. An admin verifies it. After verification, academic fields (department, graduation year, CGPA, backlogs) can only be changed by an admin. | Must | Design |
| FR-STU-04 | A student can edit skills, resume link and resume summary at any time. | Must | Brief |
| FR-STU-05 | An admin can list and search students with pagination and filters (department, graduation year, verification status). | Should | Design |

### 2.3 Company and recruiter management (COMP)

| ID | Requirement | Priority | Source |
|---|---|---|---|
| FR-COMP-01 | A company has a unique name, website, industry and description. | Must | Brief |
| FR-COMP-02 | A recruiter belongs to exactly one company; a company can have many recruiters. | Must | Design |
| FR-COMP-03 | A recruiter can update their own company's details. | Should | Brief |

### 2.4 Job postings (JOB)

| ID | Requirement | Priority | Source |
|---|---|---|---|
| FR-JOB-01 | A recruiter can create a job posting with title, description, location, package (LPA), application deadline, required skills and eligibility criteria. | Must | Brief |
| FR-JOB-02 | Eligibility criteria: minimum CGPA, maximum active backlogs, allowed departments (empty = all), graduation year, required skills. | Must | Brief |
| FR-JOB-03 | A job moves `DRAFT → OPEN → CLOSED`. Only `OPEN` jobs accept applications. Publishing requires a deadline in the future. | Must | Design |
| FR-JOB-04 | Eligibility criteria cannot be changed once the job has at least one application. | Must | Design |
| FR-JOB-05 | A recruiter defines ordered interview rounds for a job (e.g. 1 Aptitude, 2 Technical, 3 HR). | Must | Brief |
| FR-JOB-06 | Anyone logged in can browse `OPEN` jobs with pagination and sorting (by deadline, package, posted date). | Must | Brief |
| FR-JOB-07 | Recruiters can only see and manage their own company's jobs. | Must | Design |

### 2.5 Eligibility engine (ELIG)

| ID | Requirement | Priority | Source |
|---|---|---|---|
| FR-ELIG-01 | Eligibility is decided by one service only. No other class re-implements any rule. | Must | Brief |
| FR-ELIG-02 | Rules: CGPA ≥ minimum (inclusive); active backlogs ≤ maximum (inclusive); department in allowed list (or list empty); graduation year equals required year (or none set); student has **all** required skills (case-insensitive). | Must | Brief |
| FR-ELIG-03 | All rules are evaluated (no short-circuit) so the result lists **every** failed rule with a human-readable reason. | Must | Brief |
| FR-ELIG-04 | A student can check eligibility for one job, or list all open jobs with an eligible flag and reasons. | Must | Brief |
| FR-ELIG-05 | When a job is published, eligibility for all verified students of that graduation year is computed in parallel and eligible students are notified. | Should | Design |

### 2.6 Applications and lifecycle (APP)

| ID | Requirement | Priority | Source |
|---|---|---|---|
| FR-APP-01 | A verified, eligible student can apply to an `OPEN` job before its deadline. | Must | Brief |
| FR-APP-02 | Duplicate applications (same student, same job) are rejected, including concurrent attempts. | Must | Brief |
| FR-APP-03 | Applications after the deadline, to non-`OPEN` jobs, or from ineligible/unverified students are rejected with a specific reason. | Must | Brief |
| FR-APP-04 | Status changes follow the transition table in `05-system-design.md` §5; any other change is rejected. | Must | Brief |
| FR-APP-05 | Each transition is restricted to an actor: the student for `WITHDRAWN`, `OFFER_ACCEPTED`, `OFFER_DECLINED`; the job's recruiter for all others. | Must | Design |
| FR-APP-06 | Every status change records from-status, to-status, actor, timestamp and optional remark, in the same transaction as the change. | Must | Brief |
| FR-APP-07 | A student can withdraw from `APPLIED`, `UNDER_REVIEW`, `SHORTLISTED` or `INTERVIEW`. A withdrawn application cannot be re-opened and the student cannot re-apply to that job. | Must | Brief + Design |
| FR-APP-08 | A student sees all their applications with current status and history. A recruiter sees all applications to their jobs, filterable by status. | Must | Brief |
| FR-APP-09 | Concurrent status updates to the same application must not silently overwrite each other (optimistic locking). | Must | Design |

### 2.7 Interviews (INT)

| ID | Requirement | Priority | Source |
|---|---|---|---|
| FR-INT-01 | A recruiter schedules an interview for an application in `INTERVIEW` status, for one round of that job, with a date-time. | Must | Brief |
| FR-INT-02 | A recruiter records the result (`PASSED`, `FAILED`, `NO_SHOW`) with feedback and an optional 1–5 rating. One evaluation per application per round. | Must | Brief |
| FR-INT-03 | After results, the recruiter moves the application on (`SELECTED` or `REJECTED`) through the normal lifecycle. | Must | Brief |

### 2.8 Offers (OFF)

| ID | Requirement | Priority | Source |
|---|---|---|---|
| FR-OFF-01 | A recruiter issues one offer per `SELECTED` application, with package (LPA) and response deadline. The application becomes `OFFERED`. | Must | Brief |
| FR-OFF-02 | The student accepts or declines before the response deadline. | Must | Brief |
| FR-OFF-03 | (Optional policy) Once a student accepts one offer, they cannot apply to further jobs. Off by default; configurable. | Could | Design |

### 2.9 Reports (REP)

| ID | Requirement | Priority | Source |
|---|---|---|---|
| FR-REP-01 | Company-wise: applications, shortlisted, selected, offers accepted, selection rate per company. | Must | Brief |
| FR-REP-02 | Department-wise: students, placed students, placement percentage, average and highest package. | Must | Brief |
| FR-REP-03 | Overall: total applications, total offers accepted, average and highest package. | Must | Brief |
| FR-REP-04 | Student application history: every application with company, job, status and status history. | Must | Brief |
| FR-REP-05 | Any report can be exported as CSV. | Should | Design |
| FR-REP-06 | Report definitions (binding): **selection rate** = applications that reached `SELECTED` or later ÷ applications not `WITHDRAWN`; **placed** = has an `OFFER_ACCEPTED` offer; **package statistics** use accepted offers' package, never the job posting's advertised package. | Must | Design |

### 2.10 Notifications (NOT)

| ID | Requirement | Priority | Source |
|---|---|---|---|
| FR-NOT-01 | A student gets an in-app notification on every status change of their application. | Must | Brief |
| FR-NOT-02 | Notifications are created only after the status change has committed. | Must | Design |
| FR-NOT-03 | A user can list their notifications and mark them read. | Should | Design |
| FR-NOT-04 | An email channel exists behind the same interface; in the first release it logs instead of sending. | Should | Design |

## 3. Non-functional requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-01 | Security | No secrets (DB password, etc.) in the repository; configuration via environment variables. |
| NFR-02 | Security | Passwords, password hashes and session IDs never appear in logs or API responses. |
| NFR-03 | Security | CSRF protection stays enabled for browser sessions; API returns `401` when not logged in and `403` when not permitted. |
| NFR-04 | Data integrity | Multi-step writes (apply, status change, offer) are atomic: all steps commit or none do. |
| NFR-05 | Data integrity | Uniqueness and range rules are enforced in the database as well as in code. |
| NFR-06 | Auditability | Application status history is append-only; nothing updates or deletes history rows. |
| NFR-07 | Performance | Every list endpoint is paginated (default 20, maximum 100). Performance targets will be set only after we measure. |
| NFR-08 | Maintainability | Layered architecture (Controller → Service → Repository); business rules live only in services and the domain core. |
| NFR-09 | Testability | Time is read from an injected `java.time.Clock`; domain logic is testable without Spring or a database. |
| NFR-10 | Quality | Every push runs `mvn verify` in CI; the main branch must stay green. |
| NFR-11 | Usability (API) | Errors use one JSON format (RFC 9457 Problem Details) with a machine-readable code and a human message. |
| NFR-12 | Portability | Runs with Java 21, Maven and MySQL 8 on Windows, macOS or Linux; setup documented in README. |
| NFR-13 | Observability | Structured log line for every state-changing operation (who, what, which id), at INFO level. |

## 4. JD traceability

| JD line (exact quote) | Where this project addresses it |
|---|---|
| “Assisting in the collection and documentation of business / project requirements, development of user stories, and estimates.” | This file, `03-user-stories.md`, `04-backlog-and-sprint-plan.md` |
| “Design, develop, and unit test applications in accordance with established standards.” | `05-system-design.md`, NFR-08 to NFR-10, test plan per milestone |
| “Participating in peer-reviews of solution designs and related code.” | `docs/adr/`, `code-review-checklist.md`, PR template |
| “Working on minor bug fixes as per the defined Testing Framework of the organization.” | Bug report template; Milestone 9 regression workflow |
| “Analyzing and resolving technical and application problems.” | NFR-11, NFR-13; Milestone 9 debugging write-ups |
| “Writing and maintaining code in line with the SDLC standards.” | NFR-10, PR template, branch workflow in README |
