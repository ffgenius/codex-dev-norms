# Documentation & Comment Rules

## Comment Rules

For relatively complex business logic, add clear Chinese comments when appropriate.

Comments should explain:
- business purpose
- why a condition branch exists
- edge case handling
- state transition logic
- compatibility constraints
- performance tradeoffs
- temporary workaround removal conditions

Do NOT write comments that merely repeat what the code already says.

Do NOT add:
- obvious comments
- stale TODO/FIXME without owner or removal condition
- comments inconsistent with actual behavior
- duplicated API explanations across many files
- copied docs with only the title changed

## Documentation Changes

- Do not update unrelated docs.
- Do not duplicate the same rule in multiple docs unless one doc is clearly the source of truth.
- Avoid conflicting README/docs/comment descriptions.
