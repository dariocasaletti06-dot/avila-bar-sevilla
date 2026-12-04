# Ávila Bar: improve-and-check passes 10–50
Passes 1–9 in the previous round (Lenis/ScrollTrigger, deferred loading, CSS hero entrance, map pin, contrast, map height, hours panel, robustness, regression).

| # | Focus (skill check) | Finding | Change |
|---|---|---|---|
| 10 | Variable content: 320px phone | no overflow, no clipping, tap targets ok | none |
| 11 | 360px phone | clean | none |
| 12 | Tablet 768/1024 | clean | none |
| 13 | Wide screens 1920/2560 | sticker stays aligned under nav "Llamar" button at every width (measured) | none |
| 14 | Landscape phone 844×390 | CTAs visible in first screen | none |
| 15 | Variable content: browser text size (200%) | all font sizes were px, so browser text-size settings were ignored | font sizes → rem (identical at default; pixel-diffed) |
| 16 | Large text stress (125/150/200%) | long review word, hours clock, call/address buttons overflowed; title broke mid-word; nav logo wrapped; sticker covered buttons | word breaking, scalable clock, wrapping buttons, words kept whole, hero grows with content, sticker offset in rem |
| 17 | Keyboard: focus visible on every tab stop | 15/15 outlined | none |
| 18 | Feedback: hover/press states | hover lift "stuck" after a tap on phones | hover effects only on devices that hover; press feedback kept |
| 19 | Feedback: copy address for screen readers | "¡Copiada!" was visual only | polite live status "Dirección copiada" (and the address if copying fails) |
| 20 | Headings outline | 4 dishes were h4 under "Patacones" | h4 → h3, same look |
| 21 | Tap targets | only inline text links <44px (exempt; all ≥24px) | none |
| 22 | SEO / facts in structured data | JSON-LD said "acceptsReservations: false" — not in the Google listing (invented) | removed |
| 23 | Search title | title didn't say what the place is | "Ávila Bar · Restaurante venezolano en Sevilla" |
| 24 | Icons | no apple-touch-icon (blank tile when saved to home screen) | 180×180 icon from the favicon |
| 25 | HTML validator (html-validate) | phone numbers could break across lines; aria-label on a plain div ignored; trailing spaces | non-breaking spaces in phone, role="group", cleanup (inline per-letter styles kept on purpose) |
| 26 | Design tokens | 5 colours hardcoded outside tokens | moved to tokens (pixel-identical) |
| 27 | Fonts / privacy | fonts loaded from Google servers (visitor IPs sent to Google; GDPR risk in the EU) + 2 extra connections | self-hosted latin subset (50 KB, OFL licence); zero third-party requests; pixel-identical |
| 28 | Performance: Lighthouse mobile profile (slow 4G) | 99; the 0.7 KB Lenis stylesheet blocked first paint by ~150 ms | inlined into the main styles |
| 29 | Performance: main thread | scroll-state check forced an early layout (51 ms on slow CPU) | moved to next frame, throttled to 1×/frame |
| 30 | Re-init: resize across breakpoint ×5 | tickers 2→2, triggers 7→7, Lenis one instance | none |
| 31 | Rotation / parallax after resize | identical to a fresh load | none |
| 32 | Print | 5 pages; fixed nav printed over content on every page; light text faint | print stylesheet: 4 clean pages, dark text, no scenery/nav/bar, cards don't split (caught & fixed my own regression: print had hidden the first sentence of a review) |
| 33 | Windows high-contrast (forced colours) | buttons lost their shape (looked like plain text) | system-colour borders in that mode |
| 34 | Dark mode | brand needs no dark theme; phone browsers' auto-dark could muddy the illustrations | declared light-only colour scheme |
| 35 | Fact audit vs. the original Google listing | "de lo más pedido" / "Lo que más sale" claimed order data Google doesn't show (empanadas are actually mentioned more than arepa); Joy's review lost its ⭐️⭐️⭐️⭐️⭐️ despite "copiadas tal cual"; the PEPITO text is a visitor update, not a dated review | note → "empieza por la arepa" (a suggestion, no claim); heading → "Lo que más gusta"; lead names Google's "popular" label; stars restored; attribution → "Un visitante · Comentario en Google Maps" |
| 36 | Spanish proofreading | "Algún día o en festivos" (mixed singular/plural) | "Algunos días o en festivos" |
| 37 | Reviews verbatim (character-by-character vs listing) | 3/3 exact | none |
| 38 | Fact consistency (phone, address, hours, price in page, links, JSON-LD, meta) | all consistent | none |
| 39 | Rhythm: section spacing | 112px desktop / 56px mobile on every section | none |
| 40 | Typography: one-word last lines | 3 on desktop, 5 on mobile | text-wrap: pretty + one non-breaking space → 0 desktop, 2 mobile (both inside verbatim reviews, left alone) |
| 41 | Decorative graphics & screen readers | all SVG decoration aria-hidden, no images without alt | none |
| 42 | Broken/old links | GitHub's generic "File not found" page | branded 404 with way back, call and directions (noindex) |
| 43 | Sitemap | lastmod stale | updated (robots.txt in a subfolder is ignored by crawlers on a project site — harmless, noted) |
| 44 | External links | 5/5 open in a new tab with rel=noopener | none |
| 45 | No JavaScript (after all changes) | no text hidden | none |
| 46 | Slow 3G (400 kb/s, 4× CPU) | name, phone and directions visible in the first captured frame (≤1 s); full load 5.0 s | none |
| 47 | Scroll smoothness during Lenis scroll | 60 fps (p95 16.7 ms), 0 frames >33 ms, 0 long tasks, also with 4× slower CPU (headless; a real low-end phone may differ) | none |
| 48 | Reduced motion (visual) | 0 animations, no motion library downloaded, pin/notes in final place | none |
| 49 | Full regression | found 2 real bugs: (a) links to a section (#visitanos…) landed near the top of the page — Lenis froze the browser's half-finished jump (timing race exposed by faster local fonts); first fix then yanked readers back to the anchor on phone rotation; (b) font preloads made mobile LCP worse (A/B: 2.3–2.6 s vs 1.4–2.1 s) | deep links land exactly (32/32 loads at 72 px), only on first start; preloads removed. Then everything green: no errors/overflow at 320–2560 px and 150% text; 160/160 contrast; Lighthouse mobile 99–100 ×3 |
| 50 | Live site verification | all files served; branded 404 works; 0 third-party requests; deep links land at 72 px (6/6); motion, pin, reduced motion all pass; Lighthouse mobile 100/100/100/100, LCP 1.3 s, CLS 0.003 | none |
