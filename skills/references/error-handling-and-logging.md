# Error Handling & Logging Rules

## Error Handling Goal

Failures should be visible, meaningful, and handled at the correct boundary.

## Error Handling Rules

- Do not silently swallow errors unless the behavior is intentional and documented.
- Prefer explicit failure over hidden incorrect state.
- Handle errors at the boundary where meaningful recovery is possible.
- Preserve useful context when rethrowing or converting errors.
- Do not blur user-facing errors and internal diagnostic errors.
- Use `try/catch` when the catch can recover, translate the failure, or add necessary context; avoid catch blocks that only rethrow or duplicate logging.

## Logging Rules

- Log information that helps diagnose real failures or important state transitions.
- Do not add noisy logs for normal control flow without reason.
- Do not leave temporary debug logging in production code.
- Do not log secrets, tokens, passwords, or sensitive personal data.
- Keep log messages specific enough to explain what failed.

## Fallbacks

- Do not add fallback behavior that hides broken contracts unless explicitly required.
- If fallback behavior is required, keep it visible and narrow.
- Prefer one clear fallback path over layered silent fallbacks.

## What Not to Do

Do not:

- replace real error handling with generic catch-and-ignore blocks
- convert all failures into empty values without explicit domain approval
- use logging as a substitute for fixing incorrect flow
