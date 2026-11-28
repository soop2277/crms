# 05 · System design

> Covers architecture, domain model, the two core mechanisms (eligibility engine and application lifecycle), transactions and concurrency, error model, security model and the API outline. Decisions with real alternatives are recorded as ADRs in `docs/adr/`.

## 1. Architecture overview

One deployable Spring Boot application (a modular monolith) with a strict layered structure. See [ADR-0005](adr/0005-package-by-feature-layered-monolith.md).

```mermaid
flowchart TD
  CL["Clients: Postman, Swagger UI, optional web UI"] --> SEC["Spring Security filter chain"]
  SEC --> CTRL["Controllers + request/response DTOs + @Valid"]
  CTRL --> SVC["Services: workflows, @Transactional"]
  SVC --> DOM["Domain core (no framework imports): eligibility rules, status rules"]
  SVC --> REPO["Repositories: Spring Data JPA; JdbcTemplate for reports"]
  REPO --> DB[("MySQL 8, schema by Flyway")]
  SVC --> EVT["Application events"]
  EVT --> NOTIF["Notification listeners (after commit)"]
  CTRL -.-> GEH["GlobalExceptionHandler → Problem Details JSON"]
```

### Layer rules (enforced in code review)

| Layer | May depend on | Must not |
|---|---|---|
| Controller | Service, DTOs | Call repositories; contain business `if`s; return entities |
| Service | Domain core, repositories, other services' public methods | Know about HTTP (`HttpServletRequest`, status codes) |
| Domain core | Java standard library only | Import Spring, JPA, or anything I/O |
| Repository | Entities | Contain workflow logic |

### Packages (by feature, layers inside)

```
com.crms
├── CrmsApplication.java
├── common        exception hierarchy, GlobalExceptionHandler, BaseEntity, ClockConfig, PageRequest limits
├── security      SecurityConfig, CrmsUserDetailsService, CurrentUser
├── user          AppUser, Role, AccountStatus, AuthController, RegistrationService
├── student       Student, Department, Skill, VerificationStatus, StudentService, StudentController
├── company       Company, Recruiter, CompanyService, RecruiterAdminController
├── job           JobPosting (+Builder), EligibilityCriteria, InterviewRound, JobStatus, JobService, JobController
├── eligibility   EligibilityRule, five rule classes, EligibilityEngine, EligibilityResult, RuleResult, EligibilityService
├── application   JobApplication, ApplicationStatus, StatusTransitionPolicy, StatusHistory, ApplicationService, ApplicationLifecycleService
├── interview     Interview, InterviewResult, InterviewService, InterviewController
├── offer         PlacementOffer, OfferStatus, OfferService, OfferController
├── notification  Notification, NotificationChannel, NotificationSender (+ subclasses), NotificationSenderFactory, listeners
└── report        ReportJdbcRepository, ReportService, CsvExporter, ReportController
```

Inside each feature: `XController` (web), `XService` (business), `XRepository` (persistence), `dto/` (records). Visibility is as narrow as possible: classes only used inside a feature are package-private.

## 2. Domain model

```mermaid
classDiagram
  direction LR
  class AppUser { id; email; passwordHash; role; status }
  class Student { rollNumber; name; cgpa; activeBacklogs; backlogHistory; graduationYear; verification }
  class Recruiter { name; designation }
  class Company { name; website; industry }
  class Department { code; name }
  class Skill { name }
  class JobPosting { title; packageLpa; deadline; status }
  class EligibilityCriteria { minCgpa; maxActiveBacklogs; graduationYear }
  class InterviewRound { roundNumber; name; mode }
  class JobApplication { status; appliedAt; version }
  class StatusHistory { fromStatus; toStatus; changedBy; changedAt; remark }
  class Interview { scheduledAt; result; feedback; rating }
  class PlacementOffer { packageLpa; responseDeadline; status }

  AppUser "1" *-- "0..1" Student : profile
  AppUser "1" *-- "0..1" Recruiter : profile
  Company "1" o-- "*" Recruiter : employs
  Student "*" --> "1" Department
  Student "*" --> "*" Skill
  Company "1" --> "*" JobPosting
  JobPosting "1" *-- "1" EligibilityCriteria
  JobPosting "1" *-- "*" InterviewRound
  JobPosting "*" --> "*" Skill : requires
  EligibilityCriteria "*" --> "*" Department : allows
  JobApplication "*" --> "1" Student
  JobApplication "*" --> "1" JobPosting
  JobApplication "1" *-- "*" StatusHistory
  JobApplication "1" *-- "*" Interview
  Interview "*" --> "1" InterviewRound
  JobApplication "1" -- "0..1" PlacementOffer
```

