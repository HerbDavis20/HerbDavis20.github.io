# CLAUDE.md

This repo is a GitHub Pages site (`HerbDavis20.github.io`): a data science / economics coursework portfolio. It also holds the raw data, Vega-Lite chart specs and Jupyter/Colab notebooks behind the charts. It has no build system, package manager, tests or CI. GitHub Pages serves the files exactly as they are committed to `main`.

## Site pages

- [index.html](index.html): the "Portfolio" page, with one section per weekly task (W1–W10). It started from a course template, so it still carries many explanatory HTML comments.
- [project.html](project.html): the final project, an analysis of Bitcoin's reaction to VIX spikes. Its data and specs live in [project_files/](project_files/). It loads MathJax for formulas.
- [whs-calculator.html](whs-calculator.html): a self-contained World Handicap System golf calculator in vanilla JS. It saves rounds in `localStorage`. It is unrelated to the charts.
- [index.css](index.css): the shared dark theme (`#272727` background, white text), with `.header-container`, `.navbar` and `.nav-button` for the top nav. `whs-calculator.html` uses its own inline styles.
- `page3.html` is an empty placeholder.

The nav bar is duplicated by hand in each page's `<header>`. A new page needs its link added to every page. `project.html` currently has no link to the WHS calculator.

## How charts are embedded

Charts are Vega-Lite v5, rendered with `vega@5`, `vega-lite@5` and `vega-embed@6` loaded from jsDelivr. The pattern is:

```html
<figure id="LocationN" style="width: 70%; height: 400px;"></figure>
...
<script>
  let figure_N_spec = "https://raw.githubusercontent.com/HerbDavis20/HerbDavis20.github.io/refs/heads/main/<path>.json";
  vegaEmbed('#LocationN', figure_N_spec)
</script>
```

Points to watch:
- Specs are loaded from **raw.githubusercontent.com URLs on `main`**, not from relative paths. A new or edited spec does not appear on the live site until it is committed and pushed. Opening the page locally still shows the pushed version.
- File names with spaces must be URL-encoded in these URLs (`%20`), for example `final%20week%20tasks/W10chart.json`.
- Paths are case-sensitive on GitHub even though macOS is not. For example, git tracks `project_files/chart4_frequencydistribution.json` but the local disk shows `CHART4_...`. Use `git mv` to change a file name's case, and check names against `git ls-files`.
- Some figures embed specs from other repos (`RDeconomist/...`, `EconomicsObservatory/courses`).
- The W6 section of `index.html` builds nine charts in a JS loop: one shared inline Vega-Lite spec, with each chart's data from a `w6_task_apidata_files/employment_level_*.json` URL.
- Specs usually point their own `data.url` at raw GitHub CSV/JSON files in this repo, so moving or renaming a data file can break a chart without any local error.
- `#LocationN` ids must be unique within a page. Check the highest N in use before adding a figure.

To check a page locally, run `python3 -m http.server` in the repo root and open `http://localhost:8000/`.

## Directory map

| Path | Contents |
|---|---|
| root `*.json` (`wk1_*`, `week2_*`, `week3_*`, `W3_*`, `W4_*`, `W5_*`, `visualization.vl.json`, `map.json`, `world_choropleth_map.json`, `chart_with_filter.json`) | Vega-Lite specs for the early weekly tasks |
| root `*.csv`, `*.geojson`, `*.topojson` | Data and geo boundaries for those specs (UK LADs, India ADM1, world map). `geoJSON india` is a duplicate of `geoBoundaries-IND-ADM1_simplified.geojson` |
| `W9_Maps/`, `W10_advanced_analytics/`, `W10_bigdata/`, `final week tasks/` | Later weekly specs, data and notebooks |
| `w6_task_apidata_files/` | Employment-level JSON pulled from an API for W6 |
| `project_files/` | Final project specs, data and notebooks. Many draft versions exist; the live ones are whichever `project.html` references (usually the `...FINAL` / `FINALFINAL` names) |
| `Backtesting/`, `PennyStocker/` | Personal trading/backtesting notebooks on SPY (not on the site) |
| `Environmental_Economics/`, `OM data for charts/`, `json files for Communication economics charts/` | Material for other modules (OBR / non-dom data, Communication Economics charts) |
| `google colab files/`, `w9 COLAB files/`, `python workshop*/`, `Python Scripts (...)/` | Course notebooks and workshop exercises |

Analysis is mostly done in Google Colab. The pages link to the Colab notebooks, and copies of many of them are kept here as `.ipynb` files.

## Repo housekeeping

- The repo sits in a OneDrive-synced folder. Files have CRLF line endings, and `git status` often lists many files as modified with no content change (line endings or metadata only). Check with `git diff --ignore-all-space` before assuming a file changed, and don't commit those changes along with real edits.
- Commit messages are informal ("upload", "changes"). Work is committed directly to `main`, and pushing to `main` is what deploys the site.
- Don't delete stray folders, drafts or zips (`New folder/`, `drive-download-*`) without asking.
