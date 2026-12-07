# Artemis — SmartFan product-design portfolio

One-page static site for **ME 392M Product Design**, Fall 2026.  
Plain HTML and CSS. No build step, no framework, no JavaScript.

```
index.html    all text and section structure
style.css     all visual design (commented by component)
assets/       every figure, named NN-short-name.ext
```

Open `index.html` in a browser to preview. That is the whole local workflow.

---

## How the code maps to the page

Each required assignment section is marked in `index.html` with a banner comment:

```html
<!-- ===== SECTION 5: HOUSE OF QUALITY ================================= -->
<section class="content-section" id="hoq">
```

The `id` is what the sticky nav uses (`href="#hoq"`). To add, rename, or reorder a section, change both the `<section>` and the matching `<a>` in the header nav.

| Section | `id` | Where to edit the words |
|---|---|---|
| Mission statement | `#mission` | Opening paragraphs in that section |
| Customer needfinding | `#needfinding` | Methods, interview list, weight-5 needs |
| Persona | `#persona` | The Alex table (and the caption under the photo) |
| Black box & functional model | `#models` | Intro text; replace starter diagrams with figures |
| House of Quality | `#hoq` | Intro + the full-width figure |
| Idea generation | `#ideation` | Method note + four figures |
| Preliminary prototyping | `#prelim` | Caption what the 11/17 MVP proved |
| User feedback | `#feedback` | Replace the TODO box with 4–6 real bullets |
| Concept selection | `#selection` | Caption the Pugh chart (datum, criteria, winner) |
| Final prototypes | `#prototypes` | Works-like / looks-like text, photos, optional video |
| Beta prototype plans | `#beta` | Architecture paragraph + CAD figures |
| Future work | `#future` | Punch-list bullets |

**Key metric** callouts live in `<aside class="metric">` (or `class="metric metric-todo"` when the number is still a suggestion). Edit the `<p>` inside the aside.

**Look and layout** are in `style.css`, grouped under `=====` headings: tokens (colors, type), nav, hero, sections, metrics, figures, the wide HoQ figure, YouTube embeds, tables, starter black-box diagrams, TODO boxes, and responsive / print rules. Change a color once in `:root` at the top.

---

## How to add an image

1. Export or save the file into `assets/` using the name already written in the figure caption, for example `assets/05-hoq.png`.
2. In `index.html`, find the matching `<img>` and change

   ```html
   <img src="assets/05-hoq.placeholder.svg" alt="...">
   ```

   to

   ```html
   <img src="assets/05-hoq.png" alt="House of Quality, 22 customer needs by 25 engineering requirements">
   ```

3. Rewrite the `<figcaption>` in plain language (what the figure is, any number it shows). Delete the nearby `<div class="todo">` once that item is done.

Image naming is consistent: `assets/NN-short-name.png` (`.jpg` or `.webp` is fine — just match the `src`). Placeholders used tonight are SVGs so the empty layout still renders.

| File you should add | What goes in it |
|---|---|
| `assets/00-hero.png` | Clean three-quarter photo of the works-like unit |
| `assets/02-needfinding-survey.png` | Survey charts (only n = 14 is already documented — do not invent stats) |
| `assets/02-needfinding-needs.png` | Full 22-need weighted list, and optionally the combined scenario |
| `assets/03-persona.png` | Sketched headshot or a trainer-setup photo |
| `assets/04-blackbox-before.png` | Scanned before black box (Oct 8) |
| `assets/04-blackbox-after.png` | After black box |
| `assets/04-functional-before.png` | Before functional model |
| `assets/04-functional-after.png` | After functional model |
| `assets/05-hoq.png` | **Wide export of the full HoQ matrix** — this is the most important figure |
| `assets/06-ideation-mindmap.png` | Mind map |
| `assets/06-ideation-635.png` | 6-3-5 or C-Sketch sheets |
| `assets/06-ideation-triz.png` | TRIZ on HoQ conflicts |
| `assets/06-ideation-sketches.png` | The five detailed redesign sketches |
| `assets/07-prelim-01.png` … `07-prelim-03.png` | At least three 11/17 preliminary-prototype photos |
| `assets/08-feedback.png` | Demo or trial photo, or scanned notes |
| `assets/09-pugh.png` | Pugh chart or decision matrix |
| `assets/10-works-like-01.png`, `10-works-like-02.png` | Functional unit, plus UI or internals |
| `assets/10-looks-like-01.png`, `10-looks-like-02.png` | A **separate** looks-like artifact (clean housing or CAD render) |
| `assets/11-cad-assembly.png` | Beta assembly |
| `assets/11-cad-exploded.png` | Exploded or section view |
| `assets/11-cad-boards.png` | Power and control board schematic or layout |

Keep photos reasonably sized (about 1600–2000 px on the long edge, compressed JPEG or PNG) so the site stays fast.

Drive links already on the page (needs list, Assignment II workbook, HoQ First Pass, VoC) must be set to **anyone with the link can view**, or replaced with a PNG/PDF export. Do **not** upload or link the “Customer Needs Statements” doc — that file is for the multimeter project.

