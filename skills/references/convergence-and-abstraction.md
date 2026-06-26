# Code Convergence & Abstraction Boundary Rules

## Purpose

This file applies only to actual refactoring, architecture cleanup, duplicate-code cleanup, or abstraction boundary review.

Do NOT load or apply this file aggressively during small bug fixes, copy changes, isolated feature edits, or documentation-only tasks.

## Core Principle

Code convergence is not about reducing lines of code.

It is about:
1. unifying business rules
2. isolating real change points
3. reducing maintenance cost
4. improving type consistency
5. reducing missed-update risk
6. reducing onboarding cost
7. ensuring one trusted entry point for one capability

## Allowed Local Duplication

Small local duplication is allowed when:
- the logic appears only once or only in a local scope
- the business meaning is different
- future change direction is different
- abstraction would increase understanding cost
- abstraction would create excessive parameterization
- abstraction would make callers harder to use
- the code is exploratory and boundaries are not stable
- tests need explicit repetition to express scenarios
- framework conventions require repetition

Duplication is not automatically wrong.

Wrong duplication is stable, hidden, cross-boundary duplication that causes missed updates.

## When to Consider Convergence

Consider convergence when:
- the same business rule appears more than once
- the same logic appears more than twice and will likely change together
- the same type structure appears more than once with no semantic difference
- the same API has multiple call entries
- the same validation, formatting, error handling, async state, or UI variant appears repeatedly
- changing one rule requires editing multiple files
- newcomers cannot tell which function/type/component/config/import path to use
- names differ but input/output/behavior/responsibility are essentially identical
- code was renamed or reshaped only to avoid duplicate detection

## Valid Abstraction Must Provide at Least One Benefit

An abstraction is valid only if it provides at least one of:

1. unified semantics
2. unified type
3. unified behavior
4. unified entry point
5. isolated change point
6. lower modification cost
7. lower testing cost
8. lower caller cognitive load

If the abstraction is harder to understand, modify, or test than the repeated code, it is invalid.

## Forbidden Pseudo-Abstractions

Do NOT create:
- thin wrappers without business value
- wrappers that only forward parameters
- renamed functions with the same responsibility
- meaningless service/manager/helper layers
- interface/abstract class with only one implementation and no real variation
- strategy/factory/adapter/provider/registry without a real change point
- complex config objects for 2-3 simple parameters without extension value
- abstractions for a single call site
- standard-library or existing utility reimplementations

## Naming & Concept Drift

- One business concept must have one name.
- Different names must represent different meanings.
- Do not mix terms such as user/member/account unless the domain distinguishes them.
- Avoid vague names such as Helper, Utils, Manager, Common, Base unless the responsibility is clear.
- Public APIs should have one recommended entry point.
- Do not create multiple import paths for the same capability.

## Architecture Restraint

Do NOT:
- add layers just to look architectural
- make controller/service/repository/model all pass-through
- introduce design patterns without a real variation point
- promote local problems into global frameworks
- sacrifice current readability for hypothetical extensibility
- create plugin/provider/adapter systems without actual multi-implementation needs

## Complexity Control

Prefer:
- guard clauses
- small focused functions
- named conditions for complex expressions
- strategy maps only after branch logic is stable
- local clarity over global cleverness

Avoid:
- deep nesting
- god functions/classes
- functions with multiple responsibilities
- mixing business conditions, side effects, data conversion, rendering, and caching in one module
