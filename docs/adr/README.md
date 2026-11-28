# Architecture Decision Records

An ADR records one significant decision: the context, what was decided, the alternatives, and the consequences. ADRs are never edited after acceptance; a changed decision gets a new ADR that supersedes the old one.

| ADR | Decision | Status |
|---|---|---|
| [0001](0001-technology-stack.md) | Java 21, Spring Boot, MySQL, Maven; no Lombok or MapStruct | Accepted |
| [0002](0002-composition-for-user-profiles.md) | Account *has a* profile (composition), not `Student extends User` | Accepted |
| [0003](0003-session-based-authentication.md) | Server-side sessions with Spring Security, not JWT | Accepted |
| [0004](0004-backend-first-frontend-optional.md) | Complete the backend first; UI optional | Accepted |
| [0005](0005-package-by-feature-layered-monolith.md) | Layered modular monolith, packages by feature | Accepted |
| [0006](0006-application-lifecycle-as-enum-state-machine.md) | Lifecycle as an enum transition table, not the State pattern | Accepted |
| [0007](0007-flyway-jpa-and-jdbctemplate.md) | Flyway owns the schema; JPA for writes, JdbcTemplate for reports | Accepted |

Template: Context → Decision → Alternatives considered → Consequences → Defending it in an interview.
