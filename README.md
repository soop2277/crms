# Campus Recruitment Management System (CRMS)

A web-based placement management application for students, recruiters and placement officers: student profiles, job postings with eligibility criteria, an explainable eligibility engine, a controlled application lifecycle with audit history, interviews, offers and placement reports.

> **Status: Milestone 1 (requirements and design).** No application code yet. Features below are *planned*; this section will only list a feature as done once it is implemented and tested.

## Why this project

Built as a learning project to practise Core Java, OOP, design patterns, SQL, Spring Boot and testing across a full software development life cycle: requirements → design → implementation → testing → debugging → documentation.

## Planned features

- Registration and session login for three roles: student, recruiter (admin-approved), placement officer
- Student profiles with admin-verified academic data
- Job postings with eligibility criteria and interview rounds
- Eligibility engine that lists **every** failed rule with a reason
- Applications protected against duplicates, late and ineligible submissions
- Application lifecycle as a validated state machine with full status history
- Interviews, offers, and placement reports (company-wise, department-wise) with CSV export

## Tech stack (planned)

Java 21 · Spring Boot (Web, Data JPA, Security, Validation) · MySQL 8 · Flyway · JUnit 5 · Mockito · AssertJ · MockMvc · Maven · GitHub Actions. Reasons: [ADR-0001](docs/adr/0001-technology-stack.md).

## Documentation

| Document | Contents |
|---|---|
| [01 Project overview](docs/01-project-overview.md) | Problem, goals, scope, roles, glossary |
| [02 Requirements](docs/02-requirements.md) | Business, functional and non-functional requirements |
| [03 User stories](docs/03-user-stories.md) | 23 stories with Given/When/Then acceptance criteria |
| [04 Backlog and sprint plan](docs/04-backlog-and-sprint-plan.md) | Estimates, priorities, sprints, Definition of Done |
| [05 System design](docs/05-system-design.md) | Architecture, domain model, lifecycle, transactions, errors, API outline |
| [ADRs](docs/adr/README.md) | Architecture decisions and alternatives |
| [Code review checklist](docs/code-review-checklist.md) | What every pull request is checked against |

## Getting started

*Build and run instructions arrive in Milestone 4.* Prerequisites will be: JDK 21, Maven 3.9+, MySQL 8, and the environment variables `CRMS_DB_URL`, `CRMS_DB_USER`, `CRMS_DB_PASSWORD`.

## Development workflow

- `main` is always releasable. Work happens on short-lived branches: `feature/US-15-apply-for-job`, `fix/BUG-03-cgpa-boundary`, `docs/milestone-1`.
- Commits follow [Conventional Commits](https://www.conventionalcommits.org/): `feat(application): reject duplicate applications (US-15)`.
- Every change is merged through a pull request using the [PR template](.github/pull_request_template.md) and the [review checklist](docs/code-review-checklist.md).
- Issues use the *User story* and *Bug report* templates and are tracked on a GitHub Projects board.

## Author

Solo student project. Practices such as backlog, sprints and pull-request reviews are followed as engineering discipline; they do not represent team or industry experience.
