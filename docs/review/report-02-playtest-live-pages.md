# Report 02: Playtest Every Live Page

- **Reviewer:** Gemini (Antigravity)
- **Effort level:** High
- **Date:** 2026-11-28
- **Commit reviewed:** `16bfb78` (`master`), plus pinned commit `10c9ddfab73272a126eefb6ac23b20ef061236a2` (verified via GitHub API)
- **Browser & window sizes used:** Headless Google Chrome served from local HTTP at laptop (`1280 × 800`, 1× DPR) and phone (`390 × 844`, 2× DPR, mobile emulation).

---

## What I Checked

Every page listed in `README.md`, `CanvaAI/README.md`, `flappyBirdClones/README.md`, the blog posts on `mvpoirier.github.io` (2020-04-12 to 2020-04-21, 2020-10-25, and `portfolio.md`), and the extra root folders was tested.

> **Note on network environment:** Outbound requests to `raw.githack.com` and third-party CDNs cannot resolve from this isolated VM, so "Loads" and "Works" reflect local HTTP execution in Chrome combined with static inspection of every external URL, integrity hash, and script guard. Pages whose core runtime depends on CDN libraries (`p5.js`, `ml5.js`, `matter.js`, `Tailwind`, `MathJax`, `KaTeX`, `Lucide`) are marked accordingly. None of the 20 pages include a user-selectable light/dark mode toggle (five are fixed dark-theme; the rest are fixed light/gradient).

