# Dependency Management Rules

## Core Principle

New dependencies add long-term maintenance cost.

Prefer existing project capabilities unless a new dependency provides clear value.

## Before Adding a Dependency

Check:

1. whether the project already has an equivalent library
2. whether existing platform or standard-library features are enough
3. whether the task really needs the dependency
4. whether the dependency fits the project's stack and patterns

## Allowed Reasons

Adding a dependency may be reasonable when it provides:

- required functionality not already present
- a well-established implementation for a complex domain
- meaningful reliability or maintainability gains

## Restrictions

- Do not add a package for trivial functionality.
- Do not introduce a second library for the same responsibility without explicit reason.
- Do not change lockfiles unless dependency changes are part of the task.
- Do not upgrade unrelated dependencies while solving a narrow task.

## Integration Rules

- Follow the project's existing package manager and dependency conventions.
- Keep new dependency usage scoped to the task.
- Avoid wrapping a new dependency in unnecessary abstraction on first use.
