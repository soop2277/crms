# ADR-0007 · Flyway owns the schema; JPA for writes, JdbcTemplate for reports

**Status:** Accepted · **Date:** 2026-11-28

## Context
The project must show JDBC fundamentals and SQL, *and* use Spring Data JPA. Two persistence styles side by side can confuse responsibilities. The database must enforce integrity (unique, check, foreign keys) independently of the code.

## Decision
- **Flyway** migrations (`V1__init.sql`, `V2__...`) are the only way the schema changes. Hibernate runs with `ddl-auto=validate`, so a mismatch between entities and schema fails at startup.
- **Spring Data JPA** for all writes and for loading entities.
- **JdbcTemplate** with hand-written SQL for **read-only** reports (aggregates, `GROUP BY`, joins), in `ReportJdbcRepository`.
- Milestone 3 first writes the report queries and a transaction demo with **raw JDBC** (`DriverManager`, `PreparedStatement`, `setAutoCommit(false)`, `commit`, `rollback`), so I can show what JdbcTemplate removes.

## Alternatives considered
- **`ddl-auto=update`:** convenient, but the schema becomes whatever Hibernate guesses, with no history and no review.
- **JPQL / Criteria for reports:** possible, but aggregate reports read more clearly as SQL and are easier to verify by running the same SQL in MySQL Workbench.
- **Raw JDBC everywhere:** shows fundamentals but means hand-writing all mapping and connection handling.

## Consequences
- The schema is reviewed SQL with a version history, which is also the documentation for the ER diagram.
- Two persistence styles exist, but with a strict rule: JdbcTemplate never writes.

## Defending it in an interview
- *“Why both JPA and JDBC?”* Each where it is strongest: JPA for object graphs and writes, SQL for set-based reporting. I wrote raw JDBC first to understand what both are built on.
