# Brief 03: Proofread LaTeX Practice and Paper 1B Practice

## Goal

Make the text students read in two pages clear and correct: spelling, grammar, wording, IB command terms and maths that displays properly.

## Context

Read `AGENTS.md` and `REVIEWER.md` first. Pages:

- `CanvaAI/latexPractice.html`: LaTeX equation practice for DP students (live: `https://raw.githack.com/mvpoirier/Javascript/master/CanvaAI/latexPractice.html`)
- `CanvaAI/physicsPaper1BPractice.html`: DP Physics Paper 1B question generator (live: `https://raw.githack.com/mvpoirier/Javascript/master/CanvaAI/physicsPaper1BPractice.html`)

Students are 16 to 18, many with English as an additional language. Keep the spelling style each page already uses, and leave code and LaTeX commands alone.

## Tasks

1. Read every piece of visible text in both pages, including text inside the JavaScript (questions, hints, feedback, buttons, error messages).
2. List spelling, grammar and punctuation errors.
3. Flag wording that is unclear, ambiguous, or could confuse a student with English as an additional language, and suggest a clearer version.
4. Check questions use IB command terms correctly (e.g. "State", "Calculate", "Determine", "Outline").
5. Check the LaTeX shown or expected is valid, renders correctly, and that the answers `latexPractice.html` accepts match what it asks for. If you have a browser, try several exercises.
6. Note anything inconsistent between the two pages (names, symbols, units).

## Out of scope

- Whether the physics is right (brief 01), except to note something that looks wrong.
- Layout and broken scripts (brief 02).
- Changing any file outside `docs/review/`.

## Tools needed

A text editor or code viewer. A browser helps for task 5; if you have none, say so and do the rest from the code.

## Output

`docs/review/report-03-proofread.md` with:

- Model name, effort level, date, and the commit you reviewed.
- **What I checked**.
- **Findings**, as a table per page: location (file and line, or where on the page), current text, suggested text, Severity (**Must fix** for an error that changes the meaning, **Should fix**, **Idea**).
- **Questions for the builder**.
- Anything your tools couldn't do.

## Done when

Both pages are fully read, every finding has a location and a suggested fix, and the pull request contains only the report and the queue row.
