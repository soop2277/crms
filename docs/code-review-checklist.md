# Code review checklist

Used on every pull request, including self-review. Tick what applies; leave a comment on anything that does not pass.

## Correctness
- [ ] Each acceptance criterion of the linked story is implemented and has a test.
- [ ] Edge cases handled: nulls, empty lists, boundaries (`>=` vs `>`), deadlines exactly at "now".
- [ ] Multi-step writes are inside one `@Transactional` service method.
- [ ] Database constraints back the code-level checks (unique, not null, check).

## Design
- [ ] Controller only maps HTTP ↔ service call; no business rules, no repositories.
- [ ] Business rule lives in exactly one place (eligibility only in the eligibility package; transitions only in `ApplicationStatus` / policy).
- [ ] New class has one clear responsibility; no "manager" or "util" grab-bags.
- [ ] Dependencies are injected through the constructor and are `final`.
- [ ] Inheritance only for genuine IS-A; otherwise composition.
- [ ] No pattern added "just because"; the PR says what problem it solves.

## Code quality
- [ ] Names say what things are (`activeBacklogs`, not `ab`).
- [ ] No duplicated logic; no commented-out code; no `System.out`.
- [ ] Money and CGPA use `BigDecimal`, time uses `java.time` with the injected `Clock`.
- [ ] Collections returned from getters are unmodifiable.
- [ ] `equals` and `hashCode` overridden together, or neither.

## Errors and logging
- [ ] Failures throw a specific `CrmsException` subclass with a stable error code.
- [ ] No exception is swallowed; nothing catches `Exception` without rethrowing or logging.
- [ ] Logs carry ids, never passwords, hashes, session ids or full personal records.

## Security
- [ ] Endpoint has an explicit role rule; ownership is checked in the service.
- [ ] Input validated with Bean Validation on the request DTO.
- [ ] No secret in code, config or test data.

## Tests
- [ ] Positive, negative and edge cases present.
- [ ] Tests are independent (no shared mutable state, no order dependence) and do not sleep.
- [ ] Test names describe behaviour: `method_condition_expectedResult`.
- [ ] `mvn verify` passes in CI.

## How to give review comments
- Comment on the code, not the author; explain *why* and suggest an alternative.
- Label each comment: **must-fix** (bug, broken rule), **should** (design, readability), **nit** (style, optional).
- Approve only when every must-fix is resolved.
