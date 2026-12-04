---
name: lenis-smooth-scroll
description: Use when a site would genuinely benefit from smooth scrolling (for example to steady scroll-linked parallax). Covers Lenis setup, GSAP ScrollTrigger sync, reduced motion, anchors and how to back out. Run inside the motion-workflow skill.
---

# Lenis smooth scroll

Add it only if smooth scrolling serves the project. Never run more than one update loop.

## Install
- Bundler: `npm install lenis`, then `import Lenis from "lenis"; import "lenis/dist/lenis.css";`
- Plain HTML: copy `node_modules/lenis/dist/lenis.min.js` and `lenis.css` into the site (UMD exposes `window.Lenis`). Pin the version. Licence: MIT.

## Basic setup (no GSAP)
```js
const lenis = new Lenis({ autoRaf: true, anchors: true });
// when the view is removed: lenis.destroy();
```

## With GSAP ScrollTrigger (the README integration)
```js
const lenis = new Lenis({ anchors: true }); // NO autoRaf here
lenis.on("scroll", ScrollTrigger.update);
gsap.ticker.add((time) => lenis.raf(time * 1000)); // ticker gives seconds, raf wants ms
gsap.ticker.lagSmoothing(0);
```

## Rules
- Instantiate only in the browser.
- prefers-reduced-motion: do not create Lenis at all; native scroll stays.
- Leave touch devices on native scroll (default `syncTouch: false`).
- Lenis `anchors: true` already honours CSS `scroll-padding-top`: do not also pass a negative `offset`, or a fixed header's height is counted twice (measured: section landed at 144px instead of 72px).
- Deep links (page opened at `#section`): if Lenis starts while the browser is still doing its own (CSS smooth) jump, Lenis freezes the half-finished position. Before creating Lenis, scroll instantly to the target minus `scroll-padding-top`, then re-apply with `lenis.scrollTo(y,{immediate:true,force:true})` one frame later. Do it only on the FIRST init: `gsap.matchMedia` re-runs on breakpoint changes (phone rotation) and would yank the reader back to the hash. Test: 30+ loads per anchor; all must land at the same offset.
- Test anchor links (nav), sticky/fixed headers (scroll-padding / `anchors: { offset }`), menus, modals (`data-lenis-prevent` on scrollable panels) and keyboard scrolling (Space, PageDown, arrows).

## If scrolling gets worse
Remove the last integration and check the page with native scroll first. Look for duplicate instances, double loops and containers with their own overflow.
