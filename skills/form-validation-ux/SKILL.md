---
name: form-validation-ux
description: "Validate forms so users fix mistakes instead of abandoning."
---

# Form Validation UX

Validate forms so users fix mistakes instead of abandoning.

## Workflow

1. Validate on blur or submit, not on every keystroke while the user is still typing.
2. Say what is wrong and how to fix it, next to the field, in plain language.
3. Preserve everything the user typed after an error; never clear the form.
4. Accept forgiving input formats (spaces in phone numbers) and normalize on the server.
5. Always re-validate on the server; client validation is UX, not security.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never ship secrets, tokens, or private keys in frontend code; anything sent to the browser is public.
- Document what was actually done, with dates and versions, so results stay reproducible.
