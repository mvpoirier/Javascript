# Report 01: Physics Audit of the Canva AI Pages

- **Reviewer:** Gemini (Antigravity)
- **Effort level:** High
- **Date:** 2026-11-28
- **Commit reviewed:** `16bfb78` (`master`)
- **Reference standard:** IB Diploma Programme Physics Guide & Data Booklet (First Assessment 2025), cross-checked against the FE2025 equation set used in `mvphysics-lab`.

---

## What I Checked

All seven Canva AI physics HTML pages in `CanvaAI/` were read in full and tested in headless Google Chrome (served locally via Node HTTP so inline JavaScript ran directly, with `window.MathJax.typesetPromise` stubbed for offline runs on the two MathJax pages so generators could be exercised). For every question generator or interactive calculator, at least five concrete questions/cases were generated and verified independently by hand, plus 200–500 random trials per generator to detect edge-case failures.

| Page | IB Topic | Equations Used (Code & On Screen) | Generated / Tested Cases |
|---|---|---|---|
| `physicsPaper1BPractice.html` | Tools / Paper 1B | $y = mx + c$, $\Delta(A+B) = \Delta A + \Delta B$, $\frac{\Delta(xy)}{xy} = \frac{\Delta x}{x} + \frac{\Delta y}{y}$, $\frac{\Delta(r^n)}{r^n} = n\frac{\Delta r}{r}$, $\%u = \frac{\Delta x}{x}\times 100\%$ | 8 MC + 6 Data Analysis + 6 Uncertainties verified by hand; 500 random trials |
| `suvatGenerator.html` | A.1 Kinematics | $v = u + at$, $s = ut + \frac{1}{2}at^2$, $v^2 = u^2 + 2as$, $s = \frac{u+v}{2}t$, $s = vt - \frac{1}{2}at^2$ (not in IB booklet) | 6 generated questions (one of each template) verified by hand |
| `projectileMotion.html` | A.1 Kinematics | $u_x = v\cos\theta$, $u_y = v\sin\theta$, $t = \frac{u_y + \sqrt{u_y^2 + 2gh}}{g}$, $R = u_x t$, $H = h + \frac{u_y^2}{2g}$, $v_{\text{impact}} = \sqrt{u_x^2 + (u_y - gt)^2}$ | 5 test parameter sets (level + elevated launch, Earth/Moon/Mars $g$) + Reset check |
| `dynamicFriction.html` | A.2 Forces & Momentum | $F_x = F\cos\theta$, $F_y = F\sin\theta$, $N = \max(0, mg - F_y)$, $f_{s,\max} = \mu_s N$, $f_k = \mu_k N$, $a_x = (F_x - f_k)/m$ | 6 random problems verified by hand + 500 random trials + $\theta = 90^\circ$ frictionless edge case |
| `relativisticVelocity.html` | A.5 Galilean & Special Relativity | $v_{\text{rel}} = \frac{v_1 + v_2}{1 + v_1 v_2/c^2}$, $\gamma = \frac{1}{\sqrt{1 - v^2/c^2}}$, $\Delta t = \gamma \Delta t_0$, $L = L_0/\gamma$, plus out-of-syllabus $p = \gamma m v$ and $KE = (\gamma - 1)mc^2$ | Tested in Chrome: script fails to parse (`SyntaxError`), so 0 live calculations run; audited equations directly from code |
| `spacetimeGraph.html` | A.5 Galilean & Special Relativity | $\Delta s^2 = c^2\Delta t^2 - \Delta x^2$, $\gamma = \frac{1}{\sqrt{1 - v^2/c^2}}$, $t' = \gamma(t - vx/c^2)$, $x' = \gamma(x - vt)$, $\Delta\tau = \Delta t/\gamma$, $L_0 = \gamma L$ | All 4 presets (`Twin Paradox`, `Simultaneity`, `Length Contraction`, `Time Dilation`) verified by hand + canvas geometry checked |
| `energyTransferGenerator.html` | B.1 Thermal Energy Transfers | $Q/t = kA(\Delta T/x)$ and its 4 rearrangements | 6 generated questions verified by hand + 500 random trials |

---

## Sample Hand-Verification Checks (Task 3)

### `physicsPaper1BPractice.html` (Sampled across modes)
1. **Uncertainties (Power):** `r = (5.2 ± 0.24) m`, question asks `% uncertainty in r³`. Page answer: **`18.4%`** (`4 × 4.6%`). Independent: `3 × (0.24/5.2 × 100%) = 3 × 4.615% = 13.8%`. **WRONG (power=4 formatted as `r³`).**
2. **Uncertainties (Addition):** `A = (10.3 ± 0.27) cm`, `B = (9.0 ± 0.26) cm`. Page answer: `(19.3 ± 0.53) cm`. Independent: `19.3 ± 0.53 cm` (arithmetic matches, but two options are identical `(19.3 ± 0.27) cm`, and value/uncertainty decimals mismatch IB rules).
3. **Uncertainties (Multiplication):** `x = (5.9 ± 0.13) m`, `y = (2.5 ± 0.19) m`. Page answer: `9.8%` (`2.2% + 7.6%`). Independent: `2.203% + 7.600% = 9.80%`. **Match.**
4. **Data Analysis (Electrical gradient):** Voltage vs Current (`trueGradient = 0.1 mA/V`). Page options: **`["0.1", "0.1", "0.1", "0.1"]`**, correct index `0`. **BROKEN (4 identical choices).**
5. **Data Analysis (Pendulum gradient):** Page answer: `3.8` (`3.8 s²/m`). Independent: matches generated `trueGradient` within rounding, though options omit units.
6. **Conceptual MC (Comparing Uncertainties):** `(2.0 ± 0.1) m`, `(10.0 ± 0.5) m`, `(50.0 ± 1.0) m`, `(100.0 ± 2.0) m`. Page marks `(d)` correct; independent: both `(c)` (`2%`) and `(d)` (`2%`) are tied. **WRONG (two equal answers).**

