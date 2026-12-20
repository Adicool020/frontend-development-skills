---
name: image-optimization-web
description: "Serve images at the size and format each screen needs."
---

# Image Optimization for the Web

Serve images at the size and format each screen needs.

## Workflow

1. Resize to the largest displayed size; never ship a 4000px photo into a 400px slot.
2. Use modern formats (WebP/AVIF) with a JPEG/PNG fallback via picture or srcset.
3. Provide srcset/sizes so phones download phone-sized files.
4. Set width/height or aspect-ratio to prevent layout shift while images load.
5. Lazy-load offscreen images and preload only the one hero image that matters.

## Falsifiers

- A check that cannot be run is unverified; say so instead of assuming it passes.
- If evidence contradicts the expected result, trust the evidence and re-scope the claim.

## Boundaries

- Never ship secrets, tokens, or private keys in frontend code; anything sent to the browser is public.
- Document what was actually done, with dates and versions, so results stay reproducible.