| Page / Link (under `raw.githack.com/mvpoirier/Javascript/master/` unless noted) | Loads (local) | Works | Local 404s / Console Errors (Chrome) | Phone OK (390 px) |
|---|---|---|---|---|
| `CanvaAI/latexPractice.html` | Yes | Partly | 1 JS `TypeError` (`MathJax.typesetPromise` unguarded on load); 404 `/cdn-cgi/challenge-platform/scripts/jsd/main.js` | Mostly (no horizontal overflow; category buttons 35 px tall) |
| `CanvaAI/statisticalAnalysis.html` | Yes | Partly | **4 missing `index_data/*` 404s** (`3.4.17`, `element_sdk.js`, `css2.css`, `data_sdk.js`) + Cloudflare `/cdn-cgi/...` 404; Practice cards lose dynamic Tailwind styling | Mostly (initial tabs styled via inlined CSS; Practice tab buttons unstyled) |
| `CanvaAI/physicsPaper1BPractice.html` | Yes | Yes (needs Tailwind CDN for layout) | 2 Canva `/_sdk/` 404s (`element_sdk.js`, `data_sdk.js`) + Cloudflare `/cdn-cgi/...` 404; JS guarded & runs | Yes (with Tailwind CDN; responsive layout classes present) |
| `CanvaAI/suvatGenerator.html` | Yes | **Partly (raw LaTeX)** | 0 local 404s, **but corrupted KaTeX SRI hashes (`sha34-...` with `ö`) block KaTeX in every browser** | Yes (with Tailwind CDN; 2-column grid stacks on mobile) |
| `CanvaAI/projectileMotion.html` | Yes | Partly | 4 hashed Canva `/_sdk/*.js` 404s; **unguarded `lucide.createIcons()` throws `ReferenceError` if CDN fails**, aborting `calculateProjectile()` on load; Reset button does not recalculate | Yes (with Tailwind CDN; responsive grid) |
| `CanvaAI/dynamicFriction.html` | Yes | Partly | 1 JS `TypeError` (`MathJax.typesetPromise` unguarded); Cloudflare `/cdn-cgi/...` 404; duplicate `id="customFriction"` | **No** (fixed 400 px SVG diagram clips right edge on 390 px screen) |
| `CanvaAI/relativisticVelocity.html` | Yes | **No (completely broken)** | **`Uncaught SyntaxError: Unexpected token '<'`** (duplicate `<script>` at lines 403–405) — zero JS runs; Cloudflare `/cdn-cgi/...` 404 | **No** (dead controls; static mismatched values) |
| `CanvaAI/spacetimeGraph.html` | Yes | Partly | 1 JS `TypeError` (`MathJax.typesetPromise` unguarded); Cloudflare `/cdn-cgi/...` 404; `showTab` uses implicit `event.target`; **horizontal overflow even at 1280 px** | **No** (`scrollWidth = 862 px` from fixed 800 px canvas; 35 px zoom buttons; mouse-only drag) |
| `CanvaAI/energyTransferGenerator.html` | Yes | Yes | 2 Canva `/_sdk/` 404s (`element_sdk.js`, `data_sdk.js`) + Cloudflare `/cdn-cgi/...` 404; JS guarded & works cleanly | Yes (custom CSS responsive layout) |
| `flappyBirdClones/WEEK1/flappybird_mp.html` | Yes | Needs p5 0.8.0 CDN | 0 local errors; relies on cdnjs p5 0.8.0 | **No** (no viewport meta; 800×500 canvas; **spacebar-only**, unplayable on phone) |
| `flappyBirdClones/WEEK2_1/index.html` | Yes | Needs p5 1.0.0 CDN | 0 local errors; relies on jsDelivr p5 1.0.0 | **No** (no viewport meta; 800×500 canvas; **spacebar-only**) |
| `flappyBirdClones/WEEK2_2/index.html` | Yes | Needs p5 1.0.0 CDN | 0 local errors; relies on jsDelivr p5 1.0.0 | **No** (no viewport meta; 450×600 canvas; **spacebar + Shift only**) |
| `flappyBirdClones/WEEK3/index.html` | Yes | Needs p5 1.0.0 CDN | 0 local errors (all 4 `.mp3` files exist); `duckSound.play()` runs on load before user gesture (autoplay blocked in modern browsers) | **No** (no viewport meta; 450×600 canvas; **spacebar-only**) |
| `rawcdn.githack.com/.../10c9ddfab.../flappyBirdClones/WEEK3/index.html` | Commit exists | Identical to `master` | Verified via GitHub API: `WEEK3/index.html` at `10c9ddfab...` is byte-for-byte identical to `master` | **No** (same as `WEEK3` above) |
| `sootyDetector/index.html` | Yes | Needs p5 1.1.9 + ml5 0.5.0 CDN | 0 local errors (all 9 `sooty1.jpg`–`sooty9.jpg` exist); ml5 0.5.0 COCO-SSD fetches model weights from external storage | **No** (no viewport meta; 800×600 canvas overflows 390 px) |
| `sortingVisualization/bubbleSort.html` | Yes | Needs p5 0.8.0 CDN | 0 local errors; relies on cdnjs p5 0.8.0 (`p5.dom` + `p5.sound`) | **No** (no viewport meta; 800×200 canvas; `resetSketch` button works with touch) |
| `sortingVisualization/selectionSort.html` | Yes | Needs p5 0.8.0 CDN | 0 local errors; relies on cdnjs p5 0.8.0 | **No** (no viewport meta; 800×200 canvas) |
| `physicsDemo/index.html` | Yes | Needs p5 1.1.9 + matter 0.14.2 CDN | 0 local errors; note `matter.js` is loaded but unused (`sketch.js` only moves a box with arrows) | **No** (no viewport meta; 800×600 canvas; **arrow-keys only**) |
| `squareCircle/index.html` | Yes | Yes (bundled local p5.js!) | 0 local errors; local `libraries/p5.js` renders 500×500 canvas cleanly | **No** (no viewport meta; 500×500 canvas overflows 390 px; **arrow keys + spacebar** needed to move/reset) |
| `editorp5js/index.html` | Yes | Needs p5 1.4.0 CDN | 0 local errors (`style.css` & `sketch.js` present) | **No** (no viewport meta; 400×400 canvas slightly wider than 390 px; mouse-tracking dot works on tap) |
| `TEMPLATE/index.html` | Yes | Needs p5 + matter + ml5 CDNs | 0 local errors (green 800×600 blank starter canvas) | **No** (no viewport meta; 800×600 canvas) |

