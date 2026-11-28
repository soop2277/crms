# ADR-0004 · Backend first, frontend optional

**Status:** Accepted · **Date:** 2026-11-28

## Context
Time is about 12 weeks part-time. The project's purpose is to demonstrate Java, OOP, design, data integrity and testing. A React frontend adds a second language, build, routing, state management, CORS and CSRF handling.

## Decision
Deliver every essential feature as a tested REST API first, exercised through Postman and Swagger UI. A UI is a *Could* item: if built, a few **Thymeleaf** pages inside the same Spring app come first (same session and CSRF setup, no CORS); React is considered only after that.

## Alternatives considered
- **React from the start:** splits effort roughly in half and adds the most integration risk, while demonstrating nothing about the Java side.
- **No UI ever:** acceptable; the JD line “web and desktop-based business applications” is addressed by a web REST application.

## Consequences
- The API is the product; it must be well documented (OpenAPI, Postman collection, README examples).
- No screenshots until a UI exists. The resume will say “REST API”, not “full-stack”.

## Defending it in an interview
- *“Why no frontend?”* I prioritised a correct, tested backend over breadth, which is how I would handle a fixed deadline on a team: ship the core with quality, then extend.
