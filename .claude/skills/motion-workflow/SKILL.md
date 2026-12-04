---
name: motion-workflow
description: Use when asked to add, improve or review animation or scrolling on a website. Runs the one-change-at-a-time motion workflow (brief, at most three interventions, browser checks, before/after comparison) and decides which of GSAP, Lenis or React Bits fits. Based on the guide "Dai movimento al tuo sito" by @simonestavolo.ai.
---

# Motion workflow

Content and hierarchy come first. Motion can improve feedback and continuity; it never fixes a confusing layout.

## Tools and their roles
| Tool | Concrete role | Skill |
|---|---|---|
| GSAP | Timing, sequences, element animation | `gsap-motion` |
| Lenis | Smooth scrolling, sync with scroll | `lenis-smooth-scroll` |
| React Bits | Animated React components | `react-bits-components` |
| 21st.dev | Optional extra components, judged one by one | (licence + deps check first) |

Libraries are code that ships in the site; skills are instructions. Installing a library is not enough: integrate it and verify it.

## 1. Brief before dependencies
- Read the project's stack, package manager and design system (BRAND.md, tokens).
- Save a working version first (commit).
- Write the brief: one animation = [element and action]; purpose = orient, show a state, or guide reading.
- Propose the simplest solution. Keep text, navigation and business logic unchanged.
- Plan prefers-reduced-motion and cleanup when the page/component is removed.
- Do not install overlapping libraries without a reason. Check what is already animating before adding anything.

| If the site is… | Path |
|---|---|
| Plain HTML / JavaScript | GSAP and Lenis work without React (self-host the dist files or use the bundler). |
| React / Next.js | Use the component lifecycle; browser code stays on the client. |
| Already animated | Inventory existing loops (rAF, CSS, libraries) before adding more. |

Start the project, note a working local URL, take desktop and phone screenshots as the "before".

## 2. Interventions
Propose at most three, each with a clear purpose:
| Decision | Reasonable example |
|---|---|
| Entrance | A short hero movement that never delays the CTA. |
| Feedback | A perceptible state change, with text as well as colour. |
| Scroll | A passage that clarifies a story's progression. |
| Avoid | Continuous effects on every section, or text that is hard to read. |

Implement ONE, check the browser, then the next.

## 3. Quality checks (each intervention)
| Test | Check |
|---|---|
| Phone | No clipping or overflow; controls reachable. |
| Keyboard | Visible focus, coherent order; anchor links still land correctly. |
| Reduced motion | All content visible with no animation. |
| Page change / re-init | No duplicated listeners, tickers or instances. |
| Variable content | Long text and late images do not break layout. |
| Performance | Compare load and smoothness before/after (Lighthouse + real device if possible). |

If a defect appears: isolate the last effect; check imports, ScrollTrigger registration, cleanup, and that init runs in the browser ("window is not defined" = server-side init).

## Final criterion
Keep an animation only if it makes content, action or state clearer. If it only adds waiting and load, simplify or remove it. Show the before/after comparison and the remaining problems.

Sources: gsap.com docs, gsap.com/docs/v3/GSAP/gsap.matchMedia(), github.com/darkroomengineering/lenis, reactbits.dev, 21st.dev.
