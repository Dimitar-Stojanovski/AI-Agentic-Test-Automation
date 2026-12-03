---
name: test-implementation-report-file
description: Format of the implementer's report file `test-designs/<feature>.report.md` (open questions and failing tests) and of the summary returned to the main conversation. Use when raising an open question, recording a failing test, or reporting back after implementing a design.
user-invocable: false
---

# Implementation report file and summary

## The report file

- Path: `test-designs/<feature>.report.md`, next to the design it reports on.
- Create it only if there is something to flag: an open question, or a test that fails for a
  reason other than your own implementation. Never edit the design file itself.
- It has two sections, each omitted if empty: `## Open questions` and `## Failing tests`.
- It is a deliverable for a human to review. Keep it until the human has resolved its
  entries; it is not a scratch file for clean-up.
- When resumed after approval, remove the answered questions, and delete the file if nothing
  else is left in it.

The exact layout is in [references/template.md](references/template.md). Read it before
creating or updating the file.

### Open question entry

- An ID (`Q1`, `Q2`, ...).
- The affected TC ID(s) and step or expected-result bullet.
- The question, stated precisely.
- What you observed on the live page (if relevant).
- The options you see, and your recommended answer.
- An `Answer:` line and an `Approved: no` line for the human to fill in.
- If other test cases are demonstrably independent and you finished them, say so here.

### Failing test entry

- The TC ID and the test title.
- The failing step and assertion.
- Expected (from the design) vs. actual (observed).
- The error output, in brief.
- Your verdict: suspected application defect or design mismatch.

## Summary to the main conversation

Return a short summary with:

- Files created or changed.
- A table mapping each TC ID to its test title and result (pass / fail / not implemented).
- Test cases not implemented, each with the exact open question or missing information.
- Locators that fell below `getByRole` and why.
- Failures, with a clear verdict: implementation issue vs. suspected application defect or
  design mismatch.
- Any structural change you propose and are waiting on the user to approve.
- The report file you created and, if it has open questions, that you are waiting on a human
  to approve them.
