# GAPTCHA design

How GAPTCHA looks as built, for agents making visual changes. [DECISIONS.md](DECISIONS.md) outranks this file. Update this file in the same commit as any visual change.

## Overview

"The marker is the page" (DECISIONS.md, 2026-11-24): the first screen sits inside the printed AR marker's thick black frame, and the marker's black triangle is the "Scan a marker" button. Black on white with one green, taken from the AR arrow, and huge extra-condensed display type. It is not a rounded, shadowed app UI and has no dark mode (`color-scheme: only light`). The camera page (`play.html`) is the exception: a full-screen camera with a near-black panel at the bottom.

## Colors

| Name | Hex | Role | Source |
| --- | --- | --- | --- |
| `--color-ink` | `#000` | Text, marker frame, triangle, primary button, the "Did I win?" band | `public/css/styles.css` |
| `--color-paper` | `#fff` | Page background, text on black | `public/css/styles.css` |
| `--color-green` | `#10a63c` | Hover fill, figcaption tags, primary button on the black band, scan dots on the map. Text only when huge | `public/css/styles.css` |
| `--color-green-ink` | `#0b6e28` | Focus ring, pressed triangle, map arrows and dot outlines: green dark enough for lines and small text on white | `public/css/styles.css`, `public/js/embed-demo.js`, `public/js/home.js` |
| `--panel` | `#111` | Camera page bottom panel | `public/css/play.css` |
| `--ink` / `--accent` (play) | `#fff` / `#10a63c` | Panel text / panel links and focus | `public/css/play.css` |
| AR arrow | `#10a63c` | The 3D cone and shaft on the marker | `public/play.html` |

Green is rationed to interaction (hover, focus, pressed) and to the AR arrow and its map echoes. Everything at rest is black and white; the only green at rest is the figcaption tags, the primary button on the black band, and the map dots.

## Typography

| Role | Font | Size | Weight | Line height | Where |
| --- | --- | --- | --- | --- | --- |
| Hero title | Anybody, stretch 50% | `clamp(4rem, 1rem + 13vw, 10rem)` | 900 | 0.82 | `.hero h1` |
| Find/Scan/Win words | Anybody, 50% | `clamp(4.5rem, 1rem + 22vw, 11.25rem)` | 900 | 0.8 | `.steps-words` |
| Section heading | Anybody, 50% | `clamp(3.5rem, 9vw, 7rem)`; on the black band `clamp(5rem, 13vw, 12rem)` | 900 | 0.9 (0.85 on the band) | `.section-heading` |
| Page heading (about, 404) | Anybody, 50% | `clamp(4rem, 12vw, 10rem)` | 900 | 0.85 | `.page-head h1` |
| Triangle button label | Anybody, 60% | `clamp(1.5rem, 2.8vw, 2.75rem)` | 800 | 1 | `.hero-play` |
| Hunter feed rows | Anybody, 55% | `clamp(1.75rem, 5.2vw, 5rem)`; at 1000px+ `clamp(3rem, 4.4vw, 4.25rem)` | 800 | 1.02, fixed 3 lines (2 at 1000px+) | `.feed-giant .hunter-feed li` |
| Share links | Anybody, 60% | `clamp(1.75rem, 4vw, 3rem)` | 800 | inherited | `.share-links` |
| Body | Archivo | 1.125rem | 400 | 1.5 | `body` |
| Hero lede | Archivo | `clamp(1.125rem, 1.6vw, 1.375rem)` | 400 | 1.35 | `.hero-lede` |
| Buttons | Archivo | 1.125rem | 700 | 1.3 | `.button, button` |
| Footer, notes | Archivo | 1rem | 400 | 1.5 | `.site-footer`, `.simulated-note` |

Both fonts are self-hosted, trimmed variable woff2 in `public/fonts/` (Anybody wdth 50-60, wght 800-900; Archivo wght 400-700), `font-display: swap`. Widen the trimmed ranges (README) before using a weight or width outside them. Fallbacks: "Arial Narrow" for display, Helvetica/Arial for text.

## Layout

