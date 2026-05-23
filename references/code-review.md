# Code Review Rules

## Review Goal

Code review should focus on real problems that could cause:

- incorrect behavior
- regression
- broken edge cases
- maintainability risk
- contract mismatch
- missing validation
- unsafe side effects
- missing or misleading tests

Do not treat review as a style-preference exercise unless style directly affects correctness or maintainability.

## Review Priority

Prioritize findings in this order:

1. correctness bugs
2. behavior regressions
3. data/API contract risks
4. state and side-effect risks
5. missing test coverage for changed behavior
6. maintainability issues that are likely to cause future mistakes

## Review Output Rules

- Lead with findings, not with summary praise.
- Each finding should describe the problem and why it matters.
- Reference the relevant file and code location when possible.
- Keep findings concrete and actionable.
- Do not report speculative issues with weak evidence.
- Do not inflate minor nits into major findings.

## When No Major Issues Are Found

If no clear issue is found:

- say that clearly
- mention any test gaps or residual risk
- avoid inventing weak findings just to have comments

## What Not to Do

Do not:

- focus on formatting-only concerns during review unless requested
- recommend large refactors for a narrow patch without strong justification
- confuse personal preference with a defect
- restate what the code does without identifying risk
