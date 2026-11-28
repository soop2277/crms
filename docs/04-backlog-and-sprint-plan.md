# 04 · Product backlog, estimates and sprint plan

> Solo project run with Agile discipline: a prioritised backlog, 2-week sprints, a Definition of Done, and a short review at the end of each sprint. This is practice, not a claim of team experience.

## 1. How estimates work

- **Story points** (Fibonacci 1, 2, 3, 5, 8) measure *relative* effort, complexity and uncertainty, not hours.
- **Reference story:** US-09 *Publish and close a job* = **2 points** (one state field, two endpoints, a few tests). Every other story is compared to it.
- Anything estimated above 8 is split before it enters a sprint.
- **Velocity** (points actually finished per sprint) is unknown until Sprint 2 ends. Sprints 3 to 6 below are a forecast and will be re-planned using real velocity. Recording planned vs actual is part of the exercise.
- Technical enablers (setup, schema, CI) are tracked as `T-xx` tasks with points too, so the sprint load is honest.

## 2. Prioritisation (MoSCoW)

| Priority | Meaning | Items |
|---|---|---|
| **Must** | Release is not usable without it | All stories except those below |
| **Should** | Important, can slip one sprint | US-14 bulk notify, US-22 CSV export, FR-AUTH-08 password change |
| **Could** | Only if time remains | FR-OFF-03 one-offer policy, minimal Thymeleaf UI |
| **Won't (this release)** | Explicitly deferred | React UI, SMTP email, resume upload, JWT, desktop client |

## 3. Product backlog (ordered)

| Rank | ID | Item | Epic | Points | Priority | Milestone |
|---|---|---|---|---|---|---|
| 1 | T-01 | Requirements, stories, design, ADRs, repo skeleton | — | 3 | Must | M1 |
| 2 | T-02 | Plain-Java domain model (entities as POJOs, value objects, exceptions) | — | 5 | Must | M2 |
| 3 | T-03 | Eligibility engine in plain Java + unit tests | E4 | 5 | Must | M2 |
| 4 | T-04 | Status state machine in plain Java + unit tests | E5 | 3 | Must | M2 |
| 5 | T-05 | In-memory repositories, observer, factory, console demo | — | 3 | Must | M2 |
| 6 | T-06 | MySQL schema as Flyway scripts + sample data + report SQL | — | 5 | Must | M3 |
| 7 | T-07 | Raw JDBC DAO with manual transaction and rollback demo | — | 3 | Must | M3 |
| 8 | T-08 | Spring Boot conversion, config via env vars, CI workflow | — | 5 | Must | M4 |
| 9 | US-01 | Student registration | E1 | 3 | Must | M5 |
| 10 | US-02 | Recruiter registration with approval | E1 | 5 | Must | M5 |
| 11 | US-03 | Login and logout | E1 | 3 | Must | M5 |
| 12 | US-04 | Role-based access | E1 | 3 | Must | M5 |
| 13 | US-05 | Admin approves recruiters | E1 | 2 | Must | M5 |
| 14 | US-06 | Maintain my profile | E2 | 3 | Must | M5 |
| 15 | US-07 | Admin verifies academic data | E2 | 3 | Must | M5 |
| 16 | US-08 | Create a job posting | E3 | 5 | Must | M6 |
| 17 | US-09 | Publish and close a job | E3 | 2 | Must | M6 |
| 18 | US-10 | Lock criteria after applications | E3 | 2 | Must | M6 |
| 19 | US-11 | Browse open jobs | E3 | 3 | Must | M6 |
| 20 | US-12 | Check my eligibility for a job | E4 | 5 | Must | M6 |
| 21 | US-13 | See all jobs with eligibility | E4 | 3 | Must | M6 |
| 22 | US-14 | Notify eligible students when a job opens | E4 | 5 | Should | M6 |
| 23 | US-15 | Apply for a job | E5 | 5 | Must | M7 |
| 24 | US-16 | Withdraw an application | E5 | 2 | Must | M7 |
| 25 | US-17 | Move applicants through the pipeline | E5 | 5 | Must | M7 |
| 26 | US-18 | Track my applications | E5 | 2 | Must | M7 |
| 27 | US-23 | In-app notifications | E7 | 3 | Must | M7 |
| 28 | US-19 | Schedule and evaluate interviews | E6 | 5 | Must | M8 |
| 29 | US-20 | Issue and respond to offers | E6 | 5 | Must | M8 |
| 30 | US-21 | Placement reports | E7 | 5 | Must | M8 |
| 31 | US-22 | Export a report as CSV | E7 | 2 | Should | M8 |
| 32 | T-09 | Debugging exercise: 6 seeded bugs, reports, fixes, regression tests | — | 8 | Must | M9 |
| 33 | T-10 | README, API docs, release notes, resume lines | — | 3 | Must | M10 |
| — | C-01 | One-offer-per-student policy (FR-OFF-03) | E6 | 2 | Could | — |
| — | C-02 | Minimal Thymeleaf UI for the main flows | — | 8 | Could | — |

**Totals:** stories 81 pts · enablers 43 pts · **124 pts** for the Must and Should items.

Why US-12 and US-17 still carry 5 points after T-03 and T-04: the plain-Java logic is done in M2, but the stories also need persistence, REST endpoints, security rules and API tests.

## 4. Sprint plan (2-week sprints, forecast)

| Sprint | Weeks | Goal | Items | Points |
|---|---|---|---|---|
| S1 | 1–2 | Requirements agreed; domain logic works in plain Java | T-01, T-02, T-03, T-04, T-05 | 19 |
| S2 | 3–4 | Database and Spring Boot skeleton running, CI green | T-06, T-07, T-08 | 13 |
| S3 | 5–6 | Users can register, log in and maintain profiles securely | US-01 to US-07 | 22 |
| S4 | 7–8 | Recruiters publish jobs; students see eligibility with reasons | US-08 to US-14 | 25 |
| S5 | 9–10 | Full application lifecycle with notifications; interviews | US-15 to US-18, US-23, US-19 | 22 |
| S6 | 11–12 | Offers, reports, debugging exercise, release | US-20, US-21, US-22, T-09, T-10 | 23 |

**Risk in this plan:** S4 and S6 are the heaviest. If actual velocity after S2 suggests fewer than ~20 points per sprint, the first items to move out are **US-14**, **US-22**, then C-01. The eligibility engine and the lifecycle never move out.

## 5. Definition of Ready (before a story enters a sprint)

- Has acceptance criteria in Given/When/Then.
- Estimated at 8 points or less.
- Dependencies (schema, earlier stories) are done or in the same sprint.

## 6. Definition of Done (before a story is closed)

- Code merged to `main` through a pull request that passed the review checklist.
- Every acceptance criterion has at least one automated test, and `mvn verify` is green in CI.
- Validation and error responses follow the Problem Details format.
- No new compiler warnings; no `System.out` in production code; no secrets committed.
- API change reflected in the OpenAPI docs and the Postman collection.
- Linked GitHub issue closed with a one-line note of what was done.

## 7. Sprint ceremonies (solo version)

| Ceremony | When | What I actually do |
|---|---|---|
| Sprint planning | Day 1 | Pick items from the top of the backlog up to forecast velocity; write the sprint goal in the GitHub milestone description |
| Daily check | Each working day | One line in the sprint issue: done yesterday / doing today / blocked by |
| Sprint review | Last day | Demo the increment to myself through Postman; record what works |
| Retrospective | Last day | Three lines in `docs/retros.md`: keep, stop, try. Record planned vs actual points |