---

## Findings

### Must Fix

#### 1. `CanvaAI/relativisticVelocity.html` is completely dead due to a duplicate `<script>` tag
- **Evidence:** `CanvaAI/relativisticVelocity.html:403-405`. Chrome console immediately throws `Uncaught SyntaxError: Unexpected token '<'`. No event listeners attach; sliders and `"Toward Earth" / "Away from Earth"` buttons do nothing, leaving mismatched static placeholder HTML on screen.
- **Suggested fix:** Delete the stray `<script>` line at line 403 and confirm `updateDisplay()` runs cleanly on page load.

#### 2. `CanvaAI/suvatGenerator.html` has corrupted KaTeX SRI hashes, blocking math rendering in every browser
- **Evidence:** `CanvaAI/suvatGenerator.html:25-27`. All three KaTeX `<link>` / `<script>` tags use invalid integrity strings starting with `integrity="sha34-..."` (missing the `8` in `sha384`, plus a non-ASCII `ö` on line 25). Every modern browser rejects all three files with an SRI error, leaving raw LaTeX (`$s = ut + \frac{1}{2}at^2$`) in the solutions.
- **Suggested fix:** Replace the three `integrity` attributes with the official `sha384-...` hashes for KaTeX `0.16.9` (or remove the broken attributes if pinning via verified CDN URLs).

#### 3. `CanvaAI/statisticalAnalysis.html` references four missing `index_data/` files from a "Save Page As" dump, breaking Practice tab button styling
- **Evidence:** `CanvaAI/statisticalAnalysis.html:17, 18, 21, 67`. Loads `index_data/3.4.17` (Tailwind runtime), `index_data/element_sdk.js`, `index_data/css2.css`, and `index_data/data_sdk.js` — none of which exist in `CanvaAI/`, causing four 404 console errors. Although Firefox inlined a static Tailwind snapshot at line 68 (keeping the Overview tab styled), verified in Chrome that Practice tab cards (`generatePractice()`, `:757-775`) inject dynamic classes (`bg-emerald-600/30`, `bg-red-600/30`, `bg-purple-600/30`, `w-10`, `h-10`) that have no matching CSS (`getComputedStyle(btn).backgroundColor === 'rgba(0, 0, 0, 0)'`).
- **Suggested fix:** Remove the four broken `index_data/` tags (and the inline Firefox snapshot if switching back to Tailwind, or add the missing Practice tab styles directly in `<style>` so the page is 100% self-contained with zero CDN reliance).

#### 4. Three MathJax pages (`latexPractice.html`, `dynamicFriction.html`, `spacetimeGraph.html`) crash on startup or click if MathJax hasn't finished loading yet
- **Evidence:**
  - `CanvaAI/latexPractice.html`: defines `window.MathJax = {...}` in `<head>`, loads MathJax `async`, then calls `if (window.MathJax) { MathJax.typesetPromise(...); }`.
  - `CanvaAI/dynamicFriction.html:33, 992-994` and `CanvaAI/spacetimeGraph.html:38, 757-767`: same pattern.
  - Because `window.MathJax` is ALREADY truthy (the config object) before the `async` script finishes downloading, Chrome throws `Uncaught TypeError: MathJax.typesetPromise is not a function`, aborting `generateRandomProblem()` in `dynamicFriction.html` and `loadTwinParadox()` / `clearEvents()` in `spacetimeGraph.html` whenever a user clicks early or MathJax is slow/blocked.
- **Suggested fix:** Guard every call with `if (window.MathJax && typeof window.MathJax.typesetPromise === 'function')` (matching what `projectileMotion.html:569` already does).

