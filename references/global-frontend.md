# Frontend Development Global Rules

## Encoding & Character Handling

- Do NOT use Unicode escape sequences such as `\u4e2d\u6587` instead of actual Chinese characters.
- When Chinese is needed, always use readable, direct Chinese characters.
- Before reading or modifying any file, detect and explicitly confirm the file encoding when possible.
- Never assume the default encoding for files that may contain Chinese or were edited on Windows.
- For files that may have encoding issues, avoid default `Get-Content` without specifying encoding.
- Before modifying a file, check whether the file contains garbled text or mixed encodings.
- If encoding is inconsistent or unclear, normalize to UTF-8, preferably without BOM, before making changes.
- When writing files, explicitly specify UTF-8 encoding whenever the tooling supports it.
- Avoid any implicit encoding change.

## Global Change Restrictions

- Never modify unrelated files.
- Never modify unrelated code in the same file.
- Never perform formatting-only changes unless explicitly requested.
- Never reorder imports, props, fields, functions, CSS classes, or object keys unless required by the task.
- Never rename variables, functions, files, types, components, routes, or API fields unless required by the task.
- Never change public API, exported names, route paths, storage keys, event names, or cache keys unless explicitly requested.
- Never introduce new dependencies unless explicitly requested or unavoidable.
- Never change lockfiles unless dependency changes are explicitly required.
- Never update generated files unless the task specifically requires regeneration.
- Never rewrite large blocks when a small patch is sufficient.
- Never “clean up while editing”.

## Required Behavior

- Before making changes, read the full relevant context.
- Prefer the smallest safe change.
- Keep naming and coding conventions consistent with the existing codebase.
- Do NOT proactively standardize or improve existing style.
- If requirements are unclear, inspect existing types, interfaces, usages, and API definitions first.
- Do not implement based on assumptions.
