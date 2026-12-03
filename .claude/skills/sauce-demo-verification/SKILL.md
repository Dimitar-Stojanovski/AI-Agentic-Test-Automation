---
name: sauce-demo-verification
description: Verification commands and clean-up for the Sauce Demo project, in two modes, apply (after changing code) and check (read-only, no file rewrites). Use after writing or changing code, or when reviewing code without changing it.
user-invocable: false
---

# Verification and clean-up

Commands come from `CLAUDE.md`; if they differ there, use `CLAUDE.md`.

## Apply mode: after you changed code

Run in this order and fix the errors you caused:

1. `npx tsc --noEmit -p tsconfig.json`
2. `npm run lint`
3. `npm run format:fix`
4. `npx playwright test <affected spec files>` (e.g. `tests/uiTests/<feature>.spec.ts`)

Leave the code formatted: the pre-commit hook only _checks_ formatting and lint
(`prettier --check`, `eslint --max-warnings=0`), it does not rewrite.

What to do with a failing test is decided by the calling agent, not by this skill.

## Check mode: read-only

Run without rewriting any file, and treat failures as findings:

1. `npx tsc --noEmit -p tsconfig.json`
2. `npm run lint`
3. `npx prettier --check <files in scope>`

Never run `format:fix`, `eslint --fix` or any other command that rewrites files in this
mode.

## Clean-up

- Put scratch files in the scratchpad/temp directory when possible, not in the repository.
- Delete every temporary file you created (probe or scratch specs such as
  `tmpprobe.spec.ts`, `playwright-cli` snapshots/screenshots/output folders, ad-hoc scripts,
  logs) as soon as you are done with it, and always before reporting.
- Only delete files you created yourself.
- Confirm with `git status` that nothing temporary is left.