#### 5. `CanvaAI/spacetimeGraph.html` overflows horizontally on both laptop (`1280 px`) and phone (`390 px`) and has unreadable footer contrast
- **Evidence:** `CanvaAI/spacetimeGraph.html:312, 439-445`.
  - `<canvas id="spacetimeCanvas" width="800" height="600">` has no responsive width cap, so at `1280 × 800` the 2-column grid (`800 px` canvas + `400 px` controls + gaps/padding) overflows the viewport (`lapOF: true`), and on a `390 px` phone the page stretches to **`862 px` wide**.
  - Footer (`:439`) uses `color: #2c3e50` (dark grey-blue) on the dark `#16213e` page background, making the author and licence links nearly invisible.
  - `showTab()` (`:1045`) relies on implicit global `event.target` rather than passing `event` explicitly, which fails in Firefox/strict callers.
- **Suggested fix:** Add `max-width: 100%; height: auto;` to `#spacetimeCanvas` (and map pointer coordinates using `canvas.width / rect.width` and `canvas.height / rect.height` so clicks/drags stay aligned when scaled), switch the footer text color to `#cbd5e1` / `#ffffff`, and pass `event` into `showTab(tabName, event)`.

#### 6. `CanvaAI/projectileMotion.html` throws an unguarded `ReferenceError` if Lucide CDN fails, and "Reset example" doesn't recalculate
- **Evidence:** `CanvaAI/projectileMotion.html:552-562, 566-571`.
  - Line 567 calls `lucide.createIcons()` without checking `if (window.lucide)`. If `cdn.jsdelivr.net` fails or is filtered at school, `DOMContentLoaded` crashes before `calculateProjectile()` runs, leaving the canvas completely blank.
  - Clicking `Reset example` restores inputs to defaults without re-running `calculateProjectile()`, leaving stale answers on screen.
- **Suggested fix:** Wrap line 567 in `if (window.lucide) { lucide.createIcons(); }`, and call `calculateProjectile()` at the end of the reset handler.

---

### Should Fix