- Content column: `.container` max 1280px, side gutter `clamp(16px, 4vw, 48px)`.
- Marker frame (`.hero`, `.page-head`): border `clamp(18px, 3.2vw, 44px)` black, padding `clamp(16px, 4vw, 48px)`, margin centers it on the 1280px column, so at 2560px the frame stays 1280px wide with white either side. Hero height `min(100svh - 2rem, 900px)`.
- Spacing scale: 0.5, 1, 1.5, 2, 4rem (`--space-1` to `--space-5`); sections 4rem apart, 6rem at 750px+.
- Embedded demo (`?embed` or framed): only `#demo` shows (the hero's h1 stays for screen readers, visually hidden), filling the frame at `100dvh` without growing; the feed fades out at the bottom.

## Responsive behavior

All widths are plain `@media` queries in `public/css/styles.css`; there are no container queries or JS width checks. Display type scales fluidly with `clamp()` between breakpoints (see Typography).

- **Breakpoints**
  - `max-width: 699px` (lines 136, 214, 262, 402), the phone layout: the hero turns into one column (title, nav as a wrapping row, lede, then the triangle at `min(72vw, 320px)`), the frame margin drops to 0.5rem, the three step photos go to 40vw and all sit behind their words one per corner, their captions become screen-reader only, and the about/404 header stacks its nav under the home link.
  - `min-width: 550px` (lines 363, 389): the embedded demo puts the map beside the text (map 480px tall instead of 320px).
  - `min-width: 750px` (lines 44, 287, 320): sections 6rem apart instead of 4rem, the "Did I win?" band goes two columns, the scan map grows from 340px to 460px.
  - `min-width: 1000px` (line 313): hunter feed rows get smaller (`clamp(3rem, 4.4vw, 4.25rem)`) and drop from 3 lines to 2.
  - `(orientation: landscape) and (max-height: 500px)` (line 222): phones on their side size the title by height (22svh) and the triangle to `min(34vw, 55svh)` so the button stays on the first screen.
  - Step photos load `sizes="(max-width: 699px) 40vw, clamp(150px, 28vw, 400px)"` from 500/800/1000w sources (`public/index.html`).
- **Phone (390 px) and 320 px**: home, about and the camera page all fit with no sideways scroll at 320, 390 and 1440 px (checked headless, 2026-12-08). The hero grid uses `minmax(0, 1fr)` so a wide fallback font can't push the nav and triangle off screen.
- **Wide (2560 px)**: content stays on the 1280px `.container`; the marker frame centers on the same column with a `calc((100% - 1280px) / 2)` margin, so white paper fills both sides. The black "Did I win?" band runs full width behind its 1280px column.
- **Touch**: buttons and share links have `min-height: 44px` (share links also `min-width: 44px`); hero nav links get 12px block padding and measure 44px+ tall. Hover colors only apply under `(hover: hover)` (lines 114, 202, 291), so a tap never leaves a stuck green fill. Inline text links in paragraphs are smaller, as body text.
- **Camera page** (`public/play.html`, `public/css/play.css`): the A-Frame/AR.js scene is pinned `position: fixed; inset: 0` with `overflow: hidden` on `html`, `body` and `main`, so AR.js's oversized camera canvas crops instead of scrolling; `body` is forced to `width: 100%` because AR.js writes the camera size onto it. The near-black panel is fixed to the bottom with `env(safe-area-inset-*)` padding and a 40rem text column. The viewport meta adds `minimum-scale=1`.

## Shapes and depth

Square everywhere: `border-radius: 0` on buttons, no radii elsewhere. Borders: the marker frame, 2px black on buttons. No shadows. The triangle is a `clip-path: polygon(100% 0, 100% 100%, 0 100%)` on `.hero-play::before`.

## Components

**Buttons** (`public/css/styles.css`; min height 44px, padding 0.75rem 1.5rem)

| Variant | Rest | Hover (hover devices only) | Pressed | Keyboard focus | Disabled |
| --- | --- | --- | --- | --- | --- |
| Default `.button`, `button` | White, 2px black border, black text | Green fill and border, black text | `scale: 0.97` | 3px `#0b6e28` outline, 3px offset | Not styled |
| `.button-primary` | Black fill, white text | Green fill and border, black text | `scale: 0.97` | Same | Not styled |
| Primary on the black band (`.win`) | Green fill, black text | White fill, black text (hover devices only) | `scale: 0.97` | Outline `#10a63c` | Not styled |
| Secondary on the black band | Transparent, white border and text | White fill, black text | `scale: 0.97` | Outline `#10a63c` | Not styled |
| Triangle `.hero-play` | Black triangle, white label | Green triangle, black label | `#0b6e28` triangle | Green triangle, black label, and the 3px `#0b6e28` outline around the whole square | n/a |

**Links**: black, underlined, offset 0.2em; focus 3px `#0b6e28` outline. Nav links get 12px vertical padding for a 44px target. Share links are min 44x44px. No hover style beyond the browser default. On the camera page, links are `#10a63c` on `#111`.

**Figure tags** (`.step figcaption`): green block, black bold text, 2px 8px padding, sitting 16px above the photo's top-left corner.

**Hunter feed**: giant display rows of fixed height so a new event shifts nothing; on the camera page only the newest two rows show.

**Maps** (Leaflet 1.9.4, OSM tiles, `public/js/home.js`, `public/js/embed-demo.js`): other hunters are white dots with a 2px black ring; your scans and demo scans are green `#10a63c` dots with a `#0b6e28` ring; demo arrows are `#0b6e28` 3px dashed `8 6`; the demo player is a black dot with a 3px white ring; the found checkpoint a 4px black ring, radius 18.

**Inputs**: none on the site.

## Motion

- Hover and color changes: 120ms `ease-out` (`--duration-hover`), 0s under reduced motion. Press scale: 60ms `ease-out`.
- Step photos drift up through the words as you scroll (`animation-timeline: view()`, linear; drift 60%, 90%, 50%). Allowed by DECISIONS.md 2026-11-24 as scroll-driven motion on a concept site. Only under `prefers-reduced-motion: no-preference` and where `animation-timeline` is supported; otherwise the photos sit still.
- Camera page: the AR arrow spins 5 degrees a frame until the checkpoint bearing is known, then snaps to it (`public/js/play.js`); it does not spin under reduced motion.
- Embedded demo: the hunter dot walks linearly between points over 1100ms (`public/js/embed-demo.js`); it jumps instead under reduced motion or `?simulate=fast`.
- Nothing on the home page animates on load.

## Do's and don'ts

- Do keep the first screen inside the black marker frame, with the triangle as the scan button (DECISIONS.md, 2026-11-24).
- Do use only white, black and the one green from the AR arrow (2026-11-24). Use `--color-green-ink` for lines and small text on white; plain green is for fills and huge text.
- Do set display type in Anybody, extra-condensed, and text in Archivo (2026-11-24).
- Do keep the hunter feed as giant rows (2026-11-24).
- Do keep the favicon and wordmark as the marker itself (2026-11-24).
- Don't round corners, add shadows or gradients (the one gradient is the embed feed's fade mask).
- Don't move the step photos when the user asks for reduced motion.
- Don't let the embedded demo grow: `tests/e2e/embed-frame.spec.js` checks the frame sizes joekarlsson.com uses.

## Example prompts

1. "Add a new section to `public/index.html`: a `.section` with a `.container`, an Anybody 900 heading at stretch 50% using `.section-heading` (`clamp(3.5rem, 9vw, 7rem)`, line height 0.9), Archivo body text capped at 65ch with `.section-description`, and square `.button` / `.button-primary` actions. Black on white; green only on hover."
2. "Add a button to the black 'Did I win?' band: primary is green `#10a63c` fill with black text, secondary is transparent with a white border; both turn white on hover, `scale: 0.97` when pressed and show a green focus outline. Keep corners square."
3. "Add a new map marker type in `public/js/home.js`: a Leaflet `circleMarker` using only black, white, `#10a63c` fill or `#0b6e28` stroke, matching the existing radius 6-8 dots."

## Known gaps

- Disabled buttons are not styled.
- Link hover is not styled (browser default underline only).
- Leaflet's own controls (zoom, attribution) use Leaflet's default look, not restyled.
- The 404 and about pages share `.page-head` and `.prose`; they are not covered beyond that.
- On the camera page A-Frame still injects its 58x34px fullscreen ("Enter VR") button at the bottom right despite `vr-mode-ui="enabled: false"`; the bottom panel covers it, so it can't be seen or tapped.
