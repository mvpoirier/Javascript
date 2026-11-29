# Brief 01: Physics Audit of the Canva AI Pages

## Goal

Make sure every piece of physics a student sees in the Canva AI pages is correct: equations, worked answers, units, symbols, significant figures and wording. These pages were made with AI-assisted code, so errors are possible.

## Context

Read `AGENTS.md` and `REVIEWER.md` first. The pages are single HTML files in `CanvaAI/`:

- `physicsPaper1BPractice.html`: Paper 1B question generator
- `suvatGenerator.html`: A.1 suvat questions
- `projectileMotion.html`: A.1 projectile motion questions
- `dynamicFriction.html`: A.2 dynamic friction interactive
- `relativisticVelocity.html`: A.5 relativistic velocity calculator
- `spacetimeGraph.html`: A.5 spacetime intervals and graphs
- `energyTransferGenerator.html`: B.1 thermal energy transfer questions

Live versions: `https://raw.githack.com/mvpoirier/Javascript/master/CanvaAI/<file>`. The standard is the IB DP Physics guide and data booklet, first assessment 2025 (published by the IBO). Students are 16 to 18 years old.

## Tasks

1. For each page, list the equations it uses (in the code and on screen) and check each against the IB guide and data booklet: form, symbols (e.g. φ for phase), units and constants.
2. For each question generator, read the code that picks random values and works out the answer. Check the answer formula, and that random values can't give impossible or silly situations (negative times, speeds faster than light, a projectile landing before launch, division by zero).
3. If you have a browser, generate at least five questions per generator and work each answer by hand. Record the inputs and both answers.
4. Check that answers are rounded to sensible significant figures, units are shown and correct, and the marking accepts reasonable rounding.
5. Check that the wording uses IB command terms and the guide's names for quantities.
6. Note any physics that goes beyond the topic the page is labelled with.

## Out of scope

- Layout, styling and broken scripts (brief 02).
- Spelling and grammar (brief 03), unless it changes the physics.
- `statisticalAnalysis.html` and `latexPractice.html`.
- Changing any file outside `docs/review/`.

## Tools needed

A text editor or code viewer. A browser helps for task 3; if you have none, say so and do the rest from the code. Access to the IB guide and data booklet; if you can't get them, say which source you used instead.

## Output

`docs/review/report-01-physics-audit.md` with:

- Model name, effort level, date, and the commit you reviewed.
- **What I checked**: pages, and how many generated questions per page.
- **Findings**, grouped by page. Each has Evidence (file and line, or the inputs that produce it), Severity (**Must fix** for wrong physics or a wrong answer, **Should fix**, **Idea**) and a Suggested fix in words.
- **Questions for the builder**.
- Anything your tools couldn't do.

## Done when

All seven pages are covered, every finding has evidence and a severity, and the pull request contains only the report and the queue row.
