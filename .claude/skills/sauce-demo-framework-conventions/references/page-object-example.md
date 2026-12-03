# Worked example: page object, fixture and spec

Excerpts from the real login feature. Re-read the files themselves before copying the
pattern; they are the source of truth if they have changed since this was written.

## 1. Page object: `src/ui/pages/loginPage.ts`

```ts
import { BasePage } from "@pages/basePage";

export class LoginPage extends BasePage {
  // Locators: public, readonly, class property initializers using `this.page`.
  public readonly emailInput = this.page.getByRole("textbox", {
    name: "Email Address",
  });
  // A password input has no ARIA role, so the label is used
  public readonly passwordInput = this.page.getByLabel("Password", {
    exact: true,
  });
  public readonly signInButton = this.page.getByRole("button", {
    name: "Sign In",
  });

  // Navigation: root-relative path through the base wrapper.
  async navigateToLoginPage() {
    await this.navigateTo("/account/login");
  }

  // One action per method, variation comes in as a parameter.
  async fillEmail(email: string) {
    await this.fillIn(this.emailInput, email);
  }

  async fillPassword(password: string) {
    await this.fillIn(this.passwordInput, password);
  }

  async submit() {
    await this.clickOn(this.signInButton);
  }

  // A user intention built from the smaller methods, still linear (no branching).
  async login(email: string, password: string) {
    await this.fillEmail(email);
    await this.fillPassword(password);
    await this.submit();
  }
}
```

What to notice:

- No constructor: `BasePage` sets `page` before the property initializers run.
- Every interaction goes through a `protected` wrapper of `BasePage` (`navigateTo`,
  `clickOn`, `fillIn`, ...). The full list is in `src/ui/pages/basePage.ts`; use what is
  there rather than calling `locator.click()` directly.
- Every locator that drops below `getByRole` has a one-line comment saying why.
- No `expect` and no `if`/ternary anywhere in the class.

## 2. Fixture entry: `src/utils/uiUtils/uiFixtures.ts`

A new page object needs both entries: the type and the `base.extend` factory. Keep both
lists in alphabetical order, as the file does.

```ts
type UiFixtures = {
  // ...
  loginPage: LoginPage;
  // ...
};

export const test = base.extend<UiFixtures>({
  // ...
  loginPage: async ({ page }, use) => {
    await use(new LoginPage(page));
  },
  // ...
});

export { expect } from "@playwright/test";
```

## 3. Spec: `tests/uiTests/login.spec.ts`

```ts
import { test, expect } from "@utils/uiUtils/uiFixtures";
import { MASKED_PASSWORD } from "@utils/testData/users";

test.describe("Login", () => {
  test("TC-LOGIN-03: Password field masks input", async ({ loginPage }) => {
    await loginPage.navigateToLoginPage();
    await loginPage.fillPassword(MASKED_PASSWORD);

    await expect(loginPage.passwordInput).toHaveAttribute("type", "password");
  });
});
```

What to notice:

- `test`/`expect` come from the fixture module, page objects arrive as fixtures.
- Test data comes from `@utils/testData/*` through the alias, not a relative path.
- The spec does the `expect`, on a public locator of the page object.

## Checklist for a new page

1. `src/ui/pages/<name>Page.ts`, `export class <Name>Page extends BasePage`.
2. Locators as `public readonly` initializers (`private` only for internal scoping
   containers).
3. Methods use the `BasePage` wrappers, one action each.
4. Add the import, the `UiFixtures` type entry and the `base.extend` entry.
5. Use it in the spec through the fixture name (`<name>Page`).