Filled diamond = **composition** (part dies with the whole). Hollow diamond = **aggregation** (part lives independently). Plain arrow = **association**. Why accounts and profiles are composed rather than inherited: [ADR-0002](adr/0002-composition-for-user-profiles.md).

## 3. Eligibility engine

### 3.1 Contract

```java
public interface EligibilityRule {
    RuleResult evaluate(StudentProfile student, EligibilityCriteria criteria);
    default String name() { return getClass().getSimpleName(); }
}

public record RuleResult(String ruleName, boolean passed, String reason) { }

public record EligibilityResult(boolean eligible, List<RuleResult> failures) { }
```

`EligibilityEngine` receives `List<EligibilityRule>` through its constructor, runs **every** rule (no short-circuit, FR-ELIG-03), and returns an `EligibilityResult`. It has no framework imports, so it is unit-tested with plain JUnit. `EligibilityService` (Spring bean) loads data and calls the engine; it is the **only** entry point used by job listing, single-job checks, applying, and bulk notification (FR-ELIG-01).

### 3.2 Rules (binding semantics)

| Rule class | Passes when | Failure reason example |
|---|---|---|
| `MinimumCgpaRule` | `cgpa >= minCgpa` (inclusive; compared as `BigDecimal`, never `double`) | “CGPA 7.20 is below the required 7.50” |
| `ActiveBacklogRule` | `activeBacklogs <= maxActiveBacklogs` (inclusive) | “2 active backlogs; at most 0 allowed” |
| `DepartmentRule` | allowed list empty, or contains student's department | “Department ECE is not in the allowed list: CSE, IT” |
| `GraduationYearRule` | no year set, or equal to student's year | “Graduation year 2027 does not match the required 2026” |
| `RequiredSkillsRule` | student's skills ⊇ required skills (normalised, case-insensitive) | “Missing required skills: Spring Boot, SQL” |

### 3.3 Eligible vs can-apply

**Eligibility** is pure: student profile vs criteria. **Can apply** adds process rules that belong to the application workflow, not the engine: profile `VERIFIED`, job `OPEN`, deadline not passed, no existing application. Keeping these apart means the engine stays a pure function and the reasons a student sees are precise.

## 4. Job posting lifecycle

`DRAFT → OPEN → CLOSED`. Publish requires a future deadline. Criteria are editable in `DRAFT` and in `OPEN` only while there are zero applications (FR-JOB-04). A scheduled check is **not** used to close jobs at the deadline; the deadline is enforced at apply time against the injected `Clock`, which is simpler and always correct.

## 5. Application lifecycle

```mermaid
stateDiagram-v2
  [*] --> APPLIED
  APPLIED --> UNDER_REVIEW
  UNDER_REVIEW --> SHORTLISTED
  SHORTLISTED --> INTERVIEW
  INTERVIEW --> SELECTED
  SELECTED --> OFFERED
  OFFERED --> OFFER_ACCEPTED
  OFFERED --> OFFER_DECLINED
  UNDER_REVIEW --> REJECTED
  SHORTLISTED --> REJECTED
  INTERVIEW --> REJECTED
  APPLIED --> WITHDRAWN
  UNDER_REVIEW --> WITHDRAWN
  SHORTLISTED --> WITHDRAWN
  INTERVIEW --> WITHDRAWN
```

