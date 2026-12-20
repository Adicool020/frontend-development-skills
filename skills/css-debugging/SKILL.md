---
name: css-debugging
description: "Find why the layout broke without guessing selectors at random."
---

# CSS Debugging

Find why the layout broke without guessing selectors at random.

## Workflow

1. Reproduce in the smallest page or component you can, then inspect computed styles, not just authored rules.
2. Check specificity, cascade order, and inherited values before adding !important.
3. Outline boxes temporarily to see overflow, collapsing margins, and unexpected widths.
4. Bisect by disabling rule blocks; the fix should explain the cause, not just mask it.
5. Remove debug styles and add a regression check (screenshot or test) for the fixed case.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never ship secrets, tokens, or private keys in frontend code; anything sent to the browser is public.
- Document what was actually done, with dates and versions, so results stay reproducible.
