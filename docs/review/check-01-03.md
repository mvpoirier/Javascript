# Check of Reviews 01–03 (Javascript repo)

Checked by Claude (builder), 2026-11-29, against `master` at `16bfb78` (the commit reviewed). All three reviews were done by Gemini (Antigravity). Each reviewer PR (#3, #4, #5) changes only `docs/review/`. Its network was blocked, so pages were tested locally with CDNs stubbed. I opened the code for every Must-fix finding below.

## Confirmed: Must fix (wrong physics, wrong answers or a broken page)

| Page | Finding | Notes |
|---|---|---|
| relativisticVelocity | A duplicate `<script>` line (403) stops all JavaScript, so the page is completely dead (01-5.1, 02-1) | Checked in code |
| suvatGenerator | Broken KaTeX integrity hashes (`sha34-…`, with an `ö`) block all maths rendering (01-2.1, 02-2) | Checked |
| physicsPaper1BPractice | Power question shows `r³` but multiplies by 4 (01-1.1) | Checked, line 212 |
| physicsPaper1BPractice | "Smallest % uncertainty" has two right answers, (c) and (d) (01-1.2) | Checked, line 120 |
| physicsPaper1BPractice | Electrical gradient gives four identical options "0.1"; random intercept can give negative Period² and Extension (01-1.3) | Checked |
| physicsPaper1BPractice | Parallax question (01-1.4) | **Reviewer's fix is wrong.** Reading from above gives a reading that is too **high** (the line of sight crosses the front scale above the meniscus). The keyed answer "too low" is itself wrong: change the key to "Systematic, always read too high" and fix the explanation |
| projectileMotion | Feedback always says −9.8 m s⁻² even on Moon or Mars (01-3.1) | Checked, line 389 |
| projectileMotion | "Reset example" leaves the old answers on screen (01-3.3, 02-6) | Checked |
| projectileMotion | `lucide.createIcons()` is unguarded: if the CDN is blocked, the page draws nothing (02-6) | Plausible (I didn't run it) |
| dynamicFriction | About 30% of random problems have F sin θ > mg, but the page prints "N = … = 0 N, no vertical acceleration" (01-4.1) | Checked, line 875 |
| dynamicFriction | The question shows rounded inputs but the answer uses unrounded hidden ones, so the shown working is wrong in about 19% of problems (01-4.2) | Consistent with the code |
| spacetimeGraph | The x′ axis slopes the wrong way (01-6.1) | Checked, lines 537–538 |
| spacetimeGraph | The origin light cone is drawn corner to corner of an 800 × 600 canvas, so it isn't at 45° (01-6.2) | Checked |
| spacetimeGraph | The "Length contraction" preset shows Δx′ = 6.67 > 4, which looks like expansion (01-6.3) | Arithmetic checked |
| spacetimeGraph | Twin paradox text blames "time dilation during acceleration phases", a misconception (01-6.4) | Checked, line 420 |
| energyTransferGenerator | Feedback headline rounds to 2 d.p. (shows "0.01 m²" next to working that says 0.0063) (01-7.1) | Checked |
| energyTransferGenerator | The 2% tolerance marks correct 2 s.f. answers wrong (01-7.2) | Checked, line 616 |
| dynamicFriction, spacetimeGraph, latexPractice, relativisticVelocity | MathJax called before it has loaded throws an error (02-4) | Checked: unguarded calls |
| latexPractice | Quick reference "Plus/minus" shows `+`; "Reversible" shows `\leftrightarrow` (03) | Checked, lines 1404 and 1528 |
| latexPractice | The answer checker is an exact, case-insensitive match: it rejects `H_{2}O` (which the hints suggest) and accepts `\delta` for `\Delta` (03) | Checked, line 1682 |
| latexPractice | Prompt and answer don't match: advanced #10 "merged cells", economics #1 (Revenue vs TR), economics #5 "calculus" vs Δ (03) | Checked |

## Confirmed: Should fix (style, IB conventions, tidy-up)

- IB units and symbols across the physics pages: m s⁻¹ rather than m/s; W m⁻¹ K⁻¹; F_N, μ_d; ΔQ/Δt = kA ΔT/Δx; "Calculate" as the command term (01-1.6, 2.3, 3.4, 4.5, 5.3, 6.5, 7.4).
- Sensible significant figures rather than a fixed `.toFixed(2)` (01-2.2, 3.4).
- Uncertainties to 1 s.f., and no duplicate options in Paper 1B (01-1.5).
- energyTransferGenerator: realistic k, A, x, ΔT for each context; remove the random "Paper 1A" badge (01-7.3, 7.4). I lowered 7.3 from Must fix because the values are unrealistic, not wrong.
- projectileMotion: g ≤ 0 handling, allow θ = 0° launches (01-3.2, 3.4). Lowered from Must fix.
- dynamicFriction: tidy the θ = 90° rounding and μ_d ≤ μ_s in custom mode; "net force" in the subtitle should say "applied force" (01-4.3, 4.4). Lowered from Must fix.
- Remove the leftover Canva `/_sdk/` scripts and Cloudflare snippets (02-7).
- spacetimeGraph overflows the page width; dynamicFriction's SVG is clipped on phones and it has a duplicate id (02-5, 02-8).
- Paper 1B: rewrite the clipped question stems as full sentences with command terms; table headings with units; graph legend wording (03).
- latexPractice: prompts should say "matching the Expected Output"; the hint "\downarrow{}" is misleading (it renders, but `{g}` isn't a label), so I lowered it to Should fix; `align` inside `$$` needs checking in a browser; the other physics, chemistry and ESS wording points (03).
- `flappyBirdClones/README.md`: the PM link is missing `https://` (02-10).

## Rejected

- **Phone and touch support for the 2020 sketches** (02-9): AGENTS.md keeps the 2020 coding-journal projects as they were unless broken. They work on a laptop.
- **Spelling change** (03 Q3): both pages use US spelling consistently. Keep it.

## Needs Mike

1. **relativisticVelocity:** relativistic momentum and kinetic energy aren't in FE2025 A.5. Remove them, or keep them as a labelled "Extension"?
2. **dynamicFriction planets:** keep random planets (without the Sun, and capping F sin θ < mg), or default to Earth?
3. **suvatGenerator:** keep the s = vt − ½at² template (it's derived, not in the booklet)?
4. **energyTransferGenerator:** rename it to Thermal conduction, or add radiation and Wien later?
5. **statisticalAnalysis** (Mike Holland's page): four missing `index_data/` files break the Practice tab styling. OK to fix it?
6. **Website repo** (separate build): the blog's `p5-js-template` link is a 404 (the folder is `TEMPLATE`), the "Runnable Java Applet" label is wrong, and the iframes are fixed-width.
7. **Hosting:** the new `sims-sketches.html` on the site links to `/Javascript/CanvaAI/…`, which only works if GitHub Pages is turned on for this repo. The READMEs use GitHack. Which one is the live address? (I couldn't reach the site from here to check.)