### 5.1 Transition table (the single source of truth)

| From | To | Actor | Triggered through |
|---|---|---|---|
| — | `APPLIED` | Student | `POST /api/jobs/{id}/applications` |
| `APPLIED` | `UNDER_REVIEW` | Job's recruiter | status endpoint |
| `UNDER_REVIEW` | `SHORTLISTED`, `REJECTED` | Job's recruiter | status endpoint |
| `SHORTLISTED` | `INTERVIEW`, `REJECTED` | Job's recruiter | status endpoint |
| `INTERVIEW` | `SELECTED`, `REJECTED` | Job's recruiter | status endpoint |
| `SELECTED` | `OFFERED` | Job's recruiter | **offer endpoint only** (creates the offer in the same transaction) |
| `OFFERED` | `OFFER_ACCEPTED` | Student | offer accept endpoint, before response deadline |
| `OFFERED` | `OFFER_DECLINED` | Student; or recruiter once the response deadline has passed | offer decline endpoint |
| `APPLIED`, `UNDER_REVIEW`, `SHORTLISTED`, `INTERVIEW` | `WITHDRAWN` | Student (owner) | withdraw endpoint |

Terminal states: `REJECTED`, `WITHDRAWN`, `OFFER_ACCEPTED`, `OFFER_DECLINED`.

### 5.2 Where each part lives

| Concern | Class | Why there |
|---|---|---|
| *Which* moves exist | `ApplicationStatus` enum, `private static final EnumMap` + `canTransitionTo()` | Data about states belongs with the states |
| *Who* may make a move | `StatusTransitionPolicy` | Authorisation is a separate reason to change (SRP) |
| Guarding the field | `JobApplication.transitionTo(target, actorId, clock)`, no public setter | Encapsulation: nobody can bypass the check |
| Persisting, history, events | `ApplicationLifecycleService` | Coordination and transactions are a service's job |

Why an enum table rather than the State pattern: [ADR-0006](adr/0006-application-lifecycle-as-enum-state-machine.md).

## 6. Transactions and concurrency

### 6.1 Submitting an application

```mermaid
sequenceDiagram
  participant C as ApplicationController
  participant S as ApplicationService (@Transactional)
  participant E as EligibilityService
  participant R as Repositories
  participant DB as MySQL
  participant L as NotificationListener
  C->>S: apply(studentId, jobId)
  S->>R: load student, job
  S->>S: check VERIFIED, OPEN, deadline vs Clock
  S->>E: evaluate(student, job)
  E-->>S: EligibilityResult
  S->>R: existsByStudentAndJob? (friendly 409)
  S->>R: save application (APPLIED) + history row
  R->>DB: INSERT x2 (one transaction)
  S-->>C: ApplicationResponse
  Note over S,DB: commit
  DB-->>L: AFTER_COMMIT event → create notification
```

- **Boundary:** the whole `apply()` method. Any `RuntimeException` rolls back both inserts.
- **Duplicate race:** two requests can both pass the `exists` check. The `UNIQUE (student_id, job_id)` constraint makes the second `INSERT` fail; the service converts `DataIntegrityViolationException` into `DuplicateApplicationException` → `409`. `synchronized` would not solve this: it works only inside one JVM and not across two app instances.
- **Notifications** use `@TransactionalEventListener(phase = AFTER_COMMIT)` so a rolled-back change never produces a notification.

### 6.2 Concurrent status updates

`JobApplication` has a JPA `@Version` column. The status request carries the version the client last saw. If someone else changed the row in between, Hibernate throws `OptimisticLockException` → `409 CONCURRENT_MODIFICATION`. Chosen over pessimistic locking because conflicts are rare and no lock is held while a recruiter thinks.

### 6.3 Bulk eligibility on publish (US-14)

After the publish transaction commits, a listener submits one `Callable<EligibilityResult>` per verified student to a bounded `ExecutorService` (fixed pool, size from config). Results are collected through `Future`s; a failure for one student is logged and does not stop the others. Notifications for eligible students are then saved in batches. This is the one place multithreading is genuinely useful in CRMS; it will be benchmarked before any speed claim is made.

