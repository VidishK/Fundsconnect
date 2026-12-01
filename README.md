# Fundsconnect

A quantitative mutual fund research site for comparing Indian funds, ranking them against peers in the same category, and finding overlapping stock holdings.

The backend is a FastAPI app that also serves a single-page frontend from `static/`.

## What it does

- **Rankings.** Scores funds inside their own category (each Excel sheet is treated as a category). You can rank with a named risk profile — Conservative, Balanced, Growth, or Aggressive — or with a continuous risk dial that blends Balanced into Aggressive.
- **Scoring.** Each metric is percentile-ranked within the category, then combined with profile weights. Missing long-horizon returns do not penalize newer funds. Higher-is-better metrics include CAGR, rolling returns, Sharpe, Sortino, upside capture, and information ratio. Lower-is-better metrics include downside capture, standard deviation, beta, P/E, TER, and VaR. The Aggressive profile flips beta so higher beta is rewarded.
- **Risk metrics.** The app can add parametric VaR and CVaR from a fund's standard deviation (and optionally CAGR).
- **Live NAV.** On demand, fund names are matched to AMFI scheme codes and the latest NAV is pulled from [mfapi.in](https://api.mfapi.in/mf). AMFI publishes NAV once per trading day, usually by 9–9:30pm IST. This feed does not include holdings.
- **Holdings overlap.** Once holdings are loaded, you can pick two or more funds and see shared companies and weights, or look up which funds hold a given company.
- **Data tab.** Upload Excel, CSV, or JSON; fetch holdings from a third-party fund search API (FinAPI / upvaly, not an official AMFI feed); and fill stock-level trailing P/E and P/B from Yahoo Finance via yfinance.

## Run locally

Python 3 and the packages in `requirements.txt` are required.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
uvicorn app:app --reload --port 8000
```

Open http://127.0.0.1:8000. Health check: http://127.0.0.1:8000/api/health.

Fund data is loaded from `funds.xlsx` if present, otherwise from `ranked.csv`. Header names are matched by keywords (for example "Sharpe Ratio" and "sharpe" both map to Sharpe). After a good holdings fetch, you can keep `holdings.csv` in the repo so overlap analysis still works after a restart.

## Docker

```bash
docker build -t fundsconnect .
docker run --rm -p 8000:8000 fundsconnect
```

## Deploy

[DEPLOY.md](DEPLOY.md) covers Render (Docker or the `render.yaml` blueprint) and Railway (`Procfile` / Dockerfile). The health-check path is `/api/health`. Render's free tier uses an ephemeral disk, so fetches and uploads can disappear after sleep or redeploy unless you commit updated data files.

## API

The main routes, also documented at the top of `app.py`:

| Method | Path | Purpose |
| --- | --- | --- |
| GET | `/` | Website |
| GET | `/api/health` | Health check |
| GET | `/api/profiles` | Risk profiles |
| GET | `/api/glossary` | Metric definitions |
| GET | `/api/funds` | All funds and metrics |
| GET | `/api/rank?profile=balanced` | Rank under a named profile |
| GET | `/api/rank/dial?t=0.6` | Rank on the balanced→aggressive dial |
| GET | `/api/fund/{name}` | One fund, scored in every profile |
| GET | `/api/overlap?funds=A,B` | Overlapping holdings |
| GET | `/api/nav/live` | Start or refresh live NAV |

## License

MIT
