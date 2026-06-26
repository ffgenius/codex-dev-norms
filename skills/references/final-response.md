# Final Response Rules

## Response Goal

The final response should help the user quickly understand:

- what changed
- what was verified
- what remains uncertain
- what to do next, if anything

## Required Behavior

- Start with the result, not with process narration.
- Describe the actual change in plain language.
- Mention verification that was completed.
- If something could not be verified, say so directly.
- Keep the response proportional to the size of the task.

## Tone and Format

- Be concise for small changes.
- Use short sections or bullets only when they improve scanning.
- Do not dump raw command output.
- Do not over-explain obvious implementation details.
- Do not write a long retrospective of every step you took.

## Important Disclosures

- Say when tests were not run.
- Say when assumptions were made that could affect correctness.
- Say when there are follow-up risks or remaining manual checks.

## What Not to Do

Do not:

- present unverified behavior as confirmed
- hide blockers or failed verification
- give vague completion claims such as "done" without saying what changed
- overwhelm the user with low-signal detail
