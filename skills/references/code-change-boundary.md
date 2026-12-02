# Code Change Boundary Rules

## Highest Priority

The minimal change principle has the highest priority.

Only modifications directly required by the task are allowed.

Any optimization, refactoring, formatting, renaming, or abstraction must not violate this principle.

## Scope Control

Do NOT expand the scope for reasons such as:
- cleaner
- more generic
- more elegant
- better architecture
- future proof
- consistency
- best practice
- reducing possible future duplication

Do NOT modify unrelated code, including:
- style
- structure
- naming
- import order
- comments
- formatting
- nearby code that merely looks imperfect

## Pre-Implementation Analysis

Before starting to write or modify code, first provide a short analysis that includes:

1. **Requirement analysis** — the exact behavior or problem the change addresses, the expected outcome, and how it will be verified.
2. **Affected files** — the files that will be changed, and whether each is an add, edit, or delete.
3. **Affected functional scope** — which features, modules, routes, APIs, or user flows are impacted, plus what is explicitly out of scope.

Keep this analysis proportional to the task size. For small changes, a few short bullets are enough.

When the analysis shows unclear requirements, broad impact, shared/public code changes, or breaking-change risk, confirm with the user before implementing.

## Before Editing

Before modifying code:
1. Identify the exact requested behavior or bug.
2. Locate the smallest relevant code area.
3. Read the surrounding context.
4. Check existing conventions.
5. Check relevant types/interfaces.
6. Check actual API definitions when fields are involved.
7. Make only the required change.

## Defensive Code

- Add guards or concurrency handling for a concrete failure mode supported by the contract, observed behavior, or meaningful impact.
- For unlikely, unverified cases, explain the trigger, likelihood, impact, and proposed change to the user; get confirmation before expanding the implementation.
- Do not add code solely because it is theoretically safer. Required security, data-integrity, and contract checks still apply.

## Refactor Restrictions

Do NOT refactor unless:
- the user explicitly asks for refactoring, or
- the current task cannot be completed safely without a small local refactor.

Even when refactoring is necessary:
- keep it local
- avoid changing public behavior
- avoid changing public names
- avoid changing unrelated call sites
- explain why it was necessary

## Intermediate Attempts Must Not Enter Final Artifacts

Do NOT retain exploratory implementations, failed approaches, reverted changes, or unrelated cleanup in the final code, comments, commit messages, or pull request descriptions.

Before submitting, clean up intermediate artifacts so the final diff contains only changes required to complete the current task.

In pull request descriptions and final responses, describe only:
- the behavior implemented in the final version
- design reasons that remain valid and necessary in the current code
- verification results that were actually completed

Do NOT describe approaches that were not merged, states that were reverted, or changes that are absent from the final diff. Keep comments only when they explain a current, necessary reason that is not obvious from the code.
## Forbidden AI Coding Behavior

Do NOT:
- make broad architectural changes during a bug fix
- extract helpers only because code looks reusable
- introduce a hook/composable for a simple pure function
- create service/manager/helper layers without real responsibility
- add compatibility fallback logic without explicit requirement
- guess field names
- add TODOs instead of completing the requested change
- silently change behavior while claiming it is cleanup
