# UI Style & Variant Convergence Rules

## Goal

Repeated UI styling should converge only when it represents the same visual meaning or reusable component behavior.

Do not create design abstractions for one-off styles.

## When to Consider Convergence

Consider convergence when multiple components repeat:

- the same button, input, card, badge, or table style
- the same size, variant, color, disabled, error, or success rules
- large repeated class lists
- dark-mode styling logic
- responsive layout patterns
- class composition logic
- values that should be design tokens

## Preferred Convergence Targets

- base components
- variant configuration
- design tokens
- CSS variables
- class helpers
- project-approved utility classes
- theme presets

## Restrictions

- Do not rewrite UI structure during unrelated tasks.
- Do not introduce a variant system until repeated variants are real.
- Do not move business-specific styling into global tokens unless it is truly shared.
- Do not create a base component that makes common call sites harder to read.

## What Not to Do

Do not:

- maintain multiple implementations of the same visual pattern
- scatter foundational UI behavior in business components
- duplicate large class lists across many components
- extract one-off styles into global abstractions
