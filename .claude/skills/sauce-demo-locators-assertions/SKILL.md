---
name: sauce-demo-locators-assertions
description: Locator priority and assertion rules for the Sauce Demo Playwright tests (user-facing locators first, web-first assertions, banned patterns). Use when choosing a locator, writing an assertion, or reviewing either.
user-invocable: false
---

# Locators and assertions

For good and bad examples of each rule below, taken from the repository's page objects and
specs, read [references/examples.md](references/examples.md) when choosing a locator below
`getByRole` or when unsure which matcher fits an expected result.

## Locator priority: user-facing first

Use Playwright's user-facing locators in this priority order, and only drop to the next
level when the previous one is not unique or not available:

1. `getByRole(role, { name })`, the default choice
2. `getByLabel`
3. `getByPlaceholder`
4. `getByText`
5. `getByAltText` / `getByTitle`
6. `getByTestId`, only if the page exposes a test id
7. CSS/XPath via `page.locator(...)`, a last resort. Add a one-line comment saying why the
   user-facing options were not usable.

## Locator rules

- Inspect the live page with `playwright-cli` (the `playwright-cli` skill) to read roles,
  accessible names and labels before choosing a locator. Do not use an MCP server for page
  exploration.
- Never invent a locator, label, URL, error message or timeout. Confirm every element against
  the live page before writing a locator for it.
- Prefer exact, stable accessible names. Scope with a parent locator or `.filter()` rather
  than `.nth()`/index where possible.
- Never use auto-generated or position-dependent selectors.

## Assertions

- Use web-first assertions: `await expect(locator).toHaveText(...)`, not
  `expect(await locator.innerText()).toBe(...)`.
- Assert only what the expected result says: a bullet about text gets
  `toHaveText`/`toContainText`, a bullet about the URL gets `toHaveURL`.
- No extra assertions such as `toBeVisible()`, `isVisible()` or `isDisplayed()` unless the
  design explicitly states that the element is visible/displayed.
- Assertions live in the spec, never in page objects.
- Every Playwright call is awaited.

## Banned patterns

Never add these, least of all to make a test pass:

- `test.skip`, `test.fixme`, `.only`
- `waitForTimeout` or other arbitrary sleeps, manual polling loops
- `try/catch` that swallows failures
- retries, waits or conditional logic whose only purpose is a green result
