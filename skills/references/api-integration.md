# API Integration Rules

## API Fields

- All API fields MUST strictly follow the actual API definition.
- Do NOT guess field names.
- Do NOT guess response structures.
- Do NOT add alias fields.
- Do NOT add automatic fallback between multiple possible fields.
- Do NOT write compatibility logic like `a || b || c` unless explicitly required.
- Do NOT add “compatible with old backend data” handling unless explicitly required.

## When API Fields Are Unclear

If API fields are unclear:
1. Read actual API definitions first.
2. Read TypeScript types/interfaces first.
3. Search existing usages.
4. Ask for clarification if the source of truth cannot be found.

Never implement based on assumptions about field names.

## Request Boundary

- Do not scatter API URLs in page/component code.
- Do not bypass the existing API client/service/repository if the project already has one.
- Do not introduce a new request library if the project already has a standard request path.
- Do not duplicate response normalization in multiple places.
- Do not add cache, retry, timeout, or cancellation behavior unless required by the task or existing pattern.

## Validation Boundary

- Validate external API data once when it enters the trusted part of the application.
- After validation, rely on the established types and invariants instead of repeating the same checks in internal layers.
- Reassess validation when data crosses a new trust boundary or an untyped operation can invalidate those invariants. Type declarations alone do not validate runtime data.
