---
name: frontend-error-states
description: "Handle failed requests so users know what happened and what to do."
---

# Frontend Error States

Handle failed requests so users know what happened and what to do.

## Workflow

1. Distinguish offline, timeout, server error, and validation error; each needs different copy.
2. Offer a retry that actually re-sends the same request, and disable double-submit while pending.
3. Keep the user's entered data intact across failures and retries.
4. Log enough context (route, status, request id) to debug without logging personal data.
5. Test error paths by forcing failures in dev tools, not by hoping they work.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never ship secrets, tokens, or private keys in frontend code; anything sent to the browser is public.
- Document what was actually done, with dates and versions, so results stay reproducible.
