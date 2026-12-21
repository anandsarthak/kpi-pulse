# KPI Pulse: Automated Weekly KPI Report Web App

By **Sarthak Anand**

> **Sample project with synthetic data.** The sample store data is generated. Upload your own CSV; it never leaves your browser.

- **Live app:** https://anandsarthak.github.io/kpi-pulse/

![KPI Pulse: Automated Weekly KPI Report Web App](screenshots/dashboard.png)

A browser-only web app that turns any daily CSV into a weekly performance report:
KPI tiles with period-over-period change, a daily trend with unusual days marked, a driver
breakdown by channel/region/any text column, and a written report you can copy into email or Slack.

*Portfolio sample: the store data is synthetic.*

## Run it
```bash
python -m http.server 8000      # any static server works
# open http://localhost:8000
```
Or host the folder on GitHub Pages, Netlify or Vercel. There is no backend and no build step.

## How it works
| Part | What it does |
|---|---|
| Column detection | Finds the date column (ISO or US format), numeric metrics and text dimensions (2–40 values) |
| Ratios | Adds average order value, ROAS, CAC and conversion rate when matching columns exist |
| Periods | Last 1, 4 or 13 weeks ending on the latest date, compared with the same number of weeks before |
| Drivers | Change in the chosen metric by each value of the chosen dimension |
| Unusual days | Compares each day with the median of the same weekday over the previous 4 weeks; flags robust z-score > 4 |
| Watch-outs | Flags any segment where a ratio metric (ROAS, CAC, conversion) moved the wrong way by 15%+ |
| Report | A built-in, rule-based analyst writes the summary, drivers, watch-outs and next steps in the browser |

## Files
- `index.html` — the whole app (HTML, CSS, JavaScript; PapaParse from cdnjs, with a built-in CSV fallback)
- `sample_store_data.csv` — 2,920 rows: Dec 2024 – Nov 2025, 4 channels × 2 regions
- `screenshots/` — dashboard and report views

Full write-up: [Case_Study.pdf](Case_Study.pdf).

## Copyright

© 2026 Sarthak Anand. All rights reserved. Published for viewing only: please do not copy, reuse or present any part of it as your own. See [LICENSE](LICENSE).