#### 7. Seven Canva AI pages contain leftover Cloudflare bot-challenge scripts and/or dead Canva `/_sdk/` script tags that throw 404 errors on every load
- **Evidence:** Confirmed via Chrome network logs:
  - **Cloudflare `/cdn-cgi/challenge-platform/scripts/jsd/main.js` (404 + hidden iframe)** is embedded at the bottom of **7 pages**: `latexPractice.html`, `statisticalAnalysis.html`, `physicsPaper1BPractice.html`, `dynamicFriction.html`, `relativisticVelocity.html`, `spacetimeGraph.html`, and `energyTransferGenerator.html`.
  - **Canva `/_sdk/*.js` (404)** appears on **3 pages** (plus `statisticalAnalysis.html`'s `index_data/*`):
    - `physicsPaper1BPractice.html`: `/_sdk/element_sdk.js`, `/_sdk/data_sdk.js` (guarded by `if (window.elementSdk)` — page still works).
    - `energyTransferGenerator.html`: `/_sdk/element_sdk.js`, `/_sdk/data_sdk.js` (guarded — page still works).
    - `projectileMotion.html`: four hashed SDK scripts (`telemetry_sdk.js`, `data_sdk.js`, `resizing_sdk.js`, `editing_sdk.js`) plus `window["__codeletBootstrap__"]` (page still works once Lucide loads).
- **Suggested fix:** Strip all `/_sdk/...` tags, `window.elementSdk` boilerplate, and the trailing Cloudflare `(function(){...__CF$cv$params...})()` `<script>` blocks from every Canva AI page.

#### 8. `CanvaAI/dynamicFriction.html` clips its SVG diagram on phones and has duplicate HTML `id` attributes
- **Evidence:** `CanvaAI/dynamicFriction.html:321, 449, 453`. On a `390 px` phone, `<svg width="400" height="250" id="diagram">` stays `400 px` wide inside `.container { overflow: hidden; }`, clipping the right edge of the diagram. Lines 449 and 453 both assign `id="customFriction"`.
- **Suggested fix:** Add `style="max-width: 100%; height: auto;"` to `#diagram`, and give the two custom-friction divs unique IDs (`customMuStatic`, `customMuKinetic`).

#### 9. All 11 p5.js sketches/games lack `<meta name="viewport">`, overflow phones, and 6 require a physical keyboard
- **Evidence:** `flappyBirdClones/WEEK1..WEEK3`, `sootyDetector`, `sortingVisualization/bubbleSort & selectionSort`, `physicsDemo`, `squareCircle`, `editorp5js`, `TEMPLATE`.
  - None include `<meta name="viewport" content="width=device-width, initial-scale=1.0">`, so mobile Chrome renders them at a `980 px` desktop viewport (`scrollWidth = 980 px`).
  - All four Flappy Bird versions (`SPACE` / `SHIFT`), `physicsDemo` (Left/Right arrows), and `squareCircle` (Arrow keys + `SPACE`) have no touch/tap controls and cannot be played on a phone.
  - `flappyBirdClones/WEEK3/sketch.js:70` calls `duckSound.play()` inside `draw()` before any user gesture, which modern browsers block under autoplay policies (console warning/error until the player interacts).
- **Suggested fix:** For the active demos students still visit (`flappyBirdClones/WEEK3`, `sortingVisualization`, `sootyDetector`, `squareCircle`), add a responsive viewport meta tag and `canvas { max-width: 100%; height: auto; }`, wire `mousePressed()` / `touchStarted()` to flap/start in Flappy Bird `WEEK3`, and move `duckSound.play()` behind the first user interaction.

#### 10. Blog post embeds & repo links have outdated paths and oversized fixed iframes
- **Evidence:** Checked in `mvpoirier.github.io`:
  - `_posts/2020-04-12-Flappy-Bird-Week-1.md:11`: links to `https://github.com/mvpoirier/Javascript/tree/master/p5-js-template`, which returns **404** because the folder is named `TEMPLATE/`.
  - `_posts/2020-04-12`, `2020-04-14`, `2020-04-16`, `2020-04-21`, and `2020-10-25`: use fixed `width="825"` or `width="475"` `<iframe>` tags without `style="max-width: 100%"`, causing horizontal clipping inside the Jekyll post column (`~740 px`) and on phones (`390 px`).
  - `_posts/2020-04-21-Flappy-Bird-Week-3.md:14`: labels the GitHack link `"Runnable Java Applet"` (it is JavaScript/p5.js).
  - `flappyBirdClones/README.md:19`: student link `[PM](parthmahawar.github.io/p5flappy)` is missing `https://`, so GitHub treats it as a broken relative repo path.
- **Suggested fix:** Update the `p5-js-template` link to `TEMPLATE` (in the website repo), add `style="max-width:100%"` to blog iframes (or link out cleanly on mobile), and add `https://` to the README student link if keeping it.

---

## CDN & Library Version Audit (Task 6)

| Library / CDN URL | Pages Using It | Version Pinned? | Risk / Notes |
|---|---|---|---|
| `https://cdn.tailwindcss.com` | `suvatGenerator.html`, `energyTransferGenerator.html` | **No** (unpinned + dev Play CDN) | Play CDN warns in console not to use in production; unpinned major/minor updates can alter styling |
| `https://cdn.tailwindcss.com/3.4.17` | `physicsPaper1BPractice.html`, `projectileMotion.html` | Pinned `3.4.17` (still dev Play CDN) | Emits dev console warning; `statisticalAnalysis.html` broke this to local `index_data/3.4.17` |
| `https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js` | `latexPractice.html`, `dynamicFriction.html`, `relativisticVelocity.html`, `spacetimeGraph.html` | Major only (`@3`) | Minor/patch floats; safe-ish on v3, though `MathJax.typesetPromise` calls are unguarded on 3 of 4 pages |
| `https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-svg.js` | `projectileMotion.html` | Major only (`@3`) | Properly guarded at line 569 |
| `https://cdn.jsdelivr.net/npm/katex@0.16.9/...` | `suvatGenerator.html` | Pinned `0.16.9` | **Broken by corrupted `sha34-` SRI hashes** |
| `https://cdn.jsdelivr.net/npm/lucide@0.577.0/dist/umd/lucide.min.js` | `projectileMotion.html` | Pinned `0.577.0` | **Unguarded `lucide.createIcons()` crashes init if CDN fails** |
| `https://cdnjs.cloudflare.com/ajax/libs/p5.js/0.8.0/...` | `WEEK1`, `bubbleSort.html`, `selectionSort.html` | Pinned `0.8.0` (2019) | Very old (`p5.dom` was merged into p5 1.0+); still served by cdnjs |
| `https://cdn.jsdelivr.net/npm/p5@1.0.0/...` | `WEEK2_1`, `WEEK2_2`, `WEEK3` | Pinned `1.0.0` (2020) | Old `p5.sound` triggers Web Audio autoplay warnings on `WEEK3` |
| `https://cdnjs.cloudflare.com/ajax/libs/p5.js/1.4.0/...` | `editorp5js` | Pinned `1.4.0` (2021) | OK |
| `https://unpkg.com/p5@1.1.9/lib/p5.min.js` | `sootyDetector`, `physicsDemo`, `TEMPLATE` | Pinned `1.1.9` (2020) | `unpkg.com` has had occasional availability/rate-limit outages compared with jsDelivr/cdnjs |
| `https://unpkg.com/ml5@0.5.0/dist/ml5.min.js` | `sootyDetector`, `TEMPLATE` | Pinned `0.5.0` (2020) | Legacy ml5 v0.5 (ml5 is now v1.x); `cocossd` depends on TensorFlow.js hosted model weights remaining online |
| `https://unpkg.com/matter-js@0.14.2/build/matter.min.js` | `physicsDemo`, `TEMPLATE` | Pinned `0.14.2` (2018) | Loaded in `physicsDemo` & `TEMPLATE` even though neither sketch calls `Matter` yet |

---

## Questions for the Builder

1. **Hosting path (`GitHack` vs GitHub Pages):** `mvpoirier.github.io/sims-sketches.html` links to `/Javascript/CanvaAI/...` rather than `raw.githack.com`. Are you moving away from GitHack to GitHub Pages for the `Javascript` repo? If so, removing the `/_sdk/` and Cloudflare leftovers makes every page much cleaner on both hosts.
2. **Older 2020 sketches (`WEEK1`–`WEEK2_2`, `physicsDemo`, `TEMPLATE`, `editorp5js`):** Should these stay as historical archive snapshots (fixing only `WEEK3` and the active Canva AI pages), or do you want phone/touch support added to the older sketches too?
3. **`statisticalAnalysis.html` (by Mike Holland):** Since this page was saved via Firefox "Save Page As", do you want to clean out the four dead `index_data/` tags and add the missing Practice tab CSS directly inside `<style>`, or switch it back to a clean CDN Tailwind include?

---

## What My Tools Couldn't Do

- **Live internet fetches (`raw.githack.com`, `mvpoirier.github.io`, CDNs):** This sandbox VM blocks outbound HTTP/DNS to third-party hosts, so I could not verify live HTTP 200 responses from `raw.githack.com`, `cdn.tailwindcss.com`, `unpkg.com`, `cdnjs`, `jsDelivr`, or `ml5@0.5.0`'s remote TensorFlow COCO-SSD model weights, nor view the live rendered blog posts on `mvpoirier.github.io` in a browser (I inspected the blog post markdown source in the mounted `mvpoirier.github.io` repo directly and verified commit `10c9ddfab...` via the GitHub API).
- **Physical touch / audio hardware:** Autoplay blocking on `WEEK3` and touch ergonomics were assessed from code and Chrome mobile viewport emulation (`390 × 844`), not on a physical phone.
