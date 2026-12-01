# AccessDelta — US pharma market access change desk (R02)

Public read-only site: GitHub Pages serves `docs/index.html`. Visitors browse, search, filter and copy briefs entirely in the browser (0 model tokens).

- `source/` — code (see `source/README.md`); `source/pipeline/watch.js` is the rule-based daily watcher.
- `data/` — canonical store, exports, R01 frozen snapshot (`data/r01-snapshot/`), R02 acceptance snapshot, watch state, watch run logs.
- `.github/workflows/update.yml` — manual / called update run. `morning-schedule.yml` — weekday 10:00 UTC schedule, **disabled by default**.

Research and analysis are informational, built from public sources with dates and locators; items marked 推断 are analysis, not source text.
