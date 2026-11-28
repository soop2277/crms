# ADR-0003 · Session-based authentication

**Status:** Accepted · **Date:** 2026-11-28

## Context
Requirements need login, **logout**, role-based authorisation and secure password storage (FR-AUTH-05..07). Clients are Postman and possibly a server-rendered UI on the same origin. There is one server instance.

## Decision
Spring Security with **server-side HTTP sessions** (`JSESSIONID` cookie, `HttpOnly`, `SameSite=Lax`), a JSON login endpoint, **BCrypt** password hashing, **CSRF protection enabled** (token in a cookie that the client echoes in a header), method-level `@PreAuthorize` for role rules and service-level checks for ownership.

## Alternatives considered
| Option | Why not (for this project) |
|---|---|
| **JWT** (stateless tokens) | Real logout requires a deny-list, which brings back server state. Common mistakes: storing tokens in `localStorage` (XSS-readable), long expiry, no rotation. Its main benefit, no shared session store across many servers, does not apply to one instance. |
| **HTTP Basic** on every request | No real login/logout; credentials sent on every call. |
| OAuth2 / SSO | No identity provider in scope. |

## Consequences
- Logout simply invalidates the session; the old cookie gets `401` (tested).
- Postman must store the cookie and send the CSRF header; documented in README.
- Scaling to several instances later would need a shared session store (e.g. Spring Session + Redis). Recorded here as a known limit, not built.

## Defending it in an interview
- *“Why not JWT? Everyone uses it.”* JWT fits stateless, multi-service systems. CRMS is one service, needs real logout, and sessions are simpler to get right. I know what I would change if we scaled out.
- *“How are passwords stored?”* BCrypt: salted, slow by design, cost factor configurable; never logged or returned.
