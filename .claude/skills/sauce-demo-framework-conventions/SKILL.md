---
name: sauce-demo-framework-conventions
description: Framework structure rules for the Sauce Demo Playwright + TypeScript project (page objects, fixtures, specs, imports, navigation, style). Use when writing or reviewing page objects, fixtures or specs.
user-invocable: false
---

# Sauce Demo framework conventions

`CLAUDE.md` at the repository root is the authoritative definition of the structure. Re-read
it at the start of every task: commands, architecture, conventions and the commit hook may
have changed. If anything here conflicts with `CLAUDE.md`, `CLAUDE.md` wins. This file is a
working summary of it, plus the rules agreed on top of it.

For a full worked example (page object, fixture entry, spec, and a checklist for adding a
new page), read [references/page-object-example.md](references/page-object-example.md)
when creating a new page object or when unsure how a rule applies.

## Page objects

- Live in `src/ui/pages/` and extend `BasePage` (`src/ui/pages/basePage.ts`).
- Declare locators as class property initializers using `this.page`. No constructor in
  subclasses; the base constructor sets `page` first.
- Interact through the `protected` wrappers (`clickOn`, `fillIn`, `selectFromDropdown`,
  `waitForElement`), not raw `locator.click()`, `locator.fill()`, etc.
- Expose assertion-ready `Locator`s publicly. Specs do the `expect`; page objects never
  assert.
- Keep page objects simple and linear. Avoid `if`/`else`, ternaries and other branching in
  page object methods: each method does one thing and takes its variation as a parameter.
  If a method seems to need several conditions, split it into separate methods or move the
  decision to the spec.

## Fixtures

- `src/utils/uiUtils/uiFixtures.ts` is the single fixture entry point.
- Every page object has a matching entry in the `UiFixtures` type and in the `base.extend`
  call.

## Specs

- UI specs live in `tests/uiTests/*.spec.ts`; API specs in `tests/apiTests/`.
- Import `test`/`expect` from `@utils/uiUtils/uiFixtures`, never from `@playwright/test`
  (type-only imports such as `Locator` are fine).

## Imports and navigation

- Use the path aliases `@pages/*` and `@utils/*`. No relative imports across those roots.
- Navigate with root-relative paths (`page.goto("/account/login")`). Never hardcode the base
  URL or put environment values in code; they come from `<TEST_ENV>.env`.

## Style

- Match the surrounding code: naming, comment density, Prettier defaults (double quotes,
  2-space indent, trailing commas).
- No unused variables or imports (`@typescript-eslint/no-unused-vars` is an error).