---

## How to add a video

1. Upload the demo to YouTube. Unlisted is fine for a course grader.
2. In `index.html`, section 10 (`#prototypes`), delete the video TODO box.
3. Uncomment the `<div class="embed">…</div>` block and replace `VIDEO_ID` in

   ```html
   src="https://www.youtube.com/embed/VIDEO_ID"
   ```

The CSS already gives that iframe a 16:9 frame (search `===== 9. EMBEDS` in `style.css`).

If the fan does not run in a short window, skip the video. Keep the stills, write a short punch list in Future work, and submit.

---

## How to preview locally

- Double-click `index.html`, or in a terminal:

  ```bash
  # from this folder
  open index.html          # macOS
  xdg-open index.html      # Linux
  start index.html         # Windows
  ```

- Or drag the file into Chrome. There is nothing to compile or install.
- After each save, refresh the browser (a hard refresh if a new image does not appear).
- Before you turn in the URL, also open the **published** site in a private / incognito window, logged out, and click every nav link and Drive file.

---

## How to publish (GitHub Pages)

The public repo for this site is intended to be `https://github.com/ShareJas/prodes-fan-portfolio`.  
The expected site URL is `https://sharejas.github.io/prodes-fan-portfolio/`.

If Pages is not on yet:

1. Open the repo on GitHub → **Settings** → **Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Set **Branch** to `main` and the folder to `/ (root)`.
4. Click **Save**. The site usually appears in one to two minutes, sometimes up to ten.

To update after that (from this folder, once `git` remotes are set):

```bash
git add index.html style.css assets README.md
git commit -m "Fill portfolio figures and captions"
git push
```

GitHub Pages rebuilds from `main`. The professor is given the **site** URL, not the repo URL. The repo is public, so commits are visible if someone goes looking, but the Canvas link itself does not show history.

---

## Per-section checklist

What the assignment asks for, and a metric to put in the callout.

1. **Mission statement** — Who it is for, what job it does, and what “good” means. Metric: planned sessions finished without a mid-session adjustment (qualitative is fine if you do not have a test number yet).
2. **Customer needfinding** — CNA, observations / interviews, and survey results. Metric already on the page: 5 interviews, survey n = 14, 22 weighted needs. Add charts; do not invent further statistics.
3. **Persona** — At least one persona. Metric: one primary composite (Alex) tied back to the interviews and the combined scenario. Add a visual if you have one.
4. **Black box and functional model, before and after** — Four diagrams. Metric: a complete before/after pair, with one sentence on what changed.
5. **Full House of Quality** — Aim for 20+ customer needs and 20+ engineering requirements. Metric: CN × ER counts, plus the top-five technical-importance ERs with units once you export the house.
6. **Idea generation** — Class methods, shown. Metric: number of concepts, and all four methods visible (mind map, 6-3-5/C-Sketch, TRIZ, five sketches).
7. **Preliminary prototyping** — The 11/17 proof of direction, not the final unit. Metric: what it proved (e.g. 12 V motor spin at 1 ft scale) and what later changed. At least three photos.
8. **User feedback** — Real testers on a prototype. Metric: number of testers and one design change you would make. No invented quotes.
9. **Concept selection** — Pugh chart or decision matrix. Metric already started: 11/16 lock-in (775-class motor, printed crossflow impeller, no oscillation). Add datum, criteria, and scores from the chart.
10. **Final prototypes** — One works-like proof of concept and one looks-like industrial-design prototype, clearly labeled as two artifacts. Metric: one measured number if the unit runs (outlet velocity or dBA); otherwise honest stills plus a punch list.
11. **Beta prototype plans (CAD)** — The next unit, not a finished beta. Metric: 3–6 CAD or schematic views and a short architecture note (split boards, heater safety, finished housing).
12. **Future work** — What is still open after the semester prototype. Metric: a dated punch list, and the first test you will actually run.

---

## Already drafted vs. still TODO

**Drafted in the page (from the Assignment II / portfolio drafts — no invented survey numbers or quotes):**

- Mission statement
- Needfinding methods, five interview settings, recurring findings, weight-5 needs, survey n = 14
- Persona table for Alex, with a tie-back caption
- Starter before/after black-box sketches (clearly labeled as temporary)
- HoQ context (20 × 25 first pass, links to the Drive files)
- Ideation methods named; 11/17 preliminary-prototype description
- Selection outcome (11/16 architecture lock-in)
- Works-like architecture description; beta architecture plan
- Future-work punch list

**Still TODO (marked on the page in yellow boxes and placeholder figures):**

- Every photograph, sketch scan, HoQ export, Pugh chart, survey chart, CAD view, and the optional demo video
- Official before/after class diagrams (replace the starter HTML boxes)
- User-feedback bullets from real testers
- Top-five HoQ engineering requirements with target values
- Optional mission sentence on sleep/wake, only if you want that in scope
- Last name in the hero and footer, if you want it shown
- Drive-link sharing set to “anyone with the link can view”

Search the HTML for `TODO` or `class="todo"` to jump through the remaining work.
