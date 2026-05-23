---
name: codex-dev-norms
description: Use when creating, reviewing, or applying development norms for Codex-based coding work, including repository conventions, collaboration rules, implementation boundaries, testing expectations, and final response standards.
---

# Codex Dev Norms

Use this skill when the task is about defining, reviewing, or enforcing development norms for Codex-based coding work.

## When to use

- Creating a repository-specific Codex engineering guideline
- Reviewing whether an agent's behavior matches team norms
- Drafting instructions for implementation scope, testing, and communication
- Converting informal team habits into reusable skill guidance
- Applying repository rules during implementation or code review

## Workflow

1. Identify whether the request is about behavior, process, or repository conventions.
2. Read only the relevant reference files under `references/` for the current task.
3. Keep rules concrete, testable, and short enough to be followed during active coding work.
4. Prefer repository-specific guidance over generic best practices when they conflict.
5. When adding or applying a rule, make sure it changes behavior in a visible way.

## Reference map

- Read `references/code-change-boundary.md` for minimal-change policy, edit scope control, and refactor restrictions.
- Read `references/api-integration.md` when API fields, request boundaries, response structures, or backend contracts are involved.
- Read `references/backend-business-logic.md` when changing backend flow, business rules, validation boundaries, persistence flow, or side effects.
- Read `references/testing.md` when adding, updating, or reviewing tests.
- Read `references/docs-and-comments.md` when editing comments, local documentation, or explanatory text in code.
- Read `references/frontend-implementation.md` for component structure, extraction rules, composable boundaries, and UI-change limits.
- Read `references/global-frontend.md` for frontend-wide change restrictions, encoding requirements, and naming stability rules.
- Read `references/naming-and-files.md` when introducing new files, choosing names, or reviewing organization boundaries.
- Read `references/dependency-management.md` before adding, replacing, or broadening third-party dependencies.
- Read `references/error-handling-and-logging.md` when changing failure handling, fallbacks, or logs.
- Read `references/git-workspace-safety.md` when working in a dirty tree, touching generated files, or making git-sensitive changes.
- Read `references/code-review.md` when performing a review or summarizing review findings.
- Read `references/final-response.md` before writing the final user-facing completion message.
- Read `references/convergence-and-abstraction.md` only for refactoring, duplicate-code cleanup, abstraction design, or architecture-boundary review.

## File selection guidance

- For small bug fixes or narrow feature work, start with `code-change-boundary.md`.
- Add `api-integration.md` only if the task touches API definitions or request handling.
- Add `backend-business-logic.md` when the task changes business rules, backend write paths, or validation flow.
- Add `testing.md` only if tests are being added, changed, or reviewed.
- Add the frontend references only when the task affects frontend code.
- Add `naming-and-files.md` when creating or reorganizing files, exports, or public entry points.
- Add `dependency-management.md` before introducing or replacing packages.
- Add `error-handling-and-logging.md` when changing error boundaries, fallbacks, or diagnostics.
- Add `git-workspace-safety.md` when the workspace has unrelated changes or the task touches git-sensitive files.
- Add `code-review.md` for review-style tasks.
- Add `final-response.md` when preparing the final response.
- Avoid loading `convergence-and-abstraction.md` during simple edits unless the task explicitly involves refactoring.

## Authoring guidance

- Write norms as direct instructions.
- Avoid duplicating the same rule in multiple files.
- Prefer examples only when a rule is easy to misread.
- Split long guidance by topic so future edits stay local.
- Keep this file as a routing layer; put detailed rules in `references/`.
