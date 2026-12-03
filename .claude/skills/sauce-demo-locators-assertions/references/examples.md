# Locator and assertion examples

"Repo" examples are taken from the real page objects and specs. "Counter-example" snippets
are illustrative only: they show what not to write and do not exist in the repository.

## Locators, by priority level

### `getByRole` with an accessible name (the default)

Repo, `src/ui/pages/loginPage.ts`:

```ts
public readonly signInButton = this.page.getByRole("button", {
  name: "Sign In",
});
```

### `getByLabel` when there is no usable role

Repo, `src/ui/pages/loginPage.ts`:

```ts
// A password input has no ARIA role, so the label is used
public readonly passwordInput = this.page.getByLabel("Password", {
  exact: true,
});
```

### `getByText` for static copy

Repo, `src/ui/pages/cartPage.ts`:

```ts
public readonly emptyMessage = this.page.getByText(
  "It appears that your cart is currently empty!",
);
```

### CSS as a last resort, with the reason

Repo, `src/ui/pages/loginPage.ts`:

```ts
// The error box has no role or accessible name in the markup, so CSS is used
public readonly errorMessage = this.page.locator("#customer_login .errors");
```

Counter-example (no comment, and a user-facing option exists):

```ts
public readonly signInButton = this.page.locator("#customer_login input[type=submit]");
```

## Scoping instead of indexes

### Scope to a container, then use user-facing locators inside it

Repo, `src/ui/pages/loginPage.ts`:

```ts
// Reset Password section. Its container has no role or name, so CSS is used.
private readonly resetSection = this.page.locator("#recover-password");
public readonly resetSubmitButton = this.resetSection.getByRole("button", {
  name: "Submit",
});
```

### `.filter({ has })` to pick one row

Repo, `src/ui/pages/cartPage.ts`:

```ts
rowFor(title: string) {
  return this.rows.filter({
    has: this.page.getByRole("link", { name: title }),
  });
}
```

Counter-example (position-dependent, breaks when the order changes):

```ts
const secondRow = cartPage.rows.nth(1);
```

## Assertions

### Web-first, matched to the expected-result bullet

Repo, `tests/uiTests/login.spec.ts`:

```ts
// Bullet: "The URL is `/account/register`."
await expect(page).toHaveURL(REGISTER_URL);

// Bullet: "The characters are shown as masked dots or asterisks, not as readable text."
await expect(loginPage.passwordInput).toHaveAttribute("type", "password");
```

Counter-example (reads the value once, so it does not retry while the page settles):

```ts
expect(await loginPage.heading.innerText()).toBe("Customer Login");
// Instead:
await expect(loginPage.heading).toHaveText("Customer Login");
```

### Only what the design states

Counter-example, for a bullet that only says "The URL is `/account/register`":

```ts
await expect(page).toHaveURL(REGISTER_URL);
await expect(registerPage.heading).toBeVisible(); // not in the bullet: remove
```

`toBeVisible()` is right only when the bullet says the element is shown/displayed, as in
TC-LOGIN-18's "The "Create Account" heading and form are shown."

## Banned patterns

Counter-examples, never write these:

```ts
await page.waitForTimeout(2000); // arbitrary sleep
test.skip(true, "flaky"); // hides the test
try {
  await expect(loginPage.errorMessage).toBeVisible();
} catch {} // swallows the failure
```

If the app is slow, use a web-first assertion (it retries) or wait for a specific
response/state, as `CartPage.update()` does with `waitForResponse`.
