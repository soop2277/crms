## What and why

<!-- One or two sentences. Link the story or bug: Closes #12 (US-15) -->

## How it was done

<!-- Key classes changed and any design choice a reviewer should know about. New ADR? Link it. -->

## How it was tested

- [ ] Unit tests added or updated
- [ ] Integration / API tests added or updated
- [ ] `mvn verify` passes locally
- [ ] Manually checked in Postman (describe the request if relevant)

## Review checklist

- [ ] I re-read the diff against [docs/code-review-checklist.md](../docs/code-review-checklist.md)
- [ ] No business logic in controllers; no workflow logic in repositories
- [ ] No secrets, passwords or personal data in code, logs or tests
- [ ] Docs updated (README, OpenAPI annotations, requirements) where behaviour changed
