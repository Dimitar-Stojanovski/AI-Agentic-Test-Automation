# Report file template

````md
# Implementation report: <feature>

**Design:** test-designs/<feature>.md
**Spec:** tests/uiTests/<feature>.spec.ts
**Date:** <YYYY-MM-DD>

## Open questions

### Q1: <short title>

**Affects:** TC-<AREA>-NN, step <N> | expected result "<bullet>"

**Question:** <the question, stated precisely>

**Observed:** <what the live page does, if relevant>

**Options:**

1. <option>
2. <option>

**Recommendation:** <your recommended answer and why>

Answer:
Approved: no

## Failing tests

### TC-<AREA>-NN: <test title>

**Failing step / assertion:** Step <N>, `<expect call>`

**Expected (design):** <what the design states>

**Actual (observed):** <what happened>

**Error:**

```text
<one to five lines of the error output>
```

**Verdict:** suspected application defect | design mismatch
````

Omit a section when it has no entries. Number questions `Q1`, `Q2`, ... in the order you
raise them, and keep existing IDs when updating the file.
