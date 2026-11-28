# ADR-0005 · Layered modular monolith, packages by feature

**Status:** Accepted · **Date:** 2026-11-28

## Context
The application has about ten functional areas. Controllers must not contain business logic and repositories must not contain workflow logic.

## Decision
One deployable Spring Boot application. Inside, **top-level packages by feature** (`job`, `application`, `eligibility`, ...), and **layers inside each feature** (controller, service, repository, dto). The rule-heavy code (eligibility rules, status transition table) is a **domain core with no framework imports**. Entities carry JPA annotations (Jakarta Persistence metadata) but no Spring code.

## Alternatives considered
| Option | Why not |
|---|---|
| Package by layer (`controllers/`, `services/`, `repositories/`) | Every feature change touches four distant folders; nothing stops any class calling any other; package-private visibility becomes useless. |
| Microservices | Network calls, distributed transactions and deployment overhead with no requirement that needs independent scaling. |
| Full hexagonal (separate domain model and JPA entities with mappers) | Doubles the model classes. A good idea for large systems, too much ceremony here. The pure domain core gives most of the testability benefit. |
| Multi-module Maven build | Adds build complexity before it pays off. Can be introduced later if boundaries harden. |

## Consequences
- A feature is reviewed and understood in one folder.
- Cross-feature calls go through another feature's public service, never its repository.
- The domain core is tested in milliseconds without Spring.

## Defending it in an interview
- *“Why a monolith?”* One team (me), one database, one deployment. A well-structured monolith is the right default; the feature packages are the seams I would cut along if a service ever needed to be split out.
