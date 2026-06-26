# Engineering Config Convergence Rules

## Goal

Engineering configuration should be consistent when multiple packages or modules are meant to behave the same way.

Do not centralize config that genuinely needs package-specific behavior.

## When to Consider Convergence

Consider convergence when multiple packages repeat equivalent:

- TypeScript config
- lint config
- test config
- build config
- formatter config
- package scripts
- dependency version rules
- environment variable schemas
- release or publish workflows

## Preferred Patterns

- shared config package
- workspace-level dependency policy
- shared scripts or task presets
- shared lint, test, or build presets
- schema-based environment variable validation

## Restrictions

- Do not change build or test behavior during unrelated tasks.
- Do not introduce shared config before confirming the repeated configs should stay aligned.
- Do not force package-specific needs into a shared preset.
- Do not update unrelated package scripts or dependency versions while solving a narrow task.

## What Not to Do

Do not:

- copy the same config across packages and let it drift
- maintain multiple equivalent build or test flows without a reason
- centralize config so aggressively that local package intent becomes hidden
- change lockfiles unless dependency or install behavior is intentionally changed
