# ADR-0002 · Composition for user accounts and role profiles

**Status:** Accepted · **Date:** 2026-11-28

## Context
CRMS has three roles. Students and recruiters carry very different data (CGPA and backlogs vs company and designation); admins carry almost none. All three need a login identity. The tempting model is `abstract class User` with `Student`, `Recruiter`, `Admin` subclasses.

## Decision
`AppUser` is the **account**: email, password hash, role, account status. It **has** at most one profile: `Student` or `Recruiter` (one-to-one, owned by the account, created and deleted with it). Admins have no profile.

## Alternatives considered
| Option | Why not |
|---|---|
| `Student extends User` (Java inheritance + JPA `JOINED` or `SINGLE_TABLE`) | Mixes two reasons to change (authentication vs placement data). Role becomes fixed by Java type; a role change means deleting and recreating an object. `SINGLE_TABLE` forces nullable columns for every subtype; `JOINED` adds a join to every query and is a frequent source of confusing JPA bugs. |
| One `User` table with every field | Many nullable columns; no way for the database to enforce “students must have a CGPA”. |

## Where inheritance *is* used instead
Only for genuine IS-A relationships with shared behaviour: the exception hierarchy (`DuplicateApplicationException` **is a** `ConflictException`), `NotificationSender` subclasses (template method), and `BaseEntity` for id and timestamps.

## Consequences
- Security code deals only with `AppUser`; placement code deals only with `Student`/`Recruiter`. Single Responsibility.
- Loading a student's account and profile is one join on a unique foreign key.
- Each profile table can declare `NOT NULL` and `CHECK` constraints for its own fields.

## Defending it in an interview
- *“Why didn't Student extend User?”* A student *has* an account; being a student is a role in this system, not what the object fundamentally is. Composition keeps auth and domain data separate and lets the DB enforce each profile's constraints. “Favour composition over inheritance” applies because there is no shared *behaviour* to inherit, only a link.
- *“Where did you use inheritance then?”* Name the three places above and why each is a true IS-A.
