# 03 · User stories and acceptance criteria

> Format: *As a ⟨role⟩, I want ⟨capability⟩ so that ⟨benefit⟩.* Acceptance criteria in **Given / When / Then**.
> Points use the Fibonacci scale (1, 2, 3, 5, 8) and estimate relative effort, not hours. See `04-backlog-and-sprint-plan.md`.
> Each story lists the requirement IDs it satisfies. Acceptance criteria become test cases: one scenario → at least one test.

---

## Epic E1 · Accounts and access

### US-01 · Student registration — 3 pts · FR-AUTH-01, FR-AUTH-06, FR-STU-02
As a **student**, I want to register with my academic details so that I can take part in the placement drive.

- **Given** no account exists for `asha@college.edu`
  **When** I register with valid details
  **Then** an account with role `STUDENT` and an `UNVERIFIED` profile is created, the password is stored as a BCrypt hash, and the response is `201 Created` without any password field.
- **Given** an account already exists for that email
  **When** I register again with the same email
  **Then** the response is `409 Conflict` with code `EMAIL_ALREADY_REGISTERED`.
- **Given** I enter CGPA `10.5`
  **When** I submit
  **Then** the response is `400 Bad Request` and names the `cgpa` field.

### US-02 · Recruiter registration with approval — 5 pts · FR-AUTH-02, FR-AUTH-03, FR-COMP-02
As a **recruiter**, I want to register myself and my company so that I can post jobs once the placement office trusts me.

- **Given** a company named “Acme Tech” does not exist
  **When** I register as a recruiter for “Acme Tech”
  **Then** the company and my account are created, and my account status is `PENDING_APPROVAL`.
- **Given** my account is `PENDING_APPROVAL`
  **When** I try to log in
  **Then** login fails with `403` and code `ACCOUNT_PENDING_APPROVAL`.
- **Given** an admin approves my account
  **When** I log in
  **Then** login succeeds.

### US-03 · Login and logout — 3 pts · FR-AUTH-05
As **any user**, I want to log in and log out so that my data is only reachable while I am signed in.

- **Given** valid credentials **When** I log in **Then** I get `200` and a session cookie.
- **Given** a wrong password **When** I log in **Then** I get `401` and the message does not say whether the email exists.
- **Given** I am logged in **When** I log out **Then** my session is invalidated and the next request with the old cookie gets `401`.

### US-04 · Role-based access — 3 pts · FR-AUTH-07
As the **placement office**, I want each role limited to its own actions so that nobody can change data they are not responsible for.

