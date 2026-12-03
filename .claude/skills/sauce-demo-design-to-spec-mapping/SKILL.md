---
name: sauce-demo-design-to-spec-mapping
description: How a test design in `test-designs/<feature>.md` maps 1:1 to a Playwright spec (one TC = one test, steps to actions, expected results to assertions). Use when implementing a spec from a design or checking that a spec matches its design.
user-invocable: false
---

# Test design to spec mapping

A design file `test-designs/<feature>.md` holds test cases `TC-<AREA>-NN`, each with
preconditions, numbered steps and expected-result bullets. The spec must mirror it exactly.

For two real test cases shown next to their tests, and counter-examples, read
[references/worked-example.md](references/worked-example.md) before implementing your first
test case of a feature.

## Test cases

- One `TC-<AREA>-NN` block becomes exactly one `test(...)`. Do not merge, split, skip,
  reorder or add test cases.
- The test title contains the TC ID and name: `test("TC-LOGIN-01: <name>", ...)`, so it can be
  run with `-g "TC-LOGIN-01"`.
- Priority (P1/P2/P3) is informational. Do not tag or filter by it unless the user asks.

## Steps

- Each numbered **Step** becomes one action, in the same order, using the exact test data the
  step names.
- Add a short comment `// Step N` only where it helps trace a step back to the design.

## Expected results

- Each **Expected result** bullet becomes one assertion in the spec, with the exact text, URL
  or state the design states.
- The number of `expect` calls must match the number of Expected result bullets. Keep
  assertions simple and follow the design strictly (see the `sauce-demo-locators-assertions`
  skill for which matcher to use).

## Preconditions and independence

- **Preconditions** become setup in the test (or a fixture/helper if the framework already
  has a pattern for it).
- Never rely on state left by another test. Every test must run alone.

## Spec file layout

- Group the test cases of one design file in one `test.describe(...)` named after the
  feature, in `tests/uiTests/<feature>.spec.ts`.
- Add to an existing spec for that feature rather than creating a duplicate.

## Test data

- Use only steps, data, messages and expectations written in the design.
- Do not hardcode catalog data (product names, prices, stock) beyond what the design says;
  the store is live and shared.
- Credentials come from environment config (e.g. `testAccount()` in `users.ts`), never from
  code.
