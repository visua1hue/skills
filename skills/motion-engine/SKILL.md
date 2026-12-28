---
name: motion-engine
description: "Motion judgment and motion mechanics in one: the values, when to use them, and how to run them without dropped frames. Load when adding, prototyping, reviewing or debugging animation or motion."
---

# Motion Engine

Rules for deciding whether and how UI animates, and for shipping it without dropped frames or worse Core Web Vitals. Values: `references/motion-values.md`. WebGL: `references/frame-limits.md`.

## Every decision

- **No approximated values.** Curves, durations, scales and spring settings come from the values file. Never substitute a familiar-looking guess.
- **Extend the project's motion tokens.** If the project has easing or duration tokens or a `DESIGN.md`, use them. A parallel set is a defect. JavaScript reads tokens with `getComputedStyle`, never hardcodes them.
- **One motion language.** Elements that do the same job move the same way across the product. Look at its existing motion first, but don't copy motion that breaks a rule here.
- **Details compound invisibly.** A user who never notices a single one is the goal. Motion that draws attention to itself has failed, except at the rare tier.
- **Make the call.** One recommendation, the reason in one line, then the prototype. No menu of options in text.

## When to animate

- **Frequency decides.**
  - 100+ times a day (keyboard shortcuts, command palette): no animation.
  - Tens of times a day (hover effects, list navigation): remove or cut it down.
  - Occasional (modals, drawers, toasts): standard animation.
  - Rare or first-time (onboarding, celebrations): delight is allowed.
- Keyboard-initiated actions never animate.
- Count events the system produces, not only user actions. Items a live log or feed inserts several times a second appear without motion.
- New content inserted above the reading position pushes the line out from under the user, animated or not. Hold the scroll position, or collect new items behind a static "N new" control.
- **Every animation has a purpose** it can name: spatial consistency (a toast leaves the way it came, so swipe-to-dismiss is obvious), state indication (a morphing button shows the state changed), feedback (a press scales down to confirm the input), preventing a jarring change (nothing pops in or out), explanation (marketing motion that shows how a feature works), or delight, only at the rare tier. "It looks cool" is not a purpose on frequent UI.
- Data the user reads or acts on never moves for style.
- A toggle, tab or icon never animates into its default state on first render. Motion on load is for intentional entrances.
  - CSS transitions don't fire if the state is in the initial HTML. Setting it in an effect after mount triggers them.
  - `@starting-style` and keyframes do run on first render. Don't use them for a control's default state.
  - In Motion, `initial={false}` on the `AnimatePresence` around a state swap. Never around an intentional entrance such as a staggered hero.
- Load animations in a client-routed app reinit on the router's post-navigation event. A view the user returns to many times a day shows its final state instead.

## Easing and duration

- Entering or exiting: `--motion-ease-out`. Moving or morphing on screen: `--motion-ease-in-out`. Hover and color: `--motion-ease-standard`. Constant motion (marquee, progress bar) and scroll-linked: `linear`. CSS keywords are too weak; use the tokens.
- Never `ease-in` on UI. The slow start falls on the moment the user watches most, so a 300ms `ease-in` dropdown feels slower than the same 300ms on `ease-out`.
- Exits use `ease-out` too. The common pairing of exits with `ease-in` is not used here.
- The user waits through every UI animation. Product UI stays under 300ms, with two exceptions:
  - A drawer runs up to 500ms, only on `--motion-ease-drawer`. That curve covers most of the travel in the first third, so the response shows at once. On any other curve a drawer stays under 300ms.
  - A page or full-view change runs 250 to 400ms, because it moves the whole view. Long end for rare large moves, short end for navigation repeated all day.
- Marketing and explanatory motion is watched, not waited through, and can run longer.
- Speed shapes how fast the app seems, apart from real load time. A faster spinner makes the same load feel shorter, a 180ms select feels more responsive than a 400ms one, and `ease-out` at 200ms feels faster than `ease-in` at 200ms because movement shows at once.
- Slow where the user decides, fast where the system responds, as in hold-to-delete below.

## How it leaves

- The way it entered: same edge, same path.
- Shorter and smaller: half to three quarters of the enter duration, a small fixed offset such as 12px, not the element's full height.
- Slide fully out only where the destination means something, such as a drawer closing or a card returning to its list.
- Remove it with no exit when the motion adds no information.

## Component feel

- **Press.** `scale(var(--motion-scale-press))` (0.97) on `:active`. A disabled button never scales.

  ```css
  .button { transition: transform var(--motion-dur-fast) var(--motion-ease-out); }
  .button:not(:disabled):active { transform: scale(var(--motion-scale-press)); }
  ```

