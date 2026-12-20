# Frame limits

Only for a page with a WebGL or Three.js layer. CSS and WAAPI animation drop frames under load; WebGL fails outright instead (context creation error, blocklisted GPU, thermal throttling, out of memory). The tiers decide what runs before it fails.

Pattern taken from Shopify's Editions Spring 2026 build (Arnaud Tanielian), a fullscreen Three.js and React Three Fiber layer behind DOM content.

## Tiers

- **Tier 0, static fallback.** No WebGL context, a static image or video instead. Gate: context creation fails, the GPU is blocklisted, or the benchmark is below the floor (`detect-gpu` tier 0, under 15fps).
- **Tier 1, constrained.** Capped resolution, reduced textures, trimmed effects and post-processing. Gate: every phone, and low but viable desktop GPUs.
- **Tier 2, full quality.** No caps. Gate: capable desktop GPU and a fast network.

For finer steps inside tier 1, drive the same knobs (texture resolution, particle count, post-processing toggles) from one quality value between 0.0 and 1.0. Don't add a fourth tier.

## Gating

- Gate on GPU and network. `navigator.connection.saveData` or a `2g` `effectiveType` sends a capable GPU to tier 0. A missing Network Information API means unknown, not fast.
- Phones are capped at tier 1 whatever they benchmark, plus a megapixel budget for the canvas. Thermal throttling and battery drain show up minutes after a good first benchmark.

## Rules

- **Pool resources by visibility.** On a long scroll page with many scenes, each section leases framebuffers and textures from a shared pool on entering view and returns them on leaving. VRAM then tracks the 3 or 4 visible sections, not every section on the page.
- **Cap cost in code.** Raymarch steps, particle counts and shader loop bounds get hard limits in the rendering code, so a new scene preset can't exceed the budget.
- **Run live only when it responds to input.** Motion that plays the same way every time ships as pre-rendered video in a codec ladder (AV1, HEVC, WebM, H.264), with no tiering needed.
