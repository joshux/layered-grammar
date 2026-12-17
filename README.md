# A Layered Grammar of Graphics

A short Quarto book teaching Hadley Wickham's 2010 paper, *A Layered Grammar of Graphics*, in the narrative and activity-oriented style of *Lessons in Statistical Thinking*.

## Build

From this directory, run:

```powershell
quarto render
```

The HTML book is written to `docs/`. To preview locally, run `quarto preview`; embedded webR code cells need a local HTTP server and a modern browser.

## Contents

- `index.qmd` — the tutorial, including editable R examples, learning checks, activities, and a Minard reconstruction.
- `Glossary.qmd` — terms used throughout the lesson.
- `data/` — Minard troop and city coordinates from the `HistData` R package.
- `_extensions/coatless/webr/` — the Quarto webR extension used for in-page R cells.

The tutorial is based on: Hadley Wickham (2010), “A Layered Grammar of Graphics,” *Journal of Computational and Graphical Statistics*, 19(1), 3–28. https://doi.org/10.1198/jcgs.2009.07098.
