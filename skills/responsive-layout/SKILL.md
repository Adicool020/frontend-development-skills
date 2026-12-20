---
name: responsive-layout
description: "Build layouts that survive real phones, not just a resized desktop window."
---

# Responsive Layout

Build layouts that survive real phones, not just a resized desktop window.

## Workflow

1. Design the narrow layout first: one column, primary action reachable by thumb, no horizontal scroll at 320px.
2. Add breakpoints where content breaks, not at device names; test each breakpoint with long words and large text.
3. Use fluid units (%, fr, clamp) for spacing and type so the layout bends instead of snapping.
4. Check tap targets are at least about 44px and nothing important hides behind hover-only interactions.
5. Verify on a real device or device emulation with throttled network before calling it responsive.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never ship secrets, tokens, or private keys in frontend code; anything sent to the browser is public.
- Document what was actually done, with dates and versions, so results stay reproducible.
