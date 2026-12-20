# View transitions

Edge cases for the View Transitions API. The rules for when to use one are in `SKILL.md`.

## Traps

- **Naming traps.**
  - A name must be unique at snapshot time, or the whole transition is skipped.
  - Lists and grids use `view-transition-name: match-element` plus `view-transition-class`, no per-item names. `match-element` works same-document only; cross-document morphs need explicit names.
  - For list to detail, set the shared name on the clicked item just before the transition and clear it when `finished` resolves. A stale name joins every later transition and keeps the page out of the back/forward cache.
- **Cross-document traps.**
  - Register `pageswap` and `pagereveal` listeners in a render-blocking script, or the event has already fired.
  - `<link rel="expect" href="#main" blocking="render">` stops the transition landing on a blank page. Block only on what the first viewport needs; past about 4 seconds the browser skips the transition.
  - `rel="expect"` waits for the element, not its image. Preload a morphing image and give it `width` and `height`, or it snapshots as an empty box.
- **Morph quality.**
  - An aspect ratio change stretches the snapshot. Give old and new `height: 100%` and an `object-fit`.
  - Text ghosts when the size differs. Set `width: fit-content` on both. For a large jump, `::view-transition-old(name) { display: none; }` and `::view-transition-new(name) { animation: none; }`.
  - A running animation freezes in the snapshot.
- **Keep the page usable.**
  - When only part of the page changes: `:root { view-transition-name: none; }` and `::view-transition { pointer-events: none; }`.
  - Persistent chrome (sticky header, toolbar) gets a name and `::view-transition-group(name) { animation: none; }`, or it crossfades with the page.
  - The API doesn't move focus. Focus the new view's heading when `finished` resolves.
- **Reduced motion.** The crossfade stays. Names, types and custom keyframes go inside `no-preference`. Names set from script need `@media (prefers-reduced-motion: reduce) { ::view-transition-group(*) { animation: none; } }`.
- **Motion.** `animateView()` for springs, separate enter and exit, or a staggered shared-element morph; the raw API is enough for a crossfade. Motion layout animations, not view transitions, for in-page UI that must stay interruptible. Group by direction: an element on both sides that moves differently from the rest gets its own fade layer.

## `@starting-style`

- Applies only on the first style update after the element goes from not rendered to rendered, or from `display: none` to displayed. It is an entry-only hook.
- The block targets the state the element transitions into, holding the starting values, not the hidden selector.
- `content-visibility: hidden` behaves like `display: none` here, and keeps the layout box, so the element stays measurable.
- Without support, the element appears without a fade. That is a degradation, not a break.

## Generating a `linear()` curve

- Don't hand-write control points. Export the sampled curve from Motion, or paste a spring config into a linear-easing generator.
- 15 to 25 points is enough for a UI-scale spring. Fewer looks faceted; more makes the value unwieldy.
- A `linear()` curve is a fixed timeline. If something interrupts it, it can't carry the current velocity, the same limit as `@keyframes`. Interruptible motion needs a JS spring.