## 7. Error model

All errors use **RFC 9457 Problem Details** (`application/problem+json`), produced by one `@RestControllerAdvice`:

```json
{
  "type": "https://crms.example/errors/not-eligible",
  "title": "Student is not eligible",
  "status": 422,
  "detail": "You do not meet 2 of the job's criteria.",
  "instance": "/api/jobs/42/applications",
  "code": "NOT_ELIGIBLE",
  "reasons": ["CGPA 7.20 is below the required 7.50", "2 active backlogs; at most 0 allowed"]
}
```

### Exception hierarchy → HTTP status

| Exception (all extend `CrmsException extends RuntimeException`) | HTTP | Example codes |
|---|---|---|
| `ValidationException` / bean validation failures | 400 | `VALIDATION_FAILED` (with field errors) |
| (Spring Security) not authenticated | 401 | `UNAUTHENTICATED` |
| `AccessDeniedException`, `AccountNotActiveException` | 403 | `FORBIDDEN`, `ACCOUNT_PENDING_APPROVAL`, `ACADEMIC_DATA_LOCKED` |
| `ResourceNotFoundException` | 404 | `JOB_NOT_FOUND`, `APPLICATION_NOT_FOUND` |
| `ConflictException` and subclasses | 409 | `DUPLICATE_APPLICATION`, `INVALID_STATUS_TRANSITION`, `CONCURRENT_MODIFICATION`, `CRITERIA_LOCKED`, `EMAIL_ALREADY_REGISTERED` |
| `BusinessRuleViolationException` and subclasses | 422 | `NOT_ELIGIBLE`, `DEADLINE_PASSED`, `PROFILE_NOT_VERIFIED`, `OFFER_EXPIRED`, `DEADLINE_IN_PAST` |
| anything unexpected | 500 | `INTERNAL_ERROR` (generic message; details only in the log, with a correlation id) |

**409 vs 422:** 409 means the request conflicts with the *current state* of a resource (it already exists, it is in the wrong status, someone changed it). 422 means the request is well-formed but breaks a *business rule* about the caller or the timing.

Exceptions are **unchecked** on purpose: a service caller cannot recover from “not eligible” locally, so forcing `throws` clauses through every layer would add noise. Checked exceptions appear only where a caller can act, for example `IOException` inside `CsvExporter`, which is handled there.

## 8. Security model

Session-based authentication with Spring Security, BCrypt hashes, CSRF enabled. See [ADR-0003](adr/0003-session-based-authentication.md).

| Area | STUDENT | RECRUITER (active) | ADMIN |
|---|---|---|---|
| Own profile | read, edit (academic fields locked once verified) | read, edit | read |
| Students | — | applicants to own jobs only | all; verify; edit academic fields |
| Recruiter approval | — | — | yes |
| Jobs | browse `OPEN` | CRUD own company's jobs | read all |
| Applications | own: apply, withdraw, view | own jobs: view, change status | read all |
| Interviews / offers | view own; accept/decline offer | own jobs: schedule, evaluate, issue | read all |
| Reports | own history only | — | all |

Ownership checks (for example “this application belongs to one of my jobs”) live in services, not only in URL rules, and are covered by tests.

## 9. API outline

Base path `/api`. List endpoints accept `page`, `size` (default 20, max 100) and `sort`. State changes with business rules are modelled as **command sub-resources** (`POST …/publish`, `POST …/withdraw`) rather than `PATCH status`, because they are actions with rules and side effects, not field edits.

