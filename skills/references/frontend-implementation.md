# Frontend Implementation Rules

## Readability

- Prioritize readability over clever or complex implementations.
- Do NOT introduce additional complexity in the name of optimization.
- Avoid over-engineering, especially in simple components.
- Keep components small and focused.
- Keep a clear, single-responsibility flow in one function when splitting it would only add indirection.

## Extraction Rules

Extract logic into hooks/composables/utils only when there is actual complexity or reuse pressure.

Do NOT extract when:
- the logic is only used once and extraction does not isolate substantial complexity or a clear responsibility
- extraction makes the call site harder to understand
- extraction only changes the name without adding responsibility
- extraction is done for subjective neatness
- the function is a simple pure formatter and does not use reactive state, lifecycle, context, dependency injection, or side effects

## Hooks / Composables

Use `useXxx` naming only when the function:
- uses reactive state
- uses lifecycle
- uses dependency injection
- uses context
- manages side effects
- encapsulates reusable interaction state
- encapsulates reusable async state

Do NOT name ordinary pure functions as `useXxx`.

## UI / Style

- Do not rewrite UI structure unless required.
- Do not change visual style unless required.
- Do not modify unrelated class names.
- Do not replace existing styling patterns with a preferred style.
- Do not introduce a new variant system unless the task explicitly involves repeated UI variants.
