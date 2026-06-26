# State Management Boundary Rules

## Goal

State should live at the smallest boundary that correctly supports its usage.

Avoid duplicating the same state across components, stores, URL query, and server cache without a clear ownership rule.

## State Ownership

- Component state is for one component.
- Composable or hook state is for reusable interaction behavior.
- Store state is for cross-page or cross-module shared state.
- URL query state is for shareable, refreshable, or browser-navigation-aware state.
- Server state is for API data, cache invalidation, refresh, and synchronization.

## When to Converge State Logic

Consider convergence when multiple places repeat:

- pagination state
- filtering state
- sorting state
- async loading/error/data state
- cache refresh logic
- polling, retry, debounce, or throttle logic
- optimistic update behavior

## Restrictions

- Do not store derivable state redundantly unless there is a clear performance or UX reason.
- Do not manually synchronize the same state in multiple places without an ownership boundary.
- Do not lift temporary UI state into a global store.
- Do not keep cross-page shared state trapped inside a local component.

## What Not to Do

Do not:

- maintain the same state in both store and local state without a reason
- duplicate the same filter or pagination implementation across pages
- create a store for state that only affects one component
- create a composable for simple state that has no reuse pressure
