---
name: browser-compatibility-checks
description: "Verify features degrade gracefully in older browsers."
---

# Browser Compatibility Checks

Verify features degrade gracefully in older browsers.

## Workflow

1. List the browsers your users actually use from analytics, not habit.
2. Feature-detect (CSS @supports, JS capability checks) instead of user-agent sniffing.
3. Provide a usable fallback for layout, then enhance; content must not depend on the newest API.
4. Test the critical path (login, checkout, submit) in the oldest supported browser.
5. Document the support matrix so future features know the floor.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never ship secrets, tokens, or private keys in frontend code; anything sent to the browser is public.
- Document what was actually done, with dates and versions, so results stay reproducible.