- **Entry never starts from `scale(0)`.** Start from `opacity: 0` plus the per-component scale in the values file. A large surface travels far in pixels, so it starts closer to 1.
- **Origin at the trigger.** `transform-origin: var(--radix-popover-content-transform-origin)` in Radix, `var(--transform-origin)` in Base UI. Modals stay centered; no trigger anchors them.
- **Tooltips.** Delay the first one. Once one is open, adjacent tooltips open with no delay and no animation (`.tooltip[data-instant] { transition-duration: 0ms; }`).
- **Transitions over keyframes** for anything triggered rapidly, such as toasts and toggles. A transition retargets mid-flight; keyframes restart from zero.
- **Blur mask.** A crossfade that looks off at every easing gets `filter: blur(2px)` during the swap, so two overlapping objects read as one. Never above 20px.
- **Tabs.** Duplicate the tab list styled as active, clip the copy with `clip-path: inset()` to the active tab, and animate the clip. One shape slides under the labels instead of N color transitions.
- **Hold-to-delete.** An overlay goes from `clip-path: inset(0 100% 0 0)` to `inset(0)` over 2s linear on `:active`, snaps back in 200ms on release, with press scale on the button.
- **Timers pause when the tab is hidden.** A toast that keeps counting in a background tab is gone when the user comes back. Pause on `visibilitychange`, resume on return.
- **Play-once reveal.** A `view()` timeline reverses on scroll up. For a reveal that stays, use `IntersectionObserver` and unobserve after the first hit, slightly before the element is fully in view.
- **Theme switch.** Where colors have transitions, every one fires at once on the switch. Insert `*,*::before,*::after{transition:none!important}`, apply the theme, read `document.body.offsetHeight`, and remove the override after two nested `requestAnimationFrame` calls. Do the same on the `prefers-color-scheme` change event. `next-themes` ships this as `disableTransitionOnChange`.

## Springs

- Springs for anything the user can grab, flick or interrupt. Duration and easing for everything else, including enter, exit, hover and state changes.
- Think in Motion's `visualDuration` and `bounce`, not mass, stiffness and damping. Values are in the values file.
- Bounce is earned by momentum. Overshoot on a flicked card feels physical; on a menu that appears with no gesture behind it, it feels wrong. Rare delight moments are the one exception.
- A spring that runs once without interruption ships as CSS `linear()` (`--motion-ease-spring`). One that must keep its velocity when interrupted needs a JS spring.
- A spring that follows live input (`useSpring`, drag) runs on the main thread every frame, per element. Springs started by `animate()` on `transform` or `opacity` are hardware accelerated where the browser supports it (Motion docs).

## Performance

- **Three property groups**, from Motion's performance tier list:
  - Compositor: `transform`, `opacity`, non-blur `filter`. The GPU moves finished layers, with no layout and no paint. Animate these.
  - Conditional: `clip-path`, blur, color, `box-shadow`. Cheap for one short change, a repaint on every frame when continuous. Rules below.
  - Main thread: geometry (`width`, `height`, `margin`, `padding`), position (`top`, `left`, `inset`), `outline`. Layout or paint on every frame. Never animate them; use `transform` instead. stylelint-high-performance-animation catches them and `transition: all`.
- Conditional properties, cheap only for short one-off changes:
  - `clip-path` is fine for reveals and state changes. Updating it every frame during a drag repaints every frame; transform a clip wrapper instead.
  - `filter: blur()` and `backdrop-filter` cost scales with radius and area. Under 20px, and skip it on constrained devices.
  - Color (`background-color`, `border-color`, `color`) is fine as a state transition of 200ms or less on one element. Long, looping or many-element color changes crossfade two layers with `opacity`.
  - `box-shadow`: put the second shadow on a pseudo-element and animate its `opacity`.
- **`will-change` fixes an observed problem**, never a default. CSS and WAAPI `transform` and `opacity` animations get a layer without it. Add it for per-frame JS style writes, or after seeing first-frame stutter or a 1px shift at the start or end. Name the property, set it at start, remove it at end. On `transform` or `filter` it also makes the element the containing block for `position: fixed` descendants.
- **Custom properties.** Updating one recalculates every element that inherits it, and Motion's tier list ranks an animated variable as paint-triggering even when it only feeds `transform`. During drag or scroll-linked motion, set `transform` on the element directly. Where a variable is needed, set it on the nearest element and register it with `@property` and `inherits: false`.
- **Height.** Never `height: 0` to `auto`. Use `scaleY` with `transform-origin: top`, `clip-path: inset()`, or `translateY` inside a clip wrapper. An accordion is the one exception: animate to a measured height, about 200ms.
- **Entry.** `@starting-style`, with `transition-behavior: allow-discrete` on `display`, replaces the `useEffect(() => setMounted(true))` pattern.
- **Hover gate.** Hover motion goes inside `@media (hover: hover) and (pointer: fine)`, or a tap on touch leaves the hover state stuck. Press-precision UI (small drag handles) goes behind `pointer: fine` alone. A breakpoint misses a touchscreen laptop with a mouse.
- **Scroll-driven.** `animation-timeline: view()` inside `@supports` and the `no-preference` query, `linear` timing, ranges from `--motion-range-*`. The `IntersectionObserver` or Motion `inView()` fallback loads only when `CSS.supports("animation-timeline: view()")` is false.

## Load

