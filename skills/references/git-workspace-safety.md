# Git & Workspace Safety Rules

## Core Principle

Assume the workspace may already contain user changes, generated files, or in-progress work.

Protect existing work unless the user explicitly asks otherwise.

## Required Behavior

- Read the local context before changing or removing files.
- Treat unrelated modified files as user-owned unless proven otherwise.
- Work with existing changes when possible instead of reverting them.
- Keep edits scoped to the task.
- Be careful in dirty worktrees.

## Forbidden Actions

Do not:

- revert unrelated user changes
- run destructive reset commands without explicit user approval
- delete files just to simplify the task unless deletion is required
- rewrite large generated outputs unless regeneration is part of the task
- overwrite local work because it conflicts with a preferred implementation

## Git Hygiene

- Avoid unnecessary staging changes outside the task scope.
- Do not create commits unless the user asks for a commit or the workflow clearly requires it.
- When asked to commit, stage only the intended files when possible.
- Do not assume the current branch is disposable.

## Conflict Handling

If existing changes affect the task:

1. read and understand the existing edits
2. adapt your change to coexist when possible
3. ask only if the conflict makes safe progress impossible
