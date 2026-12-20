---
name: component-state-design
description: "Design every component state before wiring data."
---

# Component State Design

Design every component state before wiring data.

## Workflow

1. List states explicitly: idle, loading, empty, partial, error, success, and disabled with a reason.
2. Decide what each state shows and what action it offers; empty and error are different screens.
3. Keep state in one owner; lift it only when two components truly share it.
4. Derive display values instead of storing copies that can drift apart.
5. Screenshot or storybook every state so regressions are visible in review.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never ship secrets, tokens, or private keys in frontend code; anything sent to the browser is public.
- Document what was actually done, with dates and versions, so results stay reproducible.