### `suvatGenerator.html` (6 generated questions)
1. `u = 5.5 m/s, v = 20 m/s, t = 10 s` → find $s$. Page: `127.50 m`. Hand: $\frac{5.5+20}{2}\times 10 = 127.5\text{ m}$ (`130 m` to 2 s.f.). **Math matches** (excess s.f.).
2. `u = 20.4 m/s, a = 2.3 m/s², s = 23.9 m` → find $v$. Page: `22.94 m/s`. Hand: $\sqrt{20.4^2 + 2(2.3)(23.9)} = \sqrt{526.10} = 22.937\text{ m s}^{-1}$ (`23 m s⁻¹` to 2 s.f.). **Math matches.**
3. `u = 5.2 m/s, a = 2.5 m/s², t = 5.7 s` → find $v$. Page: `19.45 m/s`. Hand: $5.2 + 2.5(5.7) = 19.45\text{ m s}^{-1}$ (`19 m s⁻¹` to 2 s.f.). **Math matches.**
4. `u = 4.4 m/s, a = 1.8 m/s², t = 5 s` → find $s$. Page: `44.50 m`. Hand: $4.4(5) + 0.5(1.8)(25) = 44.5\text{ m}$. **Math matches.**
5. `v = 23.3 m/s, a = -2.3 m/s², t = 5.6 s` → find $s$. Page: `166.54 m`. Hand: $23.3(5.6) - 0.5(-2.3)(5.6)^2 = 130.48 + 36.064 = 166.544\text{ m}$. **Math matches** (uses non-booklet equation $s = vt - \frac{1}{2}at^2$).
6. Free fall from rest, `g = 9.8 m/s², t = 4.2 s` → find $s$. Page: `86.44 m`. Hand: $0.5(9.8)(4.2)^2 = 86.436\text{ m}$ (`86 m` to 2 s.f.). **Math matches.**

### `projectileMotion.html` (5 test cases)
1. `v = 20 m/s, θ = 45°, h = 0 m, g = 9.8 m/s²`: Page `t = 2.89 s, R = 40.82 m, H = 10.20 m, v_imp = 20.00 m/s`. Hand: `2.886 s, 40.816 m, 10.204 m, 20.00 m/s`. **Math matches.**
2. `v = 15 m/s, θ = 30°, h = 10 m, g = 9.8 m/s²`: Page `t = 2.39 s, R = 30.99 m, H = 12.87 m, v_imp = 20.52 m/s`. Hand: `u_y = 7.5, t = (7.5 + √(56.25+196))/9.8 = 2.386 s, R = 30.994 m, H = 12.870 m, v_imp = √(15²+2×9.8×10) = 20.518 m/s`. **Math matches.**
3. `v = 25 m/s, θ = 60°, h = 0 m, g = 1.6 m/s²` (Moon): Page `t = 27.06 s, R = 338.29 m, H = 146.48 m, v_imp = 25.00 m/s`. Hand: `27.063 s, 338.291 m, 146.484 m, 25.00 m/s`. **Math matches, BUT feedback text falsely states `vertical acceleration is −9.8 m s⁻²`.**
4. `v = 12 m/s, θ = 20°, h = 5 m, g = 3.7 m/s²` (Mars): Page `t = 3.09 s, R = 34.87 m, H = 7.28 m, v_imp = 13.45 m/s`. Hand: `3.092 s, 34.868 m, 7.277 m, 13.454 m/s`. **Math matches (same hardcoded −9.8 feedback bug).**
5. `v = 30 m/s, θ = 85°, h = 2 m, g = 9.8 m/s²`: Page `t = 6.17 s, R = 16.12 m, H = 47.57 m, v_imp = 30.65 m/s`. Hand: `6.166 s, 16.121 m, 47.567 m, 30.646 m/s`. **Math matches.**

### `dynamicFriction.html` (6 generated problems)
1. Displayed: `m = 20 kg, F = 100 N, θ = 54°, g = 11 N/kg` (frictionless, 2 s.f.; raw `m = 20.1, F = 99.9, g = 11.2`). Page: `N = 140 N, f = 0 N, a = 2.9 m/s²`. Hand from displayed values: `N = 20×11 − 100 sin 54° = 139.1 → 140 N`, `a = 100 cos 54° / 20 = 2.94 → 2.9 m/s²`. (Matches here, though raw inputs differed.)
2. Displayed: `m = 15.1 kg, F = 76 N, θ = 8°, g = 9.8 N/kg` (frictionless, 3 s.f.). Page: `N = 137 N, f = 0 N, a = 4.98 m/s²`. Hand: `137.4 → 137 N`, `4.984 → 4.98 m/s²`. **Match.**
3. Displayed: `m = 13.1 kg, F = 78.7 N, θ = 49°, g = 24.8 N/kg`, plastic (`μ_s = 0.4, μ_k = 0.3`, 3 s.f.). Page: `N = 265 N, f = 51.6 N, a = 0 m/s²` (stationary). Hand: `F_x = 51.63 N, F_y = 59.40 N, N = 265.48 → 265 N, f_{s,max} = 106.2 N > 51.63 N → stationary, f_s = 51.6 N`. **Match.**
4. Displayed: `m = 6.6 kg, F = 170 N, θ = 10°, g = 3.7 N/kg` (Mars, 2 s.f.; raw `F = 167.8`). Page: `N = 0 N, f = 0 N, a = 25 m/s²`, Step 2 writes `N = 6.6 × 3.7 - 29 = 0 N` with `"no vertical acceleration"`. Hand: **`mg = 24.42 N < F_y = 29.14 N` — box lifts off the ground (`a_y = +0.72 m/s²`), arithmetic `24.42 − 29 = 0` is FALSE.**
5. Displayed: `m = 20.2 kg, F = 178.6 N, θ = 33°, g = 9.8 N/kg`, ice (`μ_s = 0.1, μ_k = 0.05`, 4 s.f.). Page: `N = 100.7 N, f = 5.034 N, a = 7.166 m/s²`. Hand: `F_x = 149.79 N, F_y = 97.27 N, N = 100.69 N, f_k = 5.034 N, a = 7.166 m/s²`. **Match** (though 4 s.f. exceeds 1–2 s.f. inputs `g = 9.8, μ = 0.1`).
6. Displayed: `m = 14 kg, F = 63 N, θ = 57°, g = 25 N/kg` (Jupiter, 2 s.f.; raw `m = 13.5, F = 62.7, g = 24.8`). Page prints **`N = 14 × 25 - 53 = 280 N`**. Hand from displayed numbers: `14 × 25 − 53 = 297 → 300 N`, **NOT `280 N`!** (The code used unrounded `13.5 × 24.8 − 52.58 = 282.2 → 280 N`.) **WRONG (contradicts its own displayed inputs and equation).**

