---
name: gsap-motion
description: Use when adding a timed animation or sequence (hero entrance, state feedback, scroll-linked scene) with GSAP. Covers install, matchMedia for reduced motion, ScrollTrigger, and cleanup. Run inside the motion-workflow skill.
---

# GSAP motion

## Install
- Bundler: `npm install gsap`, then `import gsap from "gsap"` (and `import { ScrollTrigger } from "gsap/ScrollTrigger"; gsap.registerPlugin(ScrollTrigger)`).
- Plain HTML: copy `node_modules/gsap/dist/gsap.min.js` (+ `ScrollTrigger.min.js`) into the site and load with `<script defer>`; self-hosting avoids a third-party request. Pin the version.
- Licence: GSAP is free for commercial use under its standard licence (check gsap.com/licensing for the current terms before shipping).

## Pattern: always behind matchMedia
```js
const mm = gsap.matchMedia();
mm.add("(prefers-reduced-motion: no-preference)", () => {
  gsap.from(".reveal", { y: 24, opacity: 0, duration: 0.6, ease: "power2.out" });
  // return a cleanup fn if you add listeners
});
// when the view/component is removed: mm.revert();
```
- Keep the element visible in the initial CSS: `gsap.from` animates from a hidden state only when motion is allowed, so reduced-motion users and no-JS users see everything at once.
- In React, create the context inside the effect and call `mm.revert()` in the cleanup.
- Durations: UI feedback 0.15–0.25s; hero sequences 0.6–0.9s; ease-out (`power2.out`, `power3.out`).
- Never delay the main call to action behind an animation.

## ScrollTrigger
- Register once. Use `scrub` for scroll-linked movement (parallax) and `once: true` for one-off entrances.
- One update loop only: if Lenis is present, drive it from `gsap.ticker` (see `lenis-smooth-scroll`) and remove any custom requestAnimationFrame scroll loops.
- Call `ScrollTrigger.refresh()` after fonts/images change layout.
- On a static site, load GSAP/ScrollTrigger/Lenis after the `load` event (idle callback), and skip them entirely when `prefers-reduced-motion: reduce`. Keep above-the-fold entrances in CSS so they don't wait for the library. Measured: Lighthouse performance 96 → 100, LCP 2.4 s → 1.1 s.
- Measure before adding font preloads: on this site preloading two self-hosted fonts made mobile LCP worse (2.1 s → 2.6 s) because they competed with the page on slow 4G; `font-display: swap` without preload was better (CLS 0.003).
- Anything a library animates must be visible in plain CSS: use `gsap.from()` so that no-JS and failed downloads show the final state.

## Expected check
The element enters once, stays readable and leaves no empty gap. With reduced motion on, content appears immediately.
