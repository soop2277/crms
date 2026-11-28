# 01 · Project overview

> Status: Milestone 1 draft · Owner: project author (solo student project)

## 1. Problem statement

Campus placement drives involve three groups that today often coordinate through spreadsheets, email threads and notice boards:

- **Students** do not know which jobs they qualify for until they apply and are filtered out later.
- **Recruiters** receive applications from students who do not meet their criteria and track interview rounds by hand.
- **Placement officers** rebuild statistics (who is placed, at what package, from which department) manually at the end of every season.

The result is wasted effort, inconsistent eligibility decisions, lost status updates, and reports that disagree with each other.

## 2. Product vision

CRMS is a web-based business application with a REST API that runs one placement season end to end: student profiles, company and job postings, **automatic and explainable eligibility checks**, applications with a **controlled status lifecycle**, interview rounds, offers, and placement reports computed from the same data.

## 3. Goals

| ID | Goal | How we will know |
|---|---|---|
| G1 | A student sees, for every open job, whether they are eligible and exactly why not | Eligibility endpoint returns a reason for every failed rule |
| G2 | Ineligible, late and duplicate applications are impossible | Service rules **and** database constraints reject them; tests prove both |
| G3 | Every application status change is valid, authorised and auditable | State machine + status history table; transition tests |
| G4 | Placement reports are computed, never typed in | Report SQL checked against hand-calculated sample data |
| G5 | The codebase is maintainable and tested | Layered design, CI runs `mvn verify` on every push |

## 4. Scope

**In scope (essential):** user registration and login for three roles, student profiles, company and recruiter management, job postings with eligibility criteria, eligibility engine, applications and lifecycle, interview rounds and results, offers, reports with CSV export, in-app notifications.

**Out of scope for the first release (optional, backlog only):** React frontend, real email delivery (SMTP), resume file upload, JWT authentication, desktop client, multi-college support, payment or document signing.

## 5. Stakeholders and roles

| Role | Who | Main goals |
|---|---|---|
| `STUDENT` | Final-year student | Maintain profile, find eligible jobs, apply, track progress, respond to offers |
| `RECRUITER` | Company HR or hiring representative | Post jobs with criteria, review applicants, run interview rounds, issue offers |
| `ADMIN` | Placement officer | Approve recruiters, verify student academic data, manage departments and skills, view reports |

## 6. Glossary

| Term | Meaning in CRMS |
|---|---|
| **Eligibility** | Whether a student's academic profile satisfies a job's criteria (CGPA, backlogs, department, graduation year, skills). Pure rule evaluation; no side effects. |
| **Can apply** | Eligibility **plus** process rules: job is `OPEN`, deadline not passed, profile verified, no existing application. |
| **Active backlogs** | Subjects currently not cleared. Different from backlog history. |
| **Backlog history** | Total subjects ever failed, including those since cleared. |
| **Placed student** | A student with at least one offer in status `OFFER_ACCEPTED`. |
| **Package** | Annual compensation stated in LPA (lakhs per annum), stored as a decimal. |
| **Drive / season** | All jobs for one graduation year. |

## 7. Assumptions and constraints

- Single college, single deployment. One placement officer team.
- CGPA is on a 10-point scale. **No percentage-to-CGPA conversion** (formulas differ by university, so any formula would be invented).
- Times are stored in UTC and displayed in IST (Asia/Kolkata).
- Built by one student; "team" practices (backlog, PRs, reviews) are followed as a discipline, not claimed as team work.
