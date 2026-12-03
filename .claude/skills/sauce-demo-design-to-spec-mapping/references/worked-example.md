# Worked example: design to spec

Two real test cases from `test-designs/login.md` next to their tests in
`tests/uiTests/login.spec.ts`.

## TC-LOGIN-18: one step per action, one bullet per assertion

Design:

```md
### TC-LOGIN-18: "Create account" link opens the register page

**Description:** Verifies a new shopper can move from login to registration.
**Priority:** P2

**Steps:**

1. Open `/account/login`.
2. Click "Create account".

**Expected results:**

- The URL is `/account/register`.
- The "Create Account" heading and form are shown.
```

Spec:

```ts
test('TC-LOGIN-18: "Create account" link opens the register page', async ({
  page,
  loginPage,
  registerPage,
}) => {
  await loginPage.navigateToLoginPage(); // Step 1
  await loginPage.clickCreateAccount(); // Step 2

  await expect(page).toHaveURL(REGISTER_URL); // Bullet 1
  await expect(registerPage.heading).toBeVisible(); // Bullet 2
});
```

Mapping:

| Design                 | Code                                                                     |
| ---------------------- | ------------------------------------------------------------------------ |
| `### TC-LOGIN-18: ...` | Title `"TC-LOGIN-18: ..."`, same wording, so `-g "TC-LOGIN-18"` finds it |
| Step 1, Step 2         | Two page object calls, same order                                        |
| 2 Expected results     | 2 `expect` calls                                                         |
| "... are shown"        | `toBeVisible()` is allowed because the bullet says "shown"               |
| Priority P2            | Not used in code                                                         |

The `// Step N` and `// Bullet N` comments are here to explain the mapping; in a spec, add
`// Step N` only where it helps trace a step back to the design.

## TC-LOGIN-03: turning a visual expectation into a checkable state

Design:

```md
### TC-LOGIN-03: Password field masks input

**Steps:**

1. Open `/account/login`.
2. Type `Secret123!` in "Password".

**Expected results:**

- The characters are shown as masked dots or asterisks, not as readable text.
```

Spec:

```ts
test("TC-LOGIN-03: Password field masks input", async ({ loginPage }) => {
  await loginPage.navigateToLoginPage();
  await loginPage.fillPassword(MASKED_PASSWORD);

  await expect(loginPage.passwordInput).toHaveAttribute("type", "password");
});
```

- The step's exact data (`Secret123!`) lives in `MASKED_PASSWORD` in
  `src/utils/testData/users.ts`, so the spec has no magic string and the value still
  matches the design.
- The bullet describes what the shopper sees; the assertion checks the state that causes
  it (`type="password"`). It is still one assertion for one bullet, and it does not add
  anything the bullet does not say.
- If you cannot find a faithful, checkable translation of a bullet, do not invent one:
  raise an open question.

## Counter-examples (illustrative, not in the repository)

```ts
// Two TCs merged into one test: split them, one test per TC.
test("TC-LOGIN-18 and TC-LOGIN-19: register links", async () => { ... });

// TC ID missing from the title: -g "TC-LOGIN-18" cannot find it.
test("create account link works", async () => { ... });

// Relies on the previous test having logged in: every test must set up its own state.
test("TC-LOGIN-XX: shows account page", async ({ page }) => {
  await page.goto("/account");
});
```
