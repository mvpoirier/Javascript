# Report 03: Proofread LaTeX Practice and Paper 1B Practice

- **Reviewer:** Gemini (Antigravity)
- **Effort level:** Medium
- **Date:** 2026-11-28
- **Commit reviewed:** `16bfb78` (`master`)
- **Spelling style kept:** Both pages use American English (`center`, `liter`, `minimizes`, `standardization`, `calipers`), so suggested edits keep that style unless an IB/SI standard term is required.

---

## What I Checked

- **`CanvaAI/latexPractice.html`** (1,809 lines): Read every visible UI label, footer, button, all **160 challenges** (16 tracks × 10 challenges — note the top comment says 13/130), all 160 hints, all 160 expected answers, all Quick Reference cards (`baseReferences` and `subjectSpecificReferences`), and the answer-checking logic (`checkAnswer()`). Tested answer-matching rules programmatically across all 160 challenges in Node and inspected UI rendering in headless Chrome.
- **`CanvaAI/physicsPaper1BPractice.html`** (426 lines): Read every visible label, button, tab, legend, table header, all **22 conceptual MC questions** and explanations, all **Data Analysis** templates, and all **Uncertainties** templates.

---

## Findings: `CanvaAI/latexPractice.html`

| Location | Current Text | Suggested Text | Severity |
|---|---|---|---|
| `:1682-1686` (`checkAnswer`) | Exact string match with `.toLowerCase().replace(/\s+/g, '')` — rejects valid equivalent LaTeX (`H_{2}O`, `x^{2}`, `\int_0^2 x dx`, `$x^2$`), while falsely accepting wrong-case commands (`\delta` for `\Delta`, `\mathcal{f}` for `\mathcal{F}`, `h_2o` for `H_2O`) across **48** challenges | Make matching **case-sensitive** for LaTeX commands and symbols; strip optional outer `$` / `$$` wrappers (which `renderPreview()` already accepts); normalize harmless brace/spacing differences (`_{2}` ≡ `_2`, optional `\,` before `dx`, `\to` ≡ `\rightarrow`) | **Must fix** |
| `:1404` (`basics` Quick Reference) | `{ symbol: "Plus/minus", latex: "+" }` | `{ symbol: "Plus/minus", latex: "\\pm" }` (or label `+` as `"Plus / Addition"`) | **Must fix** |
| `:1528` (`chemistry` Quick Reference) | `{ symbol: "Reversible", latex: "\\leftrightarrow" }` | `{ symbol: "Resonance", latex: "\\leftrightarrow" }` (reversible reactions use `\rightleftharpoons`, already listed at `:1526`) | **Must fix** |
| `:623-624` (`advanced` #10) | Prompt: `"Build a complex table with merged cells and multiple column types."` Answer has **no merged cells** (`\multicolumn`) and omits cell text from the prompt | Either update the answer to actually use `\multicolumn` and specify the exact column headers/values in the prompt, or change the prompt to match the answer: `"Build a 3-column table (left, center, right aligned) matching the Expected Output."` | **Must fix** |
| `:656-657` (`extreme` #6) | Answer: `\downarrow{g}` and `\downarrow{h}`; Hint: `"Use \downarrow{} for vertical arrows"` (`\downarrow` does **not** take a label argument in LaTeX/MathJax) | Use standard label placement such as `g\downarrow` / `\Big\downarrow g` (or `\overset{}{}` / `CD` environment) and update the hint so students are not taught invalid command syntax | **Must fix** |
| `:671` & `:1749` (`extreme` #9) | Answer uses `\begin{align}...\end{align}`, which `showExpectedOutput()` wraps in `$$...$$` (`$$\begin{align}...\end{align}$$` is invalid LaTeX) | Use `\begin{aligned}...\end{aligned}` inside `$$...$$`, or detect `\begin{align}` in `showExpectedOutput()` and `renderPreview()` and avoid double-wrapping in `$$` | **Must fix** |
| `:1046-1048` (`economics` #1) | Prompt: `"Write the basic profit equation: Profit = Revenue - Costs."` Answer: `\text{Profit} = TR - TC` | Align prompt and answer: `"Write the basic profit equation using TR (total revenue) and TC (total cost)."` (or accept `\text{Profit} = \text{Revenue} - \text{Costs}` as well) | **Must fix** |
| `:1066-1068` (`economics` #5) | Prompt: `"Write the marginal cost formula using calculus notation."` Answer: `MC = \frac{\Delta TC}{\Delta Q}` (finite difference, not calculus) | Either change prompt to `"Write the marginal cost formula using change (Δ) notation."` or change answer to `MC = \frac{dTC}{dQ}` | **Must fix** |
| `:542, :600, :703, :713, :869, :901, :906, :926, :944, :963, :973, :1010, :1057, :1119, :1166, :1203, :1285` (17 hints) | Hints say `"Use _{} for subscripts"` (e.g. `chemistry` #1: `"Use _{} for subscripts"` while answer is `H_2O`), so students who follow the hint (`H_{2}O`, `E_{k}`) are marked wrong | Normalize single-character subscripts/superscripts in `checkAnswer()` (`_{2}` ≡ `_2`, `^{2}` ≡ `^2`) and state in hints that `{}` is optional for a single character and required for multiple characters | **Must fix** |
| `:571, :588, :603, :618, :675, :831, :935, :987, :1039, :1091, :1143, :1195, :1247, :1299, :1351` (15 prompts) | Generic prompts like `"Create a simple 2×2 table with headers 'x' and 'y' and one data row."` or `"Create a system of equations using cases."` never state the specific entries/numbers, while `checkAnswer()` requires exact entries | Add `"matching the Expected Output"` to every prompt whose values are shown only in the Expected Output box (e.g. `"Create a 2×2 table matching the Expected Output."`) | **Should fix** |
| `:599, :631, :636, :646, :703` vs `:1413` | 5 integral answers require thin space `\,` before `dx`/`dt`/`dz`, whereas the Quick Reference (`:1413`) shows `\int_a^b f(x) dx` without `\,` | Make `\,` optional in `checkAnswer()` so both `\int_0^2 x dx` and `\int_0^2 x \, dx` are accepted | **Should fix** |
| `:739-741` (`math-aa-hl` #2) | Prompt: `"Express a vector in component form: v = (2, -1, 3)."` Answer: column vector `\vec{v} = \begin{pmatrix} 2 \\ -1 \\ 3 \end{pmatrix}` | Clarify: `"Write the vector v = (2, -1, 3) as a column vector using vector arrow notation."` | **Should fix** |
| `:890-892` (`physics` #1) | `"Write the basic equation for speed: distance over time."` → `v = \frac{d}{t}` | Use IB DP Physics FE2025 notation `v = \frac{s}{t}` (or `v = \frac{\Delta s}{\Delta t}`) for consistency with DP Physics | **Should fix** |
| `:936` (`physics` #10) | `\theta \text{ (°)}` | `\theta \, (^\circ)` or `\theta / ^\circ` (standard LaTeX degree symbol and IB table heading style) | **Should fix** |
| `:947` (`chemistry` #2) | `"Express the concentration formula: moles per liter."` | `"Write the concentration formula (amount of substance divided by volume)."` (IB Chemistry uses `mol dm⁻³`, not liters) | **Should fix** |
| `:978` (`chemistry` #8) | `\Delta H = \sum \text{bonds broken} - \sum \text{bonds formed}` | `\Delta H = \sum E(\text{bonds broken}) - \sum E(\text{bonds formed})` (summing bond enthalpies, not bonds) | **Should fix** |
| `:1034` (`biology` #9) | `"Write the competitive exclusion principle (Lotka-Volterra) equation."` | `"Write the Lotka–Volterra interspecific competition equation."` (competitive exclusion is a principle, not an equation) | **Should fix** |
| `:1248` (`ess` #10) | `\text{Energy (kJ/m}^2\text{)}` | `\text{Energy (kJ m}^{-2}\text{)}` (IB negative-index unit style) | **Should fix** |
| `:1285, :1612-1613` (`sports` #7 & Reference) | `\text{Body weight (kg)}`, `VO_2 \text{max}`, `\text{sec}`, `\text{ml}` | `\text{Body mass (kg)}` (kg measures mass, not weight), `\text{VO}_2\text{max}`, `\text{s}` (SI symbol for second), `\text{mL}` | **Should fix** |
| `:676, :879, :1015, :1139, :1218, :1265` | Multi-letter text subscripts set in math italics (`R^2_{adj}`, `SS_{res}`, `V_{max}`, `MS_{between}`, `C_{organism}`, `HR_{max}`) and `SE` in italics | Wrap word subscripts in `\text{...}` (e.g. `R^2_{\text{adj}}`, `V_{\text{max}}`) or accept both plain and `\text{}` forms in `checkAnswer()` | **Idea** |
| `:472` (initial HTML) | Static placeholder says `"Write the quadratic formula in LaTeX notation."` (flashes if JS is delayed, even though default track is `basics` #1 `"Type the letter x"`) | Replace with `"Loading challenge..."` or match `basics` #1 | **Idea** |
| `:1692` (`checkAnswer`) | Shows raw `correctAnswer` inside `<code>` via `innerHTML` without HTML-escaping (`<` in `extreme` #10 `p < 0.001` could be parsed as HTML if ever followed by a letter) | Set the code text with `textContent` instead of `innerHTML` | **Should fix** |

---

## Findings: `CanvaAI/physicsPaper1BPractice.html`

| Location | Current Text | Suggested Text | Severity |
|---|---|---|---|
| `:212, :215` (Uncertainties power rule) | ``r${power === 2 ? '²' : '³'}`` when `power` can be `2`, `3`, or `4` (prints `r³` while explanation says `4 × ...`) | Map `4` to `'⁴'` (or restrict `power` to `2` and `3`) so the exponent text matches the multiplier | **Must fix** |
| `:110` (MC: Parallax Error) | `"Reading graduated cylinder from above instead of eye level causes what error?"` / Explanation: `"Reading from above makes meniscus appear higher, so volume reads too low. This is systematic error."` | `"Reading a graduated cylinder from above instead of at eye level causes what type of error?"` / Explanation: `"Looking down from above projects the bottom of the meniscus lower against the front scale, so the volume reads too low. This is a systematic error."` | **Must fix** |
| `:120` (MC: Comparing Uncertainties) | `"Which has smallest percentage uncertainty?"` with `(50.0 ± 1.0) m` and `(100.0 ± 2.0) m` both equal to `2%`, and explanation `"Both (c) and (d) are 2%."` while marking only `(d)` correct | `"Which measurement has the smallest percentage uncertainty?"` and change option D to `"(100.0 ± 1.0) m"` (1%) so there is one unambiguous correct answer | **Must fix** |
| `:122` vs `:174` (Y-intercept method) | `:122` teaches `"Calculate: y-intercept = y - mx using known gradient. Avoids extrapolation errors."`; `:174` says `"Y-intercept is where line crosses y-axis (x = 0). Extrapolating: y-intercept ≈ ..."` | Align `:174` with `:122`: `"The y-intercept is the value of y when x = 0. Using a point on the line of best fit and its gradient, c = y − mx ≈ ..."` | **Should fix** |
| `:127` (MC: Instrument Precision) | `"Digital balance displays to 0.01 g. Its precision is:"` — Option A is `"0.01 g"` (no `±`) while explanation says `"precision is ±0.01 g."` | `"A digital balance displays readings to 0.01 g. State its reading uncertainty:"` with Option A `"±0.01 g"` (aligning option and explanation, and distinguishing resolution from reading uncertainty) | **Should fix** |
| `:108, :109, :111, :113, :114, :115, :118, :119, :121, :122, :123, :124, :125, :126, :128` (15 MC stems) | Telegraphic fragments missing articles and verbs, difficult for EAL students — e.g. `:111` `"Wire diameter 0.52 mm using micrometer with ±0.01 mm precision. Percentage uncertainty?"`, `:115` `"Result 23.456789 from least precise 3 s.f. measurement. Express as:"`, `:126` `"If one data point is far from others (outlier), what to do?"`, `:128` `"Thermometer reads 23.7°C with uncertainty ±0.5°C. How to record?"` | Rewrite each stem as a complete, clear English sentence using IB command terms (`Calculate`, `Determine`, `State`, `Identify`). Examples: `:111` → `"A wire's diameter is measured as 0.52 mm with an uncertainty of ±0.01 mm. Calculate the percentage uncertainty."`; `:115` → `"A calculation gives 23.456789 from data whose least precise measurement has 3 significant figures. State the answer to the appropriate number of significant figures."`; `:126` → `"If one data point lies far from the others (an outlier), what should you do?"`; `:128` → `"A thermometer reads 23.7 °C with an uncertainty of ±0.5 °C. How should this measurement be recorded?"` | **Should fix** |
| `:112, :202, :205, :212, :215` (Uncertainties wording) | Uses shorthand `"what is % uncertainty in xy?"` and `"%unc in x = ..."` | Spell out `"Calculate the percentage uncertainty in xy."` and `"Percentage uncertainty in x = ..."` (clearer for EAL students and uses IB command term `"Calculate"`) | **Should fix** |
| `:170` (Data Analysis y-intercept) | `"What is the y-intercept of the line of best fit?"` | `"Determine the y-intercept of the line of best fit."` (IB command term `"Determine"`) | **Should fix** |
| `:133-135, :168, :305-307` (Data Analysis units & table) | Explanations use slash units (`s²/m`, `mA/V`, `cm/kg`); options omit units; table headings strip units (`Length`, `Period²`, `±Δy`) | Use IB negative-index units (`s² m⁻¹`, `mA V⁻¹`, `cm kg⁻¹`) in both options and explanations, and include units in table column headers (`Length / m`, `Period² / s²`, `±Δy / s²`) | **Should fix** |
| `:290, :294, :298` (Graph legend) | `"Best fit"`, `"Max line"`, `"Min line"` (inconsistent with `"line of best fit"` in stems) | `"Line of best fit"`, `"Maximum gradient line"`, `"Minimum gradient line"` | **Should fix** |
| `:114, :116, :117, :121, :123` (Minor punctuation & capitalization) | Missing articles in explanations (`"This is systematic error."`, `"range within which true value..."`); inconsistent `"Vernier"` capitalization (`:123`: `"main 2.3 cm, Vernier 4"`); hyphen used instead of en-dash in `"Systematic - stopwatch is faulty"` | Add missing `"a"`/`"the"` articles, lowercase `"vernier"` mid-sentence (or keep `"Vernier"` consistent across topic & text), and use `:` or `—` in options | **Idea** |
| `:2` vs `:84` (Date mismatch) | Comment says `February 13, 2025`; page header displays `(Updated: 2026-02-13)` | Keep the comment date aligned with the header when next updated | **Idea** |

---

## Consistency Between the Two Pages (Task 6)

- **Course title:** `latexPractice.html` consistently uses `"DP"` / `"IB Diploma Programme"`, whereas `physicsPaper1BPractice.html` uses `"IB Physics"` in `<title>` (`:36`) and `"DP Physics"` in `<h1>` (`:83`). Pick `"DP Physics"` (or `"IB DP Physics"`) across both.
- **Units:** Neither page consistently follows IB negative-index unit style (`physicsPaper1BPractice.html` uses `s²/m`, `mA/V`, `cm/kg`; `latexPractice.html` uses `kJ/m²`, `sec`, `ml`, and `"moles per liter"`). Standardizing on SI symbols and negative indices (`m s⁻¹`, `s² m⁻¹`, `kJ m⁻²`, `s`, `mL`, `mol dm⁻³`) will match what students see on IB exams.
- **Spelling:** Both pages consistently use American English (`center`, `liter`, `minimizes`, `standardization`, `calipers`), which is fine as long as Mike wants to keep that style.
- **Command phrasing:** `latexPractice.html` uses `"Write..."`, `"Express..."`, `"Create..."` (appropriate for a LaTeX typing trainer), while `physicsPaper1BPractice.html` mixes `"Calculate"` (`:164, :190`) with informal fragments (`"Reading?"`, `"What to do?"`, `"what is % uncertainty"`). Using IB command terms (`State`, `Calculate`, `Determine`) consistently in `physicsPaper1BPractice.html` will better prepare students for Paper 1B.

---

## Questions for the Builder

1. **`latexPractice.html` answer checker:** Are you open to replacing the exact-string comparison with a small normalizer (case-sensitive for LaTeX commands, ignoring optional `{}` around single characters, optional `\,`, and outer `$`/`$$`), or would you prefer to keep simple matching and instead tighten each hint/prompt to show the exact syntax expected?
2. **Table challenges (`#10` in every subject):** Should those prompts explicitly tell students `"Reproduce the table shown in Expected Output"`, since the prompt text currently doesn't list the numbers or headers?
3. **Spelling convention:** Both pages currently use US spelling (`center`, `liter`, `calipers`). Do you want to keep US spelling, or switch to IB international/UK spelling (`centre`, `dm⁻³`)?

---

## What My Tools Couldn't Do

- **Live MathJax visual rendering:** Because outbound network access to `cdn.jsdelivr.net` is blocked in this VM, I could not visually inspect MathJax's rendered output for all 160 LaTeX strings in a browser. Every LaTeX expression and `checkAnswer()` comparison was audited statically and verified programmatically in Node against standard LaTeX/MathJax v3 rules.
