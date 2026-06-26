# Naming & File Organization Rules

## Naming Goal

Names should reduce ambiguity and make the intended entry point obvious.

## Naming Rules

- One concept should have one stable name.
- Different names should imply different meanings.
- Prefer domain terms over vague technical placeholders.
- Avoid names such as `helper`, `manager`, `common`, `base`, or `util` unless the responsibility is genuinely clear.
- Do not rename existing symbols unless required by the task.

## File Organization

- Prefer placing code near the feature or module it belongs to.
- Do not split files only for the sake of smaller file size.
- Do not merge unrelated responsibilities into one file for convenience.
- Follow the codebase's existing file organization pattern when one exists.
- Avoid creating new top-level folders without a clear project-level reason.

## Entry Points

- Public capabilities should have an obvious recommended entry point.
- Avoid multiple competing import paths for the same behavior.
- Avoid re-export patterns that hide ownership without clear benefit.

## What Not to Do

Do not:

- introduce new naming schemes during a narrow task
- reorganize files broadly without explicit need
- rename things for cosmetic consistency only
