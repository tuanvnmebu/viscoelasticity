# Project notes for Claude Code

This folder is a **Quarto book** ("Viscoelasticity"): a website with interactive simulations, plus a PDF version. It is published to GitHub Pages by `.github/workflows/publish.yml` on every push to `main`.

The owner reads Vietnamese and prefers explanations in Vietnamese, with technical terms kept in English. **All content in the book itself must be in English.**

## Layout

- `_quarto.yml`: book settings, chapter order (grouped in parts A, B, C), PDF fonts and sizes.
- `index.qmd`: the Overview (chapter 0) with the clickable map of the notes.
- `00-*.qmd` … `10-*.qmd`: chapters 1–10 (there is no `02-*.qmd`: that chapter was merged into `01-elastic-viscous.qmd`).
- `authoring-guide.qmd`: appendix with syntax for authors.
- `styles.css`: website fonts and sizes. `mathjax-font.html`: website math font (default LaTeX-style; STIX Two optional).
- `figures/`: static figures. `figures/models-source.html` is the source of `figures/models.png`.
- `sims/*.html`: standalone interactive simulations; `sims/lib/plot.js` and `sims/lib/sim.css` are shared by them.
- `sims/*.png`: screenshot of each simulation, used in the PDF instead of the interactive version.
- `_extensions/sim/`: the `{{< sim file="name" height="500" caption="..." >}}` shortcode.
- `_HUONG-DAN-VI.md`: the owner's working guide in Vietnamese (not published).

## Conventions

- Each chapter: label `{#sec-...}` on the title, numbered equations `{#eq-...}`, a "Key terms" table, and a "Check yourself" question with a collapsed answer callout.
- Cross-reference with `@sec-...`, `@eq-...`, `@fig-...`, `@tbl-...`.
- Keep math in `$...$`.
- A new simulation needs both `sims/name.html` and `sims/name.png`. After changing any simulation, the overview map (`sims/overview-map.html`), or `figures/models-source.html`, regenerate the screenshots with `python tools/screenshots.py`.
- Adding a chapter: create the `.qmd`, add it to the right part in `_quarto.yml`, and add a box to the `COLS` list in `sims/overview-map.html`.

## Commands

```bash
quarto preview            # live preview
quarto render --to html   # quick website build into _book/
quarto render             # website + PDF (needs TinyTeX: quarto install tinytex)
python tools/screenshots.py   # refresh PNG fallbacks (needs: pip install playwright && playwright install chromium)
```

## Publishing to GitHub Pages (first time)

1. `gh auth login` (the owner must complete this in the browser).
2. `gh repo create viscoelasticity --public --source=. --push`
3. Enable Pages with GitHub Actions as the source:
   `gh api -X POST repos/{owner}/viscoelasticity/pages -f build_type=workflow`
4. Run the workflow: `gh workflow run publish.yml`, then watch it with `gh run watch`.
5. The site is at `https://{owner}.github.io/viscoelasticity/`.
