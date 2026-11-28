# ADR-0006 · Application lifecycle as an enum transition table

**Status:** Accepted · **Date:** 2026-11-28

## Context
Application status must only change along defined paths (FR-APP-04), by the right actor (FR-APP-05), with history (FR-APP-06). An `OFFERED` state needs an exit when the student says no, so `OFFER_DECLINED` was added to the brief's list.

## Decision
- `ApplicationStatus` enum holds a `private static final Map<ApplicationStatus, Set<ApplicationStatus>>` (an `EnumMap` of `EnumSet`s) and exposes `canTransitionTo(target)` and `isTerminal()`.
- `StatusTransitionPolicy` decides which actor may perform which move.
- `JobApplication` has **no** `setStatus`; `transitionTo(...)` checks the enum and throws `InvalidStatusTransitionException`.
- `ApplicationLifecycleService` performs the change, appends history and publishes an event inside one transaction.

## Alternatives considered
| Option | Why not |
|---|---|
| **State pattern** (one class per state with `next()` methods) | Worth it when each state has different *behaviour*. Here states differ only in allowed next states, so 10 classes would hold what one table says more clearly. |
| `switch` statements in the service | Rules scatter across methods and get duplicated. |
| Spring Statemachine library | Heavy dependency and configuration for a 10-state table. |
| Free-form status updates validated in the controller | Breaks the layering and lets other callers bypass the rule. |

## Consequences
- The full set of legal moves is visible in one place and testable exhaustively with a parameterised test over every `(from, to)` pair: 10 × 10 = 100 cases.
- Adding a state is a one-line table change plus tests.

## Defending it in an interview
- *“How do you stop an illegal status change?”* Three layers: no setter (encapsulation), the enum table (the rule), and the policy (who). And the service wraps it with history in a transaction.
- *“Why not the State pattern?”* Explain behaviour vs data: I would switch if states began to carry their own behaviour.
