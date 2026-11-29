# AGENTS.md: Shared Rules for Every AI Agent

Every AI agent working in this repo reads this file first, whatever model or tool it is.

## The Project

**Javascript**: a collection of small browser projects by Mike Poirier, built with [p5.js](https://p5js.org/), [ml5.js](https://ml5js.org/) and [matter.js](https://brm.io/matter-js/). Each project is a folder of plain HTML and JavaScript with no build step:

- `CanvaAI/`: single-page DP Physics interactives and question generators made with AI-assisted code (Canva AI, Gemini), plus LaTeX practice. `statisticalAnalysis.html` is by another author (Mike Holland). Listed in `CanvaAI/README.md`.
- `flappyBirdClones/`, `sootyDetector/`, `physicsDemo/`, `sortingVisualization/`, `squareCircle/`, `editorp5js/`: older teaching and coding-journal projects (2020), several embedded in blog posts on https://mvpoirier.github.io/.
- `TEMPLATE/`: a starter page with p5.js, ml5.js and matter.js loaded from a CDN.

Students reach the pages through GitHub Pages at `https://mvpoirier.github.io/Javascript/<path>` (the website's Sims & Sketches page links there), published from `master`. Older blog posts and READMEs also use GitHack links (`https://raw.githack.com/mvpoirier/Javascript/master/<path>`), which serve `master` too. Libraries load from CDNs (unpkg, jsdelivr, cdnjs, Tailwind) or a local `libraries/` folder.

**Owner:** Mike Poirier (DP Physics teacher). He decides what goes in. Keep replies short and in plain language: Mike is a teacher, not a programmer.

## Roles

The **prompt decides the role, not the model**.

| Role | Does | Read next |
|---|---|---|
| **Builder** | Plans with Mike, changes the code, runs the checks, merges and releases. Writes reviewer briefs, keeps the queue and checks every reviewer finding. Only one builder at a time. | `CLAUDE.md` |
| **Branch builder** | Makes one small, self-contained fix on a `build/<topic>` branch and opens a pull request. Doesn't merge or release. | `CLAUDE.md`, section "Branch Builder" |
| **Reviewer** | Audits, playtests, reviews layouts and code, drafts ideas and content. Never changes the product. | `REVIEWER.md`, then `docs/review/QUEUE.md` |

## Checks

There is no build step and no test suite. To check a page, open it in a browser (or serve the repo, e.g. `python3 -m http.server`, and open the page), use it as a student would, and look at the browser console for errors. Check at laptop and phone widths. After a change reaches `master`, open the page's GitHack link and check it still loads.

## Mike's Hard Rules

- **Ask first, then wait for "go".** Before changing code, content, config, the repo or anything published: summarise the plan, ask for any last feedback, and start only after Mike says "start" or "go". Reading, research and review notes need no "go".
- **Ask questions as multiple-choice pop-ups** where your tool has them (recommended option first), not buried in a message.
- **Never paste, print, commit or ask for passwords, tokens, keys or access codes.**
- **Physics must be right.** Check physics, equations, units and symbols in the `CanvaAI/` pages against the IB DP Physics guide and data booklet (first assessment 2025), not memory.
- **Pages by other authors** are changed only with Mike's OK. Mike has permission to edit Mike Holland's `CanvaAI/statisticalAnalysis.html`: keep every edit transparent by keeping his credit, adding an "Edited" line to the comment at the top, and keeping the visible edit note at the bottom of the page up to date.
- **The 2020 coding-journal projects are kept as they were.** Fix them only if a page is broken; don't modernise or restyle them.
- **Don't break links.** Blog posts and READMEs link to these pages by path, so don't rename or move a page without Mike's OK, and update `README.md` and `CanvaAI/README.md` when a page is added or renamed.
- **Privacy:** pages are for students. Don't add tracking, analytics, sign-ins or uploads.

## Branches and Files

- Reviewers: `review/NN-<topic>`, and write only in `docs/review/`.
- Branch builders: `build/<topic>`, finishing with a pull request.
- **Pushing to `master` changes the live pages** (GitHub Pages and GitHack both serve `master`, and blog posts embed some pages), so only the builder merges to `master`, after Mike's "go".
- Review work lives in `docs/review/`: `QUEUE.md`, the builder's `brief-NN-<name>.md`, and reviewers' `report-NN-<name>.md` or `draft-NN-<name>.md`.

## Your Role

Your prompt tells you your role. A reviewer follows REVIEWER.md. A builder follows CLAUDE.md (the Branch Builder section if you don't hold release secrets). With no role given, act as a reviewer.
