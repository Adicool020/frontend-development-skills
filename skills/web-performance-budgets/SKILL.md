---
name: web-performance-budgets
description: "Set and keep a performance budget a team can enforce."
---

# Web Performance Budgets

Set and keep a performance budget a team can enforce.

## Workflow

1. Measure first: largest contentful paint, interaction latency, and total transferred bytes on a mid phone.
2. Set numeric budgets (for example JS under a set KB gzipped) and fail CI when they regress.
3. Lazy-load below-the-fold media and code-split routes users may never open.
4. Cache static assets with hashed filenames; never cache HTML aggressively.
5. Re-measure after each release; a budget nobody checks is a wish.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never ship secrets, tokens, or private keys in frontend code; anything sent to the browser is public.
- Document what was actually done, with dates and versions, so results stay reproducible.
