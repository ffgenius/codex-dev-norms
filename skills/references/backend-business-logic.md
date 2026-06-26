# Backend & Business Logic Rules

## Goal

Keep backend and business logic changes explicit, predictable, and easy to validate.

## Business Logic Placement

- Keep business rules near their real ownership boundary.
- Do not scatter the same rule across controllers, services, jobs, and serializers.
- Do not hide important business decisions inside data mappers or utility helpers.
- Prefer one trusted place for one rule.

## Layer Boundaries

- Keep controllers/routes thin when the project already expects that pattern.
- Do not move business logic into transport-layer code unless the project already does so consistently.
- Do not create extra service/repository layers unless they have real responsibility.
- Keep validation, transformation, persistence, and side effects separated when the codebase already distinguishes them.

## State Changes and Side Effects

- Make state transitions explicit.
- Do not mix unrelated side effects into one function without a clear reason.
- Keep write paths easier to trace than read paths.
- When a function mutates state, make the mutation boundary obvious.

## Data Integrity

- Validate inputs at the correct boundary.
- Do not silently coerce invalid business data unless required by the domain.
- Keep domain invariants visible in code.
- Prefer explicit failure over hidden corruption.

## What Not to Do

Do not:

- duplicate the same business rule across multiple entry points
- bury domain logic inside generic helpers
- add abstraction layers that do not reduce real complexity
- mix permission logic, persistence logic, and formatting logic in one place without need
