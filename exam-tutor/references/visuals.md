# Visual-First Diagrams Guide

## 1. When to Draw
Include a clean diagram on every diagnostic probe, Socratic question, worked example, faded example, misconception counter-example, and practice problem that involves physical geometry, motion, forces, impulses, graphs, or control volumes. Skip visuals only for pure vocabulary or meta questions.

## 2. Delivery Channels (Environment-Aware)
- **T3 Code (preferred):** Render inline HTML + `<svg viewBox="...">` via `html_preview` first, inspect the returned screenshot PNG with `read_file` for zero overlap or clipping, then display inline with `html_render` (`height: contentHeight`). Do not announce or restate the rendered visual in chat text.
- **Textbook / ProblemSet figures:** Crop directly from the PDF into `{topic-slug}/diagrams/{problem-id}.png` using PyMuPDF, inspect the PNG with `read_file`, and either embed via Markdown (`![fig](abs/path.png)`) or include the absolute path inside an `html_render` card.
- **Text above, card below (T3):** `html_render` always appears above the final reply. When the learner should read text before the card, send that text with `send_to_user` first, then call `html_render`, then end with at most one short line.
- **Textbook figure inside a card:** embed the cropped PNG as a base64 `data:image/png` URI in an `<img>` inside the card (white background box so the book art stays readable in dark mode).
- **Answer leaks:** T3 Code / Claude Code "prompt suggestions" (Tab ghost text) predict the learner's next reply and can show the answer. Turn them off with `"promptSuggestionEnabled": false` and env `CLAUDE_CODE_ENABLE_PROMPT_SUGGESTION=false` in settings.json.
- **Non-T3 fallback:** Save a clean matplotlib PNG (`matplotlib.use("Agg")`) to `{topic-slug}/diagrams/{name}.png` and embed with Markdown image syntax.

## 3. T3 Code HTML & SVG Rules
- Leave `html`, `body`, and the outer wrapper with no background color, border, outer card, banner title, or side padding. Never use `vh` or `height: 100%`.
- Inner panel cards: `background: var(--card); border: 1px solid var(--border); border-radius: var(--radius); padding: 16px;`.
- Use T3 CSS theme variables only (no hardcoded colors, decorative gradients, or drop shadows):
  - Bodies, walls, surfaces, structural geometry: stroke `var(--foreground)`, solid fill `var(--secondary)`, hatching/dimensions `var(--muted-foreground)`.
  - Velocity, acceleration, and motion vectors (`v`, `ω`, `a`): `var(--chart-1)`.
  - Force, impulse, and moment vectors (`F`, `W`, `N`, `M`): `var(--chart-2)`.
  - Axes, datums, dashed guides, reference lines: `var(--muted-foreground)`.
  - Unknowns (`?`), contradictions, error highlights: `var(--destructive)` or `var(--warning)`.
- Typography & sizing: `var(--font-sans)` for all text, including numbers and units, minimum `12px` text inside SVGs, explicit `viewBox` with `width: 100%; height: auto; display: block;`, and unique `<marker>` IDs per color and panel (`id="arrow-v-p1"`).

- The file passed to `html_preview` / `html_render` must be a full document starting with `<!doctype html>`.
- Arrowheads: `markerUnits="userSpaceOnUse"` with ~10–12 px markers, or heads scale with stroke width and become huge.
- Equations: native MathML (`<math display="block" displaystyle="true">`, ~25–27 px, serif italic), not monospace text. In chat Markdown use plain `$...$` / `$$...$$`; never `\Large` or other size macros (T3 flags them).
- Uniform text: every label, chip, hint and SVG `<text>` uses `var(--font-sans)` (no monospace anywhere). Never write `v_A1`-style underscores: use `<i>v</i><sub>A1</sub>` in HTML and `<tspan font-style="italic">v</tspan><tspan baseline-shift="sub" font-size="75%">A1</tspan>` in SVG.

### Card style (learner-preferred)
One outer card: bold title + grey subtitle with the givens; the figure; a row of given "chips" (`var(--secondary)`). For impulse-momentum a 3-panel `State 1 + Impulse = State 2` row with dashed `?` slots. Then stacked step boxes: completed steps = filled `var(--secondary)`; learner's turn = dashed `var(--destructive)` border with the unknown as a large `? `. Every worked/faded card has a **"Why this equation?"** box that says which givens select the principle. Keep one problem or step group per card (ADHD-friendly chunking).

## 4. Anti-Spoiler Checklist
- **Diagnostic / Socratic / Practice:** Draw ONLY givens (geometry, physical states, given speeds/vectors, given $F(t)$ or $v(t)$ curves). Mark unknown targets with `?`. Never draw unknown FBD reactions, hidden answer vectors (e.g., $\Delta\mathbf{p}$), deduced sign conventions, or shaded integral areas when the learner must deduce them.
- **Worked examples (ladder rungs a-b):** Draw full textbook-standard diagrams (e.g., a 3-panel `[State 1] + [Impulse] = [State 2]`, or `[FBD] = [Kinetic Diagram]`, with explicit positive coordinate axes).
- **Faded examples (ladder rung c):** Draw givens plus completed steps; mark learner-supplied vectors or terms as dashed `?` slots.
- **Misconception counter-examples (tutor loop step 4):** Draw a side-by-side comparison exposing the contradiction (e.g., vector tip-to-tail $\mathbf{v}_2 - \mathbf{v}_1$ vs. scalar speed difference).

## 5. Standard Diagram Templates
- **Before / After motion:** Two stacked rows separated by a dashed divider; rigid wall/surface hatched; motion vectors in `var(--chart-1)`.
- **3-Panel Impulse-Momentum (worked example):** Three horizontal boxes `[m v₁] + [Σ ∫ F dt] = [m v₂]` with explicit `+x, +y` axes.
- **F(t) / v(t) curve:** Clean axes with labeled end ticks (`0`, `t₂`), smooth path in `var(--chart-2)` (or `var(--chart-1)` for velocity); no integral shading during questions.
- **FBD = KD (worked example):** Side-by-side `[Free Body Diagram]` (`var(--chart-2)` forces/moments) `=` `[Kinetic Diagram]` (`var(--chart-1)` `m a_G`, `I_G α`).
- **Thermal / Control Volume:** Solid wall cross-sections (`var(--secondary)`), dashed control boundary (`var(--muted-foreground)`), heat/flow arrows (`var(--chart-2)` / `var(--chart-1)`).

## 6. PyMuPDF PDF Figure Cropping
Run via `your Python (any venv with PyMuPDF)`:

```python
import os, pymupdf
doc = pymupdf.open(r"E:\Downloads\ProblemSet.pdf")
page = doc[4]  # 0-indexed
rect = pymupdf.Rect(50, 100, 310, 320)  # points (72 dpi)
pix = page.get_pixmap(clip=rect, dpi=200)
pix.save(os.path.expanduser(r"~\study\exam-tutor\{topic-slug}\diagrams\fig_15_4.png"))
```
Always inspect the saved PNG with `read_file` before showing it to confirm clean framing and zero solution leakage.