- **Given** I am a `STUDENT` **When** I call any `/api/admin/**` endpoint **Then** I get `403`.
- **Given** I am a recruiter at Acme **When** I try to change an application for a job owned by another company **Then** I get `403` (or `404` so other companies' ids are not revealed).
- **Given** I am not logged in **When** I call any endpoint other than register, login and public health **Then** I get `401`.

### US-05 · Admin approves recruiters — 2 pts · FR-AUTH-03
As an **admin**, I want to see and approve pending recruiters so that only genuine companies post jobs.

- **Given** two recruiters are pending **When** I list pending recruiters **Then** I see both, paginated.
- **Given** a pending recruiter **When** I approve them **Then** their status becomes `ACTIVE` and they receive a notification.

---

## Epic E2 · Student profile

### US-06 · Maintain my profile — 3 pts · FR-STU-01, FR-STU-04
As a **student**, I want to keep my skills and resume details up to date so that recruiters see an accurate picture of me.

- **Given** my profile **When** I add skills “Java” and “java ” **Then** only one skill “Java” is stored (normalised, case-insensitive).
- **Given** my profile is `VERIFIED` **When** I change my resume link **Then** the change is saved.

### US-07 · Admin verifies academic data — 3 pts · FR-STU-03
As an **admin**, I want to verify a student's academic data so that eligibility decisions use trusted numbers.

- **Given** an `UNVERIFIED` student **When** I verify them **Then** the status becomes `VERIFIED` and is recorded with my user id and time.
- **Given** a `VERIFIED` student **When** the student tries to change their CGPA **Then** the response is `403` with code `ACADEMIC_DATA_LOCKED`.
- **Given** a `VERIFIED` student **When** I (admin) correct their CGPA **Then** the change is saved.

---

## Epic E3 · Jobs

### US-08 · Create a job posting — 5 pts · FR-JOB-01, FR-JOB-02, FR-JOB-05
As a **recruiter**, I want to create a job with eligibility criteria and interview rounds so that only suitable students apply.

- **Given** valid details **When** I create a job **Then** it is saved as `DRAFT` with its criteria, required skills and ordered rounds.
- **Given** two rounds with the same round number **When** I save **Then** the response is `400` with code `DUPLICATE_ROUND_NUMBER`.
- **Given** minimum CGPA `11` **When** I save **Then** the response is `400` naming `minCgpa`.

### US-09 · Publish and close a job — 2 pts · FR-JOB-03
As a **recruiter**, I want to publish and later close a job so that students can apply only during the window.

- **Given** a `DRAFT` job with a deadline tomorrow **When** I publish **Then** it becomes `OPEN`.
- **Given** a `DRAFT` job with a deadline in the past **When** I publish **Then** the response is `422` with code `DEADLINE_IN_PAST`.
- **Given** an `OPEN` job **When** I close it **Then** it becomes `CLOSED` and no new applications are accepted.

### US-10 · Lock criteria after applications — 2 pts · FR-JOB-04
As a **student**, I want criteria to stay fixed once people have applied so that the rules are not changed after the fact.

- **Given** a job with one application **When** the recruiter edits its minimum CGPA **Then** the response is `409` with code `CRITERIA_LOCKED`.

### US-11 · Browse open jobs — 3 pts · FR-JOB-06
As a **student**, I want to browse open jobs sorted by deadline or package so that I can plan my applications.

- **Given** 45 open jobs **When** I request page 0 with size 20 sorted by `deadline,asc` **Then** I get 20 jobs, the earliest deadline first, and the total count 45.
- **Given** I request size 500 **Then** at most 100 items are returned.

---

## Epic E4 · Eligibility

### US-12 · Check my eligibility for a job — 5 pts · FR-ELIG-01..03
As a **student**, I want to see whether I am eligible for a job and why not so that I can decide where to apply.

- **Given** a job requires CGPA ≥ 7.50 and my CGPA is exactly 7.50 **When** I check **Then** the CGPA rule passes (boundary is inclusive).
- **Given** my CGPA is 7.20 and I have 2 active backlogs, and the job allows 0 **When** I check **Then** I am ineligible and **both** reasons are listed:
  “CGPA 7.20 is below the required 7.50” and “2 active backlogs; at most 0 allowed”.
- **Given** the job allows departments CSE and IT and I am in ECE **When** I check **Then** the reason names my department and the allowed list.
- **Given** the job lists no departments **When** I check **Then** the department rule passes for every department.

### US-13 · See all jobs with eligibility — 3 pts · FR-ELIG-04
As a **student**, I want the job list to show my eligibility for each job so that I do not waste time on jobs I cannot apply for.

- **Given** 3 open jobs, of which I meet the criteria for 2 **When** I list jobs with `eligibility=true` **Then** each item carries `eligible` and `reasons`, and 2 are eligible.

### US-14 · Notify eligible students when a job opens — 5 pts · FR-ELIG-05, FR-NOT-01
As a **student**, I want to be told when a job I qualify for is published so that I do not miss it.

- **Given** 200 verified students of the job's graduation year, 60 of them eligible **When** the recruiter publishes the job **Then** exactly 60 notifications are created, one per eligible student.
- **Given** eligibility evaluation throws for one student **When** the batch runs **Then** the other students are still evaluated and the failure is logged with the student id.

---

## Epic E5 · Applications and lifecycle

### US-15 · Apply for a job — 5 pts · FR-APP-01..03, FR-APP-06
As a **student**, I want to apply for an eligible job so that I am considered for it.

- **Given** I am verified and eligible and the job is open **When** I apply **Then** an application with status `APPLIED` and one history row (`null → APPLIED`) are saved together, and I get `201`.
- **Given** I already applied **When** I apply again **Then** I get `409` with code `DUPLICATE_APPLICATION`, and there is still exactly one application.
- **Given** two apply requests for the same job arrive at the same time **When** both are processed **Then** exactly one succeeds and the other gets `409`.
- **Given** the deadline passed one minute ago **When** I apply **Then** I get `422` with code `DEADLINE_PASSED`.
- **Given** I am ineligible **When** I apply **Then** I get `422` with code `NOT_ELIGIBLE` and the reasons.
- **Given** my profile is `UNVERIFIED` **When** I apply **Then** I get `422` with code `PROFILE_NOT_VERIFIED`.

### US-16 · Withdraw an application — 2 pts · FR-APP-07
As a **student**, I want to withdraw an application so that I can step out of a process I no longer want.

- **Given** my application is `SHORTLISTED` **When** I withdraw **Then** it becomes `WITHDRAWN` and the history records me as the actor.
- **Given** my application is `OFFERED` **When** I withdraw **Then** I get `409` with code `INVALID_STATUS_TRANSITION` (I must decline the offer instead).
- **Given** I withdrew **When** I apply to the same job again **Then** I get `409` with code `DUPLICATE_APPLICATION`.

### US-17 · Move applicants through the pipeline — 5 pts · FR-APP-04, FR-APP-05, FR-APP-09
As a **recruiter**, I want to move applications through review, shortlist and interview so that the pipeline reflects reality.

- **Given** an application in `APPLIED` **When** I move it to `UNDER_REVIEW` **Then** the change and a history row are saved, and the student is notified after commit.
- **Given** an application in `APPLIED` **When** I move it straight to `SELECTED` **Then** I get `409` with code `INVALID_STATUS_TRANSITION`, naming the allowed next states.
- **Given** an application in `UNDER_REVIEW` **When** I (a recruiter) try to set `WITHDRAWN` **Then** I get `403` (only the student can withdraw).
- **Given** two recruiters load the same application and both change it **When** the second one saves **Then** they get `409` with code `CONCURRENT_MODIFICATION`, and the first change is kept.

### US-18 · Track my applications — 2 pts · FR-APP-08
As a **student**, I want to see my applications and their history so that I always know where I stand.

- **Given** I have 3 applications **When** I list them **Then** I see each with company, job title, current status and the full ordered history.

---

## Epic E6 · Interviews and offers

### US-19 · Schedule and evaluate interviews — 5 pts · FR-INT-01..03
As a **recruiter**, I want to schedule interviews per round and record results so that selection decisions are documented.

- **Given** an application in `INTERVIEW` **When** I schedule round 1 **Then** the interview is saved with status `SCHEDULED`.
- **Given** an application in `SHORTLISTED` **When** I schedule an interview **Then** I get `409` with code `APPLICATION_NOT_IN_INTERVIEW`.
- **Given** round 1 already has a result for this application **When** I record another result for round 1 **Then** I get `409` with code `ROUND_ALREADY_EVALUATED`.

### US-20 · Issue and respond to offers — 5 pts · FR-OFF-01, FR-OFF-02
As a **recruiter**, I want to issue an offer to a selected candidate, and as a **student**, I want to accept or decline it.

- **Given** a `SELECTED` application **When** the recruiter issues an offer of 6.50 LPA **Then** an offer is saved and the application becomes `OFFERED`, in one transaction.
- **Given** an `OFFERED` application **When** the student accepts before the response deadline **Then** the application becomes `OFFER_ACCEPTED` and the student counts as placed.
- **Given** the response deadline has passed **When** the student accepts **Then** they get `422` with code `OFFER_EXPIRED`.

---

## Epic E7 · Reports and notifications

### US-21 · Placement reports — 5 pts · FR-REP-01..04, FR-REP-06
As a **placement officer**, I want company-wise and department-wise statistics so that I can report on the season without spreadsheets.

- **Given** the sample data set in `src/main/resources/db/sample` **When** I request the department report **Then** every number equals the hand-calculated value in `docs/report-expected-values.md`.
- **Given** a job advertised at 12 LPA whose only accepted offer was 9 LPA **When** I request the average package **Then** 9 is used, not 12.
- **Given** a department with no placed students **When** I request the report **Then** that department appears with 0 placed and 0% (no division-by-zero error), and average package is empty rather than 0.

### US-22 · Export a report as CSV — 2 pts · FR-REP-05
As a **placement officer**, I want to download reports as CSV so that I can share them with college management.

- **Given** the company report **When** I export it **Then** I get `text/csv` with a header row, one row per company, and values containing commas are quoted.

### US-23 · In-app notifications — 3 pts · FR-NOT-01..03
As a **student**, I want notifications about my applications so that I react quickly.

- **Given** my application changes status **When** the transaction commits **Then** I have one unread notification describing the change.
- **Given** the status change fails and rolls back **Then** no notification exists.
- **Given** 3 unread notifications **When** I mark one read **Then** the unread count is 2.

---

**Total: 23 stories, 81 points.**