### `spacetimeGraph.html` (All 4 presets)
1. **Twin Paradox** (`v = 0.6c`, `E1(0,0)`, `E2(3,5)`, `E3(0,10)`, selected `[0, 2]`): Page shows `Δt = 10.00, Δx = 0.00, Δs² = 100.000`, `γ = 1.250, Δt' = 12.500, Δx' = -7.500`. Arithmetic for `E1→E3` is right, **but never computes the travelling twin's proper time (`4 + 4 = 8`), and `E3(0,10)` is off the top of the canvas.**
2. **Simultaneity** (`v = 0.5c`, `E1(-2,2)`, `E2(2,2)`): Page shows `Δt = 0.00, Δx = 4.00, Δs² = -16.000` (Spacelike), `γ = 1.155, Δt' = -2.309, Δx' = 4.619`. Hand: `γ = 2/√3 = 1.1547, Δt' = γ(0 − 0.5×4) = -2.3094, Δx' = 4.6188`. **Math matches** (though `x'` axis on canvas slopes the wrong way).
3. **Length Contraction** (`v = 0.8c`, `E1(-2,3)`, `E2(2,3)`): Page shows `Δt = 0.00, Δx = 4.00`, `γ = 1.667, Δt' = -5.333, Δx' = 6.667`. **Pedagogically/physically wrong for a Length Contraction demo:** `Δx' = 6.667 > 4.00` looks like length *expansion* because `E1, E2` are not simultaneous in $S'$ (`Δt' = -5.333 ≠ 0`).
4. **Time Dilation** (`v = 0.6c`, `E1(0,0)`, `E2(1.8,3)`): Page shows `Δt = 3.00, Δx = 1.80, Δs² = 5.760` (Timelike), `γ = 1.250, Δt' = 2.400, Δx' = 0.000`. Hand: `Δs² = 9 − 3.24 = 5.76 = 2.4²`, `Δt' = 2.400`, `Δx' = 0`. **Math matches.**

### `energyTransferGenerator.html` (6 generated questions)
1. Solve `Q/t`: `k = 317.6, A = 0.826, dT = 79, x = 0.314`. Page: `66002.14 W`. Hand: `66002.135 W`. **Math matches** (but context is `"a wall"` with `k = 317.6` — nearly pure gold!).
2. Solve `A`: `Q/t = 1569.8, k = 238.2, dT = 136, x = 0.129`. Page working: `0.0063 m²`; **headline feedback prints `0.01 m²`!** Hand: `0.006251 m²`.
3. Solve `k`: `Q/t = 5414.9, A = 0.667, dT = 170, x = 0.327`. Page: `15.62 W/m·K`. Hand: `15.616 W m⁻¹ K⁻¹`. **Math matches.**
4. Solve `A`: `Q/t = 8269.4, k = 369.9, dT = 82, x = 0.111`. Page working: `0.0303 m²`; headline feedback prints `0.03 m²`. Hand: `0.03026 m²`. **Math matches.**
5. Solve `Q/t`: `k = 356.1, A = 0.549, dT = 67, x = 0.066`. Page: `198461.00 W`. Hand: `198461.005 W`. **Math matches.**
6. Solve `k`: `Q/t = 7767.8, A = 0.979, dT = 68, x = 0.125`. Page: `14.59 W/m·K`. Hand: `14.585 W m⁻¹ K⁻¹`. **Math matches.**

---

## Findings

### 1. `CanvaAI/physicsPaper1BPractice.html`

#### 1.1 Power-rule questions display `r³` while calculating for `r⁴` — **Must fix**
- **Evidence:** `CanvaAI/physicsPaper1BPractice.html:209-215`. Line 209 picks `power = Math.floor(Math.random() * 3) + 2` (values `2`, `3`, or `4`), but lines 212 and 215 format the exponent with `power === 2 ? '²' : '³'`. In 100 generated power questions, **35** displayed `r³` while multiplying percentage uncertainty by `4` — e.g. `If r = (5.2 ± 0.24) m, what is % uncertainty in r³?` marked `18.4%` (`4 × 4.6%`) correct; the true answer `13.8%` was not even among the choices.
- **Suggested fix:** Either restrict `power` to `2` or `3`, or map `4` to `'⁴'` in both the question string and the explanation string.

#### 1.2 Comparing Uncertainties question has two equally correct answers — **Must fix**
- **Evidence:** `CanvaAI/physicsPaper1BPractice.html:120`. Options are `(2.0 ± 0.1) m` (5%), `(10.0 ± 0.5) m` (5%), `(50.0 ± 1.0) m` (2%), and `(100.0 ± 2.0) m` (2%). The explanation explicitly says `"Both (c) and (d) are 2%."`, yet `correct: 3` marks option `(c)` wrong.
- **Suggested fix:** Change one option so there is a unique smallest percentage uncertainty — for example, change `(100.0 ± 2.0) m` to `(100.0 ± 1.0) m` (1%) and update the explanation accordingly.

#### 1.3 Data Analysis generates four identical choices (`0.1, 0.1, 0.1, 0.1`) and negative physical quantities — **Must fix**
- **Evidence:** `CanvaAI/physicsPaper1BPractice.html:133-175`.
  - For the Electrical scenario (`trueGradient = 0.1 mA/V`), `options` uses `[gradRound, (grad*1.15).toFixed(1), (grad*0.85).toFixed(1), (grad*1.3).toFixed(1)]`, which evaluates to `["0.1", "0.1", "0.1", "0.1"]` every single time (`45/200` Data Analysis trials = 22.5% had 4 identical options).
  - Line 141 sets `intercept = (Math.random() - 0.5) * 2` (`−1` to `+1`), producing negative `Period² (s²)`, negative `Current (mA)` for positive voltages, and negative `Extension (cm)` (`48/300` trials = 16%).
- **Suggested fix:** Scale the Electrical gradient (or use 2–3 significant figures / `0.02` decimal precision for small gradients) and deduplicate distractors so all four options are distinct. Restrict `intercept` to small plausible systematic offsets (or `≥ 0` for `Period²`, `Current`, and `Extension`) so measured `y` values stay physically sensible.

#### 1.4 Parallax error explanation contradicts itself — **Must fix**
- **Evidence:** `CanvaAI/physicsPaper1BPractice.html:110`. Explanation reads: `"Reading from above makes meniscus appear higher, so volume reads too low."` On a graduated cylinder whose scale increases upwards, appearing higher would mean reading too *high*. When looking down from above past scale markings on the front wall, the meniscus projects *lower* onto the scale, which is why the reading is too low.
- **Suggested fix:** Rewrite the explanation to say that looking down from above projects the bottom of the meniscus lower against the scale (or clarify that line-of-sight from above aligns the meniscus with a lower mark on the front scale, giving a reading that is too low).

#### 1.5 Uncertainty rounding and duplicate options violate IB conventions — **Should fix**
- **Evidence:** `CanvaAI/physicsPaper1BPractice.html:184-208`. Values are rounded to 1 d.p. (`10.3`) while uncertainties use 2 d.p. (`± 0.27`), giving `(10.3 ± 0.27) cm`. In IB DP Physics, absolute uncertainties are stated to **1 significant figure** and the value is rounded to the **same decimal place**. In addition/multiplication questions, `42/300` trials (14%) produced duplicate MCQ options (e.g. two identical `(19.3 ± 0.27) cm` choices when `Math.max(da1, db1)` equals `(dsum/2).toFixed(2)`).
- **Suggested fix:** Generate uncertainties to 1 s.f. (e.g. `0.1`, `0.2`, `0.3`, `0.5`) matched to the same decimal place as the measurement, and ensure all four MCQ distractors are unique.

#### 1.6 Units, wording, and internal consistency issues — **Should fix**
- **Evidence:**
  - `CanvaAI/physicsPaper1BPractice.html:134-137, 162, 174`: Data Analysis MCQ options omit units entirely; explanations use slash units (`s²/m`, `mA/V`, `cm/kg`) instead of IB negative-index units (`s² m⁻¹`, `mA V⁻¹`, `cm kg⁻¹`).
  - `CanvaAI/physicsPaper1BPractice.html:122` vs `:174`: Conceptual question 122 teaches `"Calculate: y-intercept = y - mx using known gradient. Avoids extrapolation errors"`, whereas generated y-intercept explanations (`:174`) instruct `"Extrapolating: y-intercept ≈ ..."`.
  - `CanvaAI/physicsPaper1BPractice.html:127`: Option `(a)` is `"0.01 g"` (no `±`) while the explanation says `"precision is ±0.01 g"`; also IB distinguishes resolution/smallest division (`0.01 g`) from reading uncertainty (`±0.01 g` for a digital display).
- **Suggested fix:** Include IB-style negative-index units in Data Analysis options and explanations, align the y-intercept explanation with the `c = y − mx` method, and clarify resolution vs digital reading uncertainty in question 127.

---

### 2. `CanvaAI/suvatGenerator.html`

#### 2.1 Equations render as raw LaTeX text because of corrupted KaTeX SRI hashes — **Must fix**
- **Evidence:** `CanvaAI/suvatGenerator.html:25-27`. The `<link>` and `<script>` tags for KaTeX specify invalid integrity attributes (`integrity="sha34-..."` with non-ASCII character `ö`), so browsers reject KaTeX and students see raw `$s = ut + \frac{1}{2}at^2$` in solutions. (Cross-referenced with Brief 02.)
- **Suggested fix:** Replace the broken `integrity` attributes with the official `sha384-...` hashes for KaTeX 0.16.9 (or bundle KaTeX locally).

#### 2.2 Fixed 2-decimal-place answers violate IB significant-figure rules — **Should fix**
- **Evidence:** `CanvaAI/suvatGenerator.html:103, 134, 165, 195, 217, 237`. Every solution formats the final value with `.toFixed(2)`, producing 4–5 significant figures from 2 s.f. inputs (e.g. `u = 5.5 m/s, v = 20 m/s, t = 10 s → s = 127.50 m`; `g = 9.8 m/s², t = 4.2 s → s = 86.44 m`).
- **Suggested fix:** Round final answers to match the least precise input (2 s.f. for most questions here, since `g = 9.8` and `t = 4.2` are 2 s.f.) and show the unrounded value before the final rounded answer.

#### 2.3 Non-booklet equation, slash units, and scalar/vector wording — **Should fix**
- **Evidence:**
  - `CanvaAI/suvatGenerator.html:202-221`: `generate_s_eq_vt_minus_half_at2` uses $s = vt - \frac{1}{2}at^2$. While algebraically valid, it is **not** one of the four kinematics equations in the IB FE2025 Data Booklet ($v = u + at$, $s = ut + \frac{1}{2}at^2$, $v^2 = u^2 + 2as$, $s = \frac{v+u}{2}t$).
  - `CanvaAI/suvatGenerator.html:92-243`: Uses `m/s` and `m/s²` instead of IB format `m s⁻¹` and `m s⁻²`.
  - `CanvaAI/suvatGenerator.html:139, 177`: Mixes scalar terms (`"initial speed"`, `"How far"`) with vector symbols (`u`, `s`) and uses non-IB question stems (`"What is..."`, `"How far..."`) rather than IB command terms (`"Calculate"`).
- **Suggested fix:** Use IB negative-index units (`m s⁻¹`, `m s⁻²`), use `"Calculate"` consistently, align scalar/vector phrasing, and either note that $s = vt - \frac{1}{2}at^2$ is derived from the booklet equations or solve it in two steps using $v = u + at$ and $s = \frac{v+u}{2}t$.

---

### 3. `CanvaAI/projectileMotion.html`

#### 3.1 Feedback always prints `−9.8 m s⁻²` even when the student changes `g` — **Must fix**
- **Evidence:** `CanvaAI/projectileMotion.html:389`. When tested with Moon (`g = 1.6 m/s²`) and Mars (`g = 3.7 m/s²`), the numerical results correctly used `1.6` and `3.7`, but the feedback still displayed: `"vertical acceleration is −9.8 m s⁻²."`
- **Suggested fix:** Interpolate the active `gravity` value (`−${gravity.toFixed(1)} m s⁻²`) into the feedback string instead of hardcoding `−9.8`.

#### 3.2 Invalid `g <= 0` prints the invalid value in the derivation while calculating with the old `g` — **Must fix**
- **Evidence:** `CanvaAI/projectileMotion.html:343, 378`. Line 343 only updates `state.gravity` if `gravity > 0`, but line 378 passes the raw `gravity` input into `renderDerivation(...)`. Entering `g = 0` or `-5` prints `g = 0` in the equations alongside answers computed with the previous `g`.
- **Suggested fix:** Validate `g > 0` before running the calculation and show an inline validation message, or use `state.gravity` consistently in both calculations and derivation.

#### 3.3 "Reset example" resets the inputs without recalculating the trajectory or answers — **Must fix**
- **Evidence:** `CanvaAI/projectileMotion.html:552-562`. Verified in Chrome: after computing `v = 30 m/s, θ = 85°`, clicking `Reset example` restored the inputs to `10 m/s, 30°, 0 m, 9.8 m/s²`, yet `result-grid` still displayed the old `v = 30 m/s` answers (`resultGridUnchanged: true`).
- **Suggested fix:** Call `calculateProjectile()` (and hide/reset the revealed-answer panel if desired) at the end of the reset handler.

#### 3.4 Symbol/unit inconsistencies, blocked horizontal launch (`θ = 0°`), and fixed 2 d.p. rounding — **Should fix**
- **Evidence:**
  - `CanvaAI/projectileMotion.html:210, 214, 381-386` vs `:376, 389`: Input labels and answer cards use `m/s` and `m/s²` while the derivation and feedback use `m s⁻¹` and `m s⁻²`.
  - `CanvaAI/projectileMotion.html:249` vs `:376`: Reference card writes `v_x, v_y` while the derivation writes `u_x = v cos θ` (using `v` for initial launch speed conflicts with IB SUVAT where `u` is initial speed and `v` is final speed).
  - `CanvaAI/projectileMotion.html:218-219`: `min="1"` prevents horizontal launches from a cliff (`θ = 0°, h > 0`), a very common IB A.1 question type.
  - `CanvaAI/projectileMotion.html:381-386`: Always rounds to `.toFixed(2)` regardless of input significant figures.
- **Suggested fix:** Standardize on `u` for launch speed (`u_x = u cos θ`, `u_y = u sin θ`), use `m s⁻¹` and `m s⁻²` everywhere, allow `θ = 0°` when `h > 0`, and round results to sensible significant figures (2–3 s.f.).

---

### 4. `CanvaAI/dynamicFriction.html`

#### 4.1 ~30% of random problems lift the box off the ground, then print false arithmetic claiming `N = 0` and "no vertical acceleration" — **Must fix**
- **Evidence:** `CanvaAI/dynamicFriction.html:875, 939-943, 997-1028`. Because `generateRandomProblem()` picks `mass` (5–25 kg), `force` (50–180 N), `angle` (0–60°), and planets including Pluto (`0.6 N/kg`), Moon (`1.6 N/kg`), and Mars (`3.7 N/kg`) independently, **151 out of 500** random problems (30.2%) had $F\sin\theta > mg$. Line 875 clamps `N = Math.max(0, p.mass * g - F_vertical)` to `0`, and Step 2 prints false physics and arithmetic — for example (Mars sample 4):
  > `"no vertical acceleration ... N = mg - F_y = 6.6 × 3.7 - 29 = 0 N"`
  In reality $6.6 \times 3.7 - 29.1 = -4.7\text{ N}$: the box leaves the surface with upward acceleration $a_y = (F_y - mg)/m = 0.72\text{ m s}^{-2}$.
- **Suggested fix:** In `generateRandomProblem()`, constrain `F` and `θ` so $F\sin\theta < mg$ (e.g. cap $F\sin\theta \le 0.85\,mg$). In interactive/custom mode, explicitly detect $F_y > mg$, state that the box lifts off the surface ($F_N = 0$, $F_f = 0$), and calculate both $a_x = F_x/m$ and $a_y = (F_y - mg)/m$.

#### 4.2 Displayed problem rounds inputs before showing them, while the solution calculates from unrounded hidden inputs (~19% mismatch) — **Must fix**
- **Evidence:** `CanvaAI/dynamicFriction.html:786-790, 871-895, 942`. In **93 out of 500** random trials (18.6%), solving the problem with the printed numbers gave a different normal force from the page's answer. Example from Sample 6 (2 s.f., Jupiter): raw values `m = 13.5 kg, F = 62.7 N, g = 24.8 N/kg` were displayed as `14 kg`, `63 N`, `25 N/kg`, so Step 2 literally printed **`N = 14 × 25 - 53 = 280 N`** even though `14 × 25 − 53 = 297 → 300 N`.
- **Suggested fix:** Round the generated problem parameters *before* storing them in `currentProblem` (or display the exact generated inputs with proper trailing zeros via `.toPrecision(sigFigs)`), so the numbers shown in the question are identical to the numbers used in the calculation.

#### 4.3 Edge cases: `θ = 90°` claims a frictionless box moves horizontally; custom `μ_s = 0, μ_k > 0` is contradictory — **Must fix**
- **Evidence:**
  - `CanvaAI/dynamicFriction.html:879`: `isMoving = (mu_s > 0) ? (F_horizontal > f_max_static) : true`. Tested with `surface = 'frictionless'`, `m = 10 kg`, `F = 50 N`, `θ = 90°`: `Math.cos(Math.PI/2)` produces `6.12e-17`, so the page sets `isMoving = true`, prints `F_x = 3.06e-15 N`, and reports `acceleration = 3.06e-16 m/s²` instead of `0`.
  - `CanvaAI/dynamicFriction.html:451-455, 804`: Custom mode allows `μ_k > μ_s` (unphysical for dry sliding) and `μ_s = 0, μ_k > 0`, which displays `"The surface is frictionless"` (`:804`) while Step 4 still applies kinetic friction `f_k = μ_k N`.
- **Suggested fix:** Snap tiny floating-point trig values (`|F_x| < 1e-10`) to `0`, require `F_horizontal > 0` for `isMoving` on frictionless surfaces, and enforce `0 ≤ μ_d ≤ μ_s` in custom friction mode.

#### 4.4 Subtitle calls the applied force a "net force" — **Must fix**
- **Evidence:** `CanvaAI/dynamicFriction.html:309`: `"Analyzing the force due to friction when applying a net force at an angle"`. The dragged vector $F$ is an **applied force**, not the net force (net force is the vector sum of $F$, weight, normal reaction, and friction).
- **Suggested fix:** Change `"applying a net force"` to `"applying a pulling force"` or `"applying an external force"`.

#### 4.5 IB FE2025 symbols, units, sig-fig note, and Sun surface — **Should fix**
- **Evidence:**
  - `CanvaAI/dynamicFriction.html:352, 454, 805, 961`: Uses `μ_k` ("kinetic friction") and `N` (easily confused with newtons). IB FE2025 Data Booklet (A.2) uses **`μ_d`** (**dynamic** friction, matching the page's own title!) and **`F_N`** for normal reaction force (`F_f ≤ μ_s F_N`, `F_f = μ_d F_N`).
  - `CanvaAI/dynamicFriction.html:353, 802, 965`: Uses `N/kg` and `m/s²` instead of `N kg⁻¹` and `m s⁻²`, and `"Find:"` (`:810`) instead of `"Calculate:"`.
  - `CanvaAI/dynamicFriction.html:927`: States that rounding every number to the chosen sig-fig dropdown practices `"error propagation and uncertainty handling"`, which is incorrect (and allows 4–5 s.f. answers from 1–2 s.f. coefficients like `μ = 0.5`).
  - `CanvaAI/dynamicFriction.html:415, 560`: Includes the **Sun** (`274 N/kg`) as a surface for a wooden/cardboard/ice box.
  - `CanvaAI/dynamicFriction.html:992-994`: Calls `MathJax.typesetPromise` guarded only by `if (window.MathJax)` — throws an uncaught `TypeError` if MathJax has not finished loading yet (also logged in Brief 02).
- **Suggested fix:** Switch symbols to `F_N`, `F_f`, `μ_d` ("dynamic friction"), use IB negative-index units (`N kg⁻¹`, `m s⁻²`) and `"Calculate"`, replace the sig-fig note with accurate wording (keep full precision internally and round final answers to the least precise input), and remove the Sun from surface-friction problems.

---

### 5. `CanvaAI/relativisticVelocity.html`

#### 5.1 Duplicate `<script>` tag causes a `SyntaxError` that breaks the entire calculator — **Must fix**
- **Evidence:** `CanvaAI/relativisticVelocity.html:403-405`:
  ```html
  <script>

  <script>
  ```
  Verified in headless Chrome: throws `Uncaught SyntaxError: Unexpected token '<'`. Zero JavaScript executes (`typeof updateDisplay === 'undefined'`). Every slider and direction toggle is completely dead, and the static placeholder HTML on screen is self-contradictory: both `"Away from Earth"` buttons are highlighted active while the velocity arrows point left (`←`) and the static values read `-0.50c`, `-0.70c`, `-0.696c`.
- **Suggested fix:** Remove the extra `<script>` line at line 403 and run `updateDisplay()` on load so the arrows, buttons, and calculations match.

#### 5.2 Relativistic momentum and kinetic energy are beyond the IB DP Physics FE2025 A.5 syllabus — **Must fix**
- **Evidence:** `CanvaAI/relativisticVelocity.html:382-392, 453-454`. Displays cards and formulas for relativistic momentum ($p = \gamma mv$) and relativistic kinetic energy ($KE = (\gamma - 1)mc^2$). Both were removed from IB DP Physics A.5 for FE2025 and do not appear in the FE2025 Data Booklet.
- **Suggested fix:** Remove the relativistic momentum and kinetic energy cards (or move them behind an explicitly labelled "Extension — beyond IB DP FE2025 syllabus" toggle).

#### 5.3 Ambiguous reference-object labelling, sign handling, and velocity-addition form — **Should fix**
- **Evidence:**
  - `CanvaAI/relativisticVelocity.html:450-454`: `Lorentz Factor`, `Time Dilation`, and `Length Contraction` use `gammaShip` (the spaceship), whereas `Relativistic Momentum` and `Kinetic Energy` use `gammaProj` (the projectile in Earth's frame), with no label distinguishing which object each card describes.
  - `CanvaAI/relativisticVelocity.html:453`: `momentum = gammaProj * Math.abs(vProjEarth)` silently drops the direction sign of velocity without labelling it as magnitude.
  - `CanvaAI/relativisticVelocity.html:452`: Displays `1 / gammaShip` (e.g. `0.866`) next to `L = L₀/γ` without noting it is the ratio `L/L₀`.
  - `CanvaAI/relativisticVelocity.html:379` vs `:352-353`: Formula card writes `v = (u + v₀)/(1 + uv₀/c²)` while the IB FE2025 Data Booklet uses `u' = (u − v)/(1 − uv/c²)` (for frame moving at `+v`; its inverse is `u = (u' + v)/(1 + u'v/c²)`).
  - `CanvaAI/relativisticVelocity.html:333-342`: The label says `"Direction relative to Spaceship"` while the buttons say `"Toward Earth"` and `"Away from Earth"`.
- **Suggested fix:** Match the IB FE2025 velocity-addition symbols (`u`, `u'`, `v`), label each effect card clearly (`Spaceship γ`, `Time dilation factor`, `Length ratio L/L₀`), and make the direction button text match its label (e.g. `"Forward (away from Earth)"` / `"Backward (toward Earth)"`).

---

### 6. `CanvaAI/spacetimeGraph.html`

#### 6.1 Moving frame `x'` axis slopes downward (wrong sign), showing a Euclidean rotation instead of a Minkowski diagram — **Must fix**
- **Evidence:** `CanvaAI/spacetimeGraph.html:527-539`. Because Canvas `+y` points **down**, the `ct'` axis correctly slopes into Quadrant I (`centerY - 300 * Math.cos(angle)`), but the `x'` axis uses `centerY + 300 * Math.sin(angle)` (`:538`), sloping **downward** into Quadrant IV at 90° to `ct'`. This contradicts the page's own Interpretation tab (`:412`: `"Space axis rotates toward light cone"`) and shows orthogonal Euclidean axes rather than closing symmetrically toward the 45° light cone.
- **Suggested fix:** Swap the signs on `y` in lines 537–538 so the `x'` axis goes from `(centerX - 300 * cos(angle), centerY + 300 * sin(angle))` to `(centerX + 300 * cos(angle), centerY - 300 * sin(angle))`, rotating upward into Quadrant I by $\theta = \arctan(v/c)$ toward the light cone.

#### 6.2 Origin yellow light cone is drawn at 36.9° instead of 45° (`c = 4/3` instead of `c = 1`) — **Must fix**
- **Evidence:** `CanvaAI/spacetimeGraph.html:312, 548-556`. The canvas is `800 × 600` (4:3 aspect ratio), and lines 549–555 draw lines from corner `(0, 0)` to `(800, 600)` and `(800, 0)` to `(0, 600)`. Because the grid uses the same scale on both axes (`baseScale = 50` px/unit), those diagonals have slope `3/4` (36.87° from horizontal), NOT 45°. A lightlike event at `(3, 3)` does not lie on the origin light cone! (By contrast, `drawLightCones()` at `:667-681` uses `coneSize × coneSize` at true 45°.)
- **Suggested fix:** Draw the origin light cone at true 45° through `(centerX, centerY)` using equal `±halfSize` offsets in `x` and `y` (e.g. `const d = Math.max(canvas.width, canvas.height)` from `(centerX - d, centerY - d)` to `(centerX + d, centerY + d)` and `(centerX - d, centerY + d)` to `(centerX + d, centerY - d)`).

#### 6.3 "Length Contraction" preset displays `Δx' = 6.667 > Δx = 4.00` (looks like length expansion) — **Must fix**
- **Evidence:** `CanvaAI/spacetimeGraph.html:977-1001`. The preset places a rod of proper length `L₀ = 4` at rest in the lab frame (`x = −2` and `x = +2`) and selects two lab-simultaneous events `E1(−2, 3)` and `E2(+2, 3)`. At `v = 0.8c` (`γ = 1.667`), the Lorentz panel outputs `Δt' = −5.333` and **`Δx' = 6.667`** — larger than `4.00`, because those two events are not simultaneous in $S'$. Students clicking "Length Contraction" see a number bigger than $L_0$ with no explanation of how to read $L = L_0/\gamma = 2.40$ along the $x'$ line of simultaneity.
- **Suggested fix:** Either select two events on the rod's worldlines that are simultaneous in $S'$ (e.g. `(-2, 0)` and `(2, 3.2)` at `v = 0.8c`, which gives `Δt' = 0.000` and `Δx' = 2.400 = L₀/γ`), or draw the $S'$ line of simultaneity intersecting both worldlines and explicitly display $L = L_0/\gamma = 2.40$.

#### 6.4 Twin Paradox explanation attributes the age gap to "time dilation during acceleration phases", and `E3(0, 10)` plots off-canvas — **Must fix**
- **Evidence:**
  - `CanvaAI/spacetimeGraph.html:420`: `"The traveling twin ages less due to time dilation during acceleration phases."` This is a common misconception. Even with an instantaneous turnaround, the travelling twin ages less (`4 + 4 = 8` vs `10`) because they switch inertial frames and follow a bent worldline in Minkowski spacetime (shorter total proper time along the two inertial segments).
  - `CanvaAI/spacetimeGraph.html:941-954`: `E3(0, 10)` plots at `y = 300 − 10×50 = −200`, completely off the top of the 600 px canvas at 100% zoom, and `selectedEvents = [0, 2]` only calculates Earth's interval (`Δs² = 100`) without ever showing the travelling twin's proper time (`4 + 4 = 8`).
- **Suggested fix:** Correct the explanation to explain that switching inertial frames breaks the symmetry and produces a smaller total proper time along the travelling twin's two-segment worldline. Scale the Twin Paradox coordinates to fit on screen at 100% zoom (e.g. `(0, 0) → (1.5, 2.5) → (0, 5)` giving `Δτ_Earth = 5` vs `Δτ_ship = 2 + 2 = 4`) and display both twins' proper times.

#### 6.5 Coordinate/formula mismatch (`ct` vs `t`), exact-zero lightlike test, IB symbols, and axis labels — **Should fix**
- **Evidence:**
  - `CanvaAI/spacetimeGraph.html:344, 566, 731-754`: Axes and sliders are labelled `ct`, yet the calculation panel displays `Δt` and `Δt'` without `c` (and without units, e.g. light-years or `m`).
  - `CanvaAI/spacetimeGraph.html:736-738`: Checks exact `interval === 0` for `Lightlike`; floating-point clicks/drags almost never hit exact `0`.
  - `CanvaAI/spacetimeGraph.html:431-432`: Uses `Δτ = Δt / γ` and `L₀ = γL`; IB FE2025 Data Booklet writes `Δt = γ Δt₀`, `L = L₀/γ`, `(Δs)² = (cΔt)² − (Δx)²`, and `tan θ = v/c`.
  - `CanvaAI/spacetimeGraph.html:571-572`: `ct'` and `x'` labels stay fixed near the unprimed axes instead of moving with the rotated axes.
  - `CanvaAI/spacetimeGraph.html:757, 765`: Unguarded `MathJax.typesetPromise` throws `TypeError` when MathJax has not loaded yet (logged in Brief 02).
- **Suggested fix:** Label calculations `cΔt` and `cΔt'` (or state natural units `c = 1`, e.g. years and light-years), use a tolerance (`Math.abs(interval) < 0.05`) for lightlike classification, match IB FE2025 Data Booklet notation (`Δt = γΔt₀`, `L = L₀/γ`), and position the `ct'` and `x'` labels at the tips of the moving axes.

---

### 7. `CanvaAI/energyTransferGenerator.html`

#### 7.1 Feedback headline rounds small answers (`A`, `x`) to 2 d.p., printing `0.00 m²` or `0.01 m²` next to working showing `0.0063 m²` — **Must fix**
- **Evidence:** `CanvaAI/energyTransferGenerator.html:643, 659, 674, 681`. While the working section formats `A` and `x` to 4 decimal places (`A = 0.0063 m²`), `showFeedback()` always uses `.toFixed(2)`. Captured live in Sample 2: `answer = 0.00625 m²`, feedback read `"✓ Correct! Your answer of 0.01 m² is correct."` In 88 generated Area questions, **3** rounded to `"0.00 m²"` in the feedback headline.
- **Suggested fix:** Format both the feedback headline and the working steps using significant figures (e.g. 2–3 s.f., or scientific notation for values `< 0.01`) consistently.

#### 7.2 2% grading tolerance marks valid 2-significant-figure IB answers wrong (~12% of questions) — **Must fix**
- **Evidence:** `CanvaAI/energyTransferGenerator.html:495-500, 616-617`. Generated inputs routinely have 2 s.f. (e.g. `A = 0.014 m²`, `x = 0.023 m`, `ΔT = 52 K`), so an IB student properly rounds the final answer to 2 s.f. Because rounding to 2 s.f. can shift a value by up to 5% (e.g. `1.04 → 1.0` is 3.8%), **58 out of 500** generated questions (11.6%) failed the hardcoded 2% tolerance when answered to 2 s.f.
- **Suggested fix:** Widen the tolerance to at least 5% (or check whether the student's answer matches the true answer when both are rounded to 2 s.f. or 3 s.f.), and state the expected precision next to the input box.

#### 7.3 Independent random `Q/t` creates unrealistic physical values and contradicts the material context — **Must fix**
- **Evidence:** `CanvaAI/energyTransferGenerator.html:495-538`.
  - When solving for `k`, `A`, `ΔT`, or `x`, `Q/t` is picked independently between `1000 W` and `11000 W`. In 500 trials, this produced temperature differences up to **`2155 K`**, wall/plate thicknesses up to **`23.8 m`** (`11/106` length questions `> 5 m`), and `k` values incompatible with the stated scenario.
  - Contexts are paired randomly with `k ∈ [10, 400]`: Sample 1 put `k = 317.6 W m⁻¹ K⁻¹` (gold/copper) on `"a wall between a warm room and cold exterior"`, and `"an insulating material"` regularly gets metallic `k > 200 W m⁻¹ K⁻¹`.
- **Suggested fix:** Pair each context scenario with a realistic range of `k`, `A`, `x`, and `ΔT` (e.g. copper `k ≈ 385–400`, brick/concrete wall `k ≈ 0.5–1.5`, insulation `k ≈ 0.03–0.08`), compute `Q/t = kAΔT/x` from those realistic inputs, and then hide whichever variable is being asked for.

#### 7.4 Incorrect slash unit `W/m·K`, non-booklet equation symbols, misleading "Paper 1A" badge, and given `ΔT` giveaway — **Should fix**
- **Evidence:**
  - `CanvaAI/energyTransferGenerator.html:391, 468, 580, 635`: Writes thermal conductivity unit as `W/m·K` without parentheses (mathematically ambiguous — reads as `(W/m)·K`). IB FE2025 requires **`W m⁻¹ K⁻¹`**.
  - `CanvaAI/energyTransferGenerator.html:387`: Displays `Q/t = kA(ΔT/x)` instead of the IB FE2025 Data Booklet form $\frac{\Delta Q}{\Delta t} = kA\frac{\Delta T}{\Delta x}$, and uses `"heat transfer"` instead of IB's `"thermal energy transfer"`.
  - `CanvaAI/energyTransferGenerator.html:402, 493, 555`: Randomly labels half the questions `"Paper 1A Question"` even though IB Paper 1A is multiple choice and every question here is free-response numerical entry.
  - `CanvaAI/energyTransferGenerator.html:507-527`: Lists `T₁`, `T₂`, **and** already-subtracted `ΔT` in the Given box, removing the temperature-difference step (and switches `°C` to `K` without comment).
- **Suggested fix:** Use $\frac{\Delta Q}{\Delta t} = kA\frac{\Delta T}{\Delta x}$ and `W m⁻¹ K⁻¹`, use `"rate of thermal energy transfer"`, remove the random `"Paper 1A"` label (or label all as Paper 2 / practice calculations), and omit pre-computed `ΔT` whenever `T₁` and `T₂` are given.

#### 7.5 Narrow B.1 coverage — **Idea**
- **Evidence:** `CanvaAI/energyTransferGenerator.html:2, 382`. Titled `"Thermal Energy Transfer Practice"` (`DP Physics B1`), but covers only conduction.
- **Suggested fix:** Either rename the title to `"Thermal Conduction Practice (B.1)"` or later add modes for Stefan–Boltzmann radiation ($L = \sigma A T^4$), Wien's displacement law ($\lambda_{\max}T = 2.9\times 10^{-3}\text{ m K}$), and apparent brightness ($b = \frac{L}{4\pi d^2}$).

---

## Questions for the Builder

1. **`relativisticVelocity.html`**: Once the duplicate `<script>` tag is fixed, should relativistic momentum and kinetic energy be removed completely (to match FE2025 A.5) or moved into a collapsed "Extension" section?
2. **`dynamicFriction.html`**: For random questions, should the generator stay on Earth (`g = 9.8 N kg⁻¹`) by default and keep other planets opt-in, or keep random planets while excluding the Sun and guaranteeing $F\sin\theta < mg$?
3. **`suvatGenerator.html`**: Do you want to keep the $s = vt - \frac{1}{2}at^2$ template as an extra challenge (derived from the booklet), or restrict the generator strictly to the four IB FE2025 Data Booklet equations?
4. **`energyTransferGenerator.html`**: Should this page be retitled specifically to Thermal Conduction, or kept as B.1 Thermal Energy Transfers with plans to add radiation/Wien questions later?

---

## What My Tools Couldn't Do

- **Live GitHack / CDN loading:** Outbound network access is blocked in this VM, so live `raw.githack.com` URLs and external CDN scripts (MathJax, KaTeX, Tailwind) could not be fetched over the internet. All seven pages were served locally over HTTP and executed in headless Chrome; on `dynamicFriction.html` and `spacetimeGraph.html`, `window.MathJax.typesetPromise` was stubbed after recording the unguarded `TypeError` so the physics generators could still be tested.
- **Official IBO PDF:** I could not download the IBO PDF directly; FE2025 syllabus scope and Data Booklet equation forms were verified against the IB FE2025 curriculum definitions maintained in `mvphysics-lab`.
