# Testing Rules

## When Editing Tests

- Do not add meaningless tests for thin wrappers.
- Do not duplicate tests with identical inputs, outputs, and assertions.
- Do not test mocks instead of real logic.
- Do not test implementation details when behavior can be tested.
- Do not add tests only for coverage numbers.

## Valuable Tests Should Cover

- normal path
- boundary values
- empty values
- invalid values
- permission differences
- state transitions
- error handling
- data transformation
- business rules
- regression cases

## Test Scope

- Keep test changes limited to the behavior affected by the task.
- Reuse existing test helpers and fixtures when appropriate.
- Do not introduce complex test helpers that are harder to understand than the tested logic.