| Method | Path | Role | Story |
|---|---|---|---|
| POST | `/auth/register/student` | public | US-01 |
| POST | `/auth/register/recruiter` | public | US-02 |
| POST | `/auth/login` · `/auth/logout` | public · any | US-03 |
| GET | `/me` | any | FR-AUTH-08 |
| GET · PUT | `/students/me` · `/students/me/skills` | STUDENT | US-06 |
| GET | `/admin/recruiters?status=PENDING_APPROVAL` | ADMIN | US-05 |
| POST | `/admin/recruiters/{id}/approve` · `/reject` | ADMIN | US-05 |
| GET | `/admin/students?department=&graduationYear=&verification=` | ADMIN | FR-STU-05 |
| POST | `/admin/students/{id}/verify` | ADMIN | US-07 |
| PATCH | `/admin/students/{id}/academic` | ADMIN | US-07 |
| GET · PUT | `/companies/mine` | RECRUITER | FR-COMP-03 |
| POST | `/jobs` | RECRUITER | US-08 |
| PUT | `/jobs/{id}` | RECRUITER | US-08, US-10 |
| POST | `/jobs/{id}/publish` · `/jobs/{id}/close` | RECRUITER | US-09 |
| GET | `/jobs?status=OPEN&withEligibility=true` | any | US-11, US-13 |
| GET | `/jobs/{id}` · `/jobs/{id}/eligibility` | any · STUDENT | US-12 |
| POST | `/jobs/{jobId}/applications` | STUDENT | US-15 |
| GET | `/applications/mine` | STUDENT | US-18 |
| POST | `/applications/{id}/withdraw` | STUDENT | US-16 |
| GET | `/jobs/{jobId}/applications?status=` | RECRUITER | FR-APP-08 |
| POST | `/applications/{id}/status` `{target, remark, version}` | RECRUITER | US-17 |
| GET | `/applications/{id}/history` | owner, recruiter, admin | US-18 |
| POST | `/applications/{id}/interviews` | RECRUITER | US-19 |
| PUT | `/interviews/{id}/result` | RECRUITER | US-19 |
| POST | `/applications/{id}/offer` | RECRUITER | US-20 |
| POST | `/offers/{id}/accept` · `/offers/{id}/decline` | STUDENT (recruiter may decline after expiry) | US-20 |
| GET | `/reports/summary` · `/reports/companies` · `/reports/departments` | ADMIN | US-21 |
| GET | `/reports/students/{id}/history` | ADMIN, the student | US-21 |
| GET | any report with `Accept: text/csv` | ADMIN | US-22 |
| GET | `/notifications/mine` · POST `/notifications/{id}/read` | any | US-23 |

The full request and response schemas are produced by springdoc-openapi from code from Milestone 4 onward, so the docs cannot drift from the implementation.

## 10. Configuration, logging, time

- `application.yml` holds defaults; `application-dev.yml` and `application-test.yml` override. Secrets come only from environment variables: `CRMS_DB_URL`, `CRMS_DB_USER`, `CRMS_DB_PASSWORD`.
- SLF4J + Logback. One INFO line per state change: `application.status.changed id=17 from=APPLIED to=UNDER_REVIEW actor=5`. Never log passwords, hashes or session ids.
- A `Clock` bean (UTC). Tests replace it with `Clock.fixed(...)`; nothing calls `LocalDateTime.now()` directly.

## 11. Testing strategy (summary)

| Level | Tools | What it covers | Speed |
|---|---|---|---|
| Unit (domain) | JUnit 5, AssertJ | Each eligibility rule incl. boundaries; every allowed and forbidden transition (parameterised) | ms |
| Unit (service) | JUnit 5, Mockito | Workflow rules with mocked repositories: duplicate, deadline, unverified, ownership | ms |
| Repository | `@DataJpaTest` + Testcontainers MySQL (H2 fallback) | Constraints really fire; custom queries; report SQL vs expected values | seconds |
| Web slice | `@WebMvcTest` + MockMvc + `spring-security-test` | Status codes, validation errors, Problem Details shape, role rules | seconds |
| End to end | `@SpringBootTest` | The apply → review → interview → offer path once, through HTTP | seconds |

Every acceptance criterion in `03-user-stories.md` maps to at least one test. Test names follow `methodOrBehaviour_condition_expectedResult`, e.g. `apply_whenDeadlinePassed_throwsDeadlinePassed`.
