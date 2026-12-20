---
name: accessible-forms
description: "Make forms usable with keyboard, screen reader, and shaky hands."
---

# Accessible Forms

Make forms usable with keyboard, screen reader, and shaky hands.

## Workflow

1. Give every input a visible label tied with for/id; placeholder text is not a label.
2. Group related fields with fieldset/legend and describe errors in text linked via aria-describedby.
3. Keep focus visible, logical tab order, and move focus to the first error after a failed submit.
4. Do not rely on color alone for required fields or errors; add text or icons with text equivalents.
5. Test the whole form keyboard-only and with a screen reader pass before shipping.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never ship secrets, tokens, or private keys in frontend code; anything sent to the browser is public.
- Document what was actually done, with dates and versions, so results stay reproducible.
