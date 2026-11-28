# ADR-0001 · Technology stack

**Status:** Accepted · **Date:** 2026-11-28

## Context
The target JD names **no** language, framework or database. The stack is therefore my choice, and it must (a) be mainstream for enterprise business applications, (b) let me show Core Java and OOP rather than hide them, and (c) be finishable by one student in about 12 weeks.

## Decision
- **Java 21 (LTS)**: records for DTOs and value objects, pattern-matching `switch`, sealed types where useful.
- **Spring Boot** (version pinned in `pom.xml` at Milestone 4): Web, Data JPA, Security, Validation.
- **MySQL 8**, **Maven**, **JUnit 5 + Mockito + AssertJ + MockMvc**, **GitHub Actions** CI, **springdoc-openapi**.
- **No Lombok, no MapStruct.** Constructors, `equals/hashCode`, builders and DTO mappers are written by hand.

## Alternatives considered
- **Java 17:** also LTS and fully supported; 21 chosen for records + pattern matching maturity and virtual threads availability. Either is defensible.
- **Plain Java + Servlets/JDBC only:** maximally “raw”, but then I would spend weeks rebuilding what every enterprise team uses. Instead, Milestones 2–3 do it raw first, then Spring replaces the plumbing.
- **Lombok:** saves typing, but hides exactly the code an interviewer asks about (“show me your `equals`”).

## Consequences
- More hand-written code; in return every line is explainable.
- Spring's DI, transactions and security are learned *after* seeing the plain-Java version, so I can say what the framework does for me.

## Defending it in an interview
- *“Does H&R Block use Spring?”* I don't know and the JD does not say. I chose a mainstream enterprise stack and focused on fundamentals that transfer to any stack.
- *“Why no Lombok?”* So I could show and explain `equals/hashCode`, immutability and builders myself; I would happily use it on a team that does.
