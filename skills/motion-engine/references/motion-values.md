# Easing and duration values

The only place motion values live. Prose and code elsewhere use the tokens. If the project has a `DESIGN.md` or an equivalent design system file, its motion values win; the token names below are the vocabulary to extend.

## Tokens

```css
:root {
  /* Timing */
  --motion-dur-fast: 120ms;
  --motion-dur-base: 180ms;
  --motion-dur-slow: 300ms;
  --motion-dur-long: 600ms; /* marketing and explanatory motion only, never product UI */

  /* Easing. Reference tokens, never inline keywords. `standard` equals the `ease` keyword */
  --motion-ease-standard: cubic-bezier(0.25, 0.1, 0.25, 1);
  --motion-ease-out: cubic-bezier(0.23, 1, 0.32, 1);       /* strong ease-out for UI */
  --motion-ease-in-out: cubic-bezier(0.77, 0, 0.175, 1);   /* on-screen movement */
  --motion-ease-drawer: cubic-bezier(0.32, 0.72, 0, 1);    /* iOS-like drawer curve */

  /* Spring approximations. cubic-bezier overshoots once but can't settle; for real spring motion use --motion-ease-spring */
  --motion-spring-bounce: cubic-bezier(0.34, 1.56, 0.64, 1); /* overshoots: only after a gesture (flick, drag release) */

  /* linear() sampled from a real spring: overshoot and settle, one-shot only */
  --motion-ease-spring: linear(
    0, 0.009, 0.035 2.1%, 0.141, 0.281 6.7%, 0.723 12.9%, 0.938 16.7%,
    1.026, 1.089 22.3%, 1.102, 1.099 24.4%, 1.09 25.9%, 1.035 31.3%,
    1.007 36.2%, 0.999 40.5%, 0.995 44.1%, 0.998 52.8%, 1
  );

  /* Distance */
  --motion-dist-sm: 10px;
  --motion-dist-md: 30px;
  --motion-dist-lg: 60px;

  /* Scale */
  --motion-scale-press: 0.97; /* :active press feedback */
  --motion-scale-sm: 0.95;    /* entry start: popover, dropdown, menu */

  /* Scroll animation ranges */
  --motion-range-default: entry 10% cover 30%;
  --motion-range-slow: entry 10% cover 50%;
  --motion-range-late: entry 40% cover 60%;
}
```

Generate a new `linear()` curve from a spring simulator (Motion's spring export, linear-easing-generator). Never hand-write the points. 15 to 25 points is enough for a UI-scale spring.

Entry start scale per component: popover, dropdown and menu `0.95`, tooltip `0.97`, modal `0.96`.

## Natural motion

Reuse the product's curve where it has one for that kind of element. Otherwise adjust the closest token by these rules:

- **It lands at zero speed.** The second control point has y 1. Any lower and the element stops dead at the end.
- **Something that appears starts fast** and covers half the distance in about the first 15% of the time. A large surface starts more gently than a small menu.
- **Something already on screen starts gently.** The first control point has y 0, and it slows down at least as long as it speeds up.

## Durations

- Button press feedback: 100 to 160ms, `--motion-dur-fast`.
- Tooltips, small popovers: 125 to 200ms, `--motion-dur-fast` or `--motion-dur-base`.
- Dropdowns, selects: 150 to 250ms, `--motion-dur-base`.
- Modals: 200 to 300ms, `--motion-dur-slow`.
- Drawers, on `--motion-ease-drawer` only: up to 500ms, set per drawer.
- Page and full-view changes: 250 to 400ms, `--motion-dur-slow`.
- Marketing, explanatory: can be longer, `--motion-dur-long`.
- Exits: half to three quarters of the enter duration.
- Hold-to-delete: 2s linear fill, 200ms `--motion-ease-out` release.
- Stagger: 30 to 80ms between items, group capped at 6 to 8.

## Springs

Motion's `{ type: "spring", visualDuration, bounce }`. The 300ms UI budget applies to `visualDuration`.

- Default (move, resize, settle into place): `bounce: 0`, 0.2 to 0.3s.
- After momentum (flick, throw, drag release): `bounce` 0.1 to 0.3, 0.2 to 0.3s.
- Rare delight moment: `bounce` up to 0.3, can run longer.
