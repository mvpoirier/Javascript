# Brief 02: Playtest Every Live Page

## Goal

Find every page that students or blog readers can reach that doesn't load, throws errors, or doesn't work, on a laptop and on a phone.

## Context

Read `AGENTS.md` and `REVIEWER.md` first. Pages are served from `master` through GitHack: `https://raw.githack.com/mvpoirier/Javascript/master/<path>`.

Links to test:

- Every link in `README.md` and `CanvaAI/README.md` (nine Canva AI pages), and the `flappyBirdClones/README.md` links to Mike's own pages.
- Pages embedded or linked in blog posts on https://mvpoirier.github.io/ (posts dated 2020-04-12 to 2020-04-21 for Flappy Bird, 2020-10-25 for Sooty Detector, and the Portfolio page):
  - `flappyBirdClones/WEEK1/flappybird_mp.html`, `WEEK2_1/index.html`, `WEEK2_2/index.html`, `WEEK3/index.html`
  - `sootyDetector/index.html`
  - `sortingVisualization/bubbleSort.html`, `selectionSort.html`
  - `https://rawcdn.githack.com/mvpoirier/Javascript/10c9ddfab73272a126eefb6ac23b20ef061236a2/flappyBirdClones/WEEK3/index.html`
- The other folders' `index.html` pages: `physicsDemo/`, `squareCircle/`, `editorp5js/`, `TEMPLATE/`.

Known lead to confirm: `energyTransferGenerator.html`, `physicsPaper1BPractice.html`, `projectileMotion.html` and `statisticalAnalysis.html` load scripts from `/_sdk/...` (left over from Canva). Those files probably don't exist on GitHack. Check what fails and whether the page still works without them. Some pages load Tailwind from `cdn.tailwindcss.com` (a development build, sometimes without a version) and old library versions from unpkg; note any that fail or warn.

## Tasks

1. Open each link on a laptop-sized window. Record whether it loads, whether it works (play the game, generate a question, run the sim), and any console errors or failed network requests.
2. Repeat on a phone-sized window (about 390 px wide). Note anything cut off, overlapping, too small to tap, or needing a keyboard the phone doesn't have.
3. Check dark mode where the page offers it.
4. Check every link and button inside the pages.
5. Open the blog posts and check the embedded pages show and run inside the post.
6. List libraries loaded from CDNs with no fixed version, or versions that no longer load.

## Out of scope

- Whether the physics is right (brief 01).
- Spelling and wording (brief 03).
- Redesign ideas beyond a short note per page.
- Changing any file outside `docs/review/`.

## Tools needed

A browser with developer tools (console and network) and a way to test a phone-sized window.

## Output

`docs/review/report-02-playtest-live-pages.md` with:

- Model name, effort level, date, browser and devices or window sizes used.
- **What I checked**: a table with one row per page: link, loads (yes/no), works (yes/no/partly), console errors, phone OK.
- **Findings**, each with Evidence (page, steps, console message), Severity (**Must fix** for a page that doesn't load or work, **Should fix**, **Idea**) and a Suggested fix in words.
- **Questions for the builder**.
- Anything your tools couldn't do.

## Done when

Every link listed above has a row in the table, every finding has evidence and a severity, and the pull request contains only the report and the queue row.
