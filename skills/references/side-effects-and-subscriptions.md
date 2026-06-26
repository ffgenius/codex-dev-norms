# Side Effects & Subscriptions Rules

## Goal

Side effects should have clear creation, ownership, and cleanup boundaries.

## Side Effect Boundaries

- Event listeners should be registered in one clear place.
- Subscriptions should expose or perform cleanup.
- Timers should have an obvious lifecycle.
- Watchers should not duplicate effects already triggered by events or store subscriptions.

## When to Converge

Consider convergence when multiple places repeat:

- keyboard shortcut handling
- resize, scroll, or visibility listeners
- polling timers
- subscription setup and cleanup
- lifecycle-driven side effects
- identical cleanup logic

## Required Behavior

- Make the source of the side effect easy to trace.
- Keep cleanup close to setup when possible.
- Prefer reusable composables or services only when repeated side-effect behavior is stable.
- Avoid triggering the same effect through multiple paths unless the boundary is explicit.

## What Not to Do

Do not:

- register the same listener in multiple components without a shared boundary
- create timers without clear cleanup
- scatter the same subscription logic across pages
- mix unrelated side effects into one lifecycle block