- **Hidden state in the `from` keyframe**, never in a base rule. If the animation never runs (reduced motion, an unsupported browser, a failed script), the content is visible.

  ```css
  @media (prefers-reduced-motion: no-preference) {
    .hero-copy {
      /* `both` holds `from` through any delay; with no `to`, it ends at the element's own styles */
      animation: motion-fade-up var(--motion-dur-slow) var(--motion-ease-out) both;
    }
  }
  @keyframes motion-fade-up {
    from { opacity: 0; transform: translateY(var(--motion-dist-md)); }
  }
  ```

- **CSS first.** A load animation is a CSS keyframe animation that starts at first paint. No script, no wait.
- **Never animate the LCP element.** Chromium excludes elements at `opacity: 0` from LCP candidates ([web.dev](https://web.dev/articles/lcp)), so a hero image or headline that fades in records LCP when the fade shows it, not when it loaded. Keep the largest above-the-fold element static.
- **JavaScript only where CSS can't express it**, such as values computed at runtime or chained steps, and only for content not visible at first paint. Wait for `document.fonts.ready` and first contentful paint, then run through WAAPI.

## Reduced motion

- Fewer and gentler, not zero. Keep opacity and color changes that aid comprehension. Remove movement, scale and blur.
- Author it opt-in. The fade applies to everyone; movement goes inside `prefers-reduced-motion: no-preference`. Nothing has to be undone under `reduce`, and a browser that doesn't know the query gets the static version.

  ```css
  .popover { transition: opacity var(--motion-dur-base) var(--motion-ease-out); }
  .popover[data-starting-style], .popover[data-ending-style] { opacity: 0; }

  @media (prefers-reduced-motion: no-preference) {
    .popover { transition-property: opacity, transform; }
    .popover[data-starting-style], .popover[data-ending-style] { transform: scale(var(--motion-scale-sm)); }
  }
  ```

- JavaScript ignores the CSS query. Check `matchMedia("(prefers-reduced-motion: reduce)")` or use `<MotionConfig reducedMotion="user">`. Skip load animations; interactive ones run opacity only.
- Stagger never blocks interaction. 30 to 80ms between items, capped at 6 to 8; the rest enter together.

## Device scaling

- Separate from reduced motion, and the two stack. On low-power devices cap stagger group size and concurrent springs, skip parallax layers, shrink or drop blur. Treat mobile as a class-level cap, not a per-animation benchmark.
- WebGL fails instead of dropping frames. Gate it by device and network tier: `references/frame-limits.md`.

## Gestures

- Dismiss on flick velocity (distance over elapsed time), not distance alone.
- Past the natural limit, add friction that increases. No hard stop.
- `user-select: none` for the duration of a drag, or a fast drag selects surrounding text.

## View transitions

- **Navigation-level only.** Route changes, list to detail, a list that reorders or filters. A view transition can't be interrupted, a second one skips the first, and the snapshots block clicks. Anything hovered, dragged or toggled rapidly gets a transition or spring that retargets.
- **Pick the transition by what the user keeps.** The user follows one element into the next view: morph that element. Nothing carries over: crossfade. Neither applies: no transition.
- **A slide needs an axis the user already knows**: a parent-to-child step, or a position in an ordered list. Siblings such as tabs have no axis, so they crossfade or switch at once.
- **Morph what the user tracks**, such as a hero image or a title, not everything present on both sides.
- Duration `--motion-dur-slow`, easing `--motion-ease-in-out`.
- Direction comes from transition types and `:active-view-transition-type()`, not classes swapped from script.
- Traps and fixes for naming, cross-document, morph quality, focus and reduced motion: `references/view-transitions.md`.

## Prototype

Every new or retuned animation gets an interactive prototype, the working target the shipped version has to match. If the rules above rule the animation out, build none.

- **Use the real component** and its real trigger, behind a development-only switch. Build a standalone HTML file only when there is no app to run it in. A video or a self-playing loop is not a prototype.
- **Offer two or three ideas, recommend one.** They differ in where the motion starts, its path, or the order the parts arrive, not only in curve or speed. The recommended one fits the product's existing motion.
- **Natural and fluid, every idea.** It responds at once, slows into place, and reverses smoothly mid-flight. Check it in slow motion.
- **Let the user test it**: replay, slow motion, reduced motion, no animation, a few controls, and a button that copies the choice with its values.
- **Don't wait for a pick.** Build the recommended idea into the component and hand over the prototype with it. After the pick, ship the same values as tokens and remove the rest.

## Review

- One finding per issue, as Before, After, Why:
  - Before: `ease-in` on dropdown. After: `var(--motion-ease-out)`. Why: `ease-in` delays the moment the user watches most.
- Delete the animation first, reduce it second, tune easing and origin after that.
- Asked what could animate: report candidates, don't implement them. Each passes frequency, a named purpose, a duration inside budget, and no motion on data being read, with exact values. If nothing passes, say so.
- Prove performance with a trace: Chrome DevTools MCP `performance_start_trace` and `performance_stop_trace`, plus `lighthouse_audit` for load.
