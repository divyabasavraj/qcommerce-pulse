# Q-Commerce Pulse

**A live customer-feedback monitor for India's quick-commerce apps: Blinkit, Zepto, Swiggy Instamart and BigBasket.** New Play Store reviews are collected every day and sorted into complaint themes. Every week the customer-experience team gets an action list, and every month a decision memo ranking what to fix and what it's worth. Each report then checks whether the previous one's flags and predictions came true.

**Dashboard:** https://divyabasavraj.github.io/qcommerce-pulse/ (rebuilt daily)

> **Latest result (November 2026, 54,805 reviews).** The most valuable fix is **refund and support at Zepto**: 18.1% of its reviews, averaging 1.21 stars. Halving those complaints would lift its average review rating from 3.37 to an estimated 3.59. Refund and support is the #1 fix at all four apps. Last month's memo made 8 predictions, and **7 came true**. The miss, BigBasket's rating, was flagged for a look.

## The decision

| | |
|---|---|
| **Who decides** | Head of Customer Experience at a quick-commerce company, with Operations, Product and Support |
| **What they decide** | Weekly: what to act on now. Monthly: which 3 problems get money and people. |
| **Options** | Fix delivery speed, missing items, refunds, fees, app bugs or partner behaviour. They can't fix everything at once. |
| **What the data says** | Complaint themes, trends, unusual weeks, and how each app compares with its competitors |
| **Recommendation** | Ranked fixes, each with an estimated rating gain |
| **How we'll know it worked** | Every week and month, the system scores the previous report's flags and predictions |

## What it produces

| Output | Cadence | Example |
|---|---|---|
| **Dashboard** | Daily | [5 pages](https://divyabasavraj.github.io/qcommerce-pulse/): overview, trends, top fixes, competitor comparison, method |
| **Weekly action list** | Every week, once late reviews have arrived | [`reports/weekly/2026-11-23.md`](reports/weekly/2026-11-23.md): metrics outside their expected range, actions, follow-up on last week's flags, competitor view |
| **Monthly decision memo** | 1st–3rd of each month | [`reports/monthly/2026-11.md`](reports/monthly/2026-11.md): top 3 fixes per app with impact sizing, competitor comparison, next month's predictions, scorecard for last month's |

All reports are written and committed by GitHub Actions, with no one running them by hand. Nine weekly reports and five monthly memos so far.

### From the November memo: top fix per app

| App | #1 fix | Share of reviews | Their avg rating | App avg rating | If halved |
|---|---|--:|--:|--:|--:|
| Zepto | refund / support | 18.1% | 1.21 | 3.37 | **3.59** (+0.22) |
| BigBasket | refund / support | 8.0% | 1.31 | 3.79 | **3.90** (+0.10) |
| Instamart | refund / support | 6.6% | 1.26 | 4.07 | **4.16** (+0.10) |
| Blinkit | refund / support | 4.8% | 1.49 | 4.13 | **4.19** (+0.06) |

## How it works

```mermaid
flowchart LR
    ps([Google Play<br/>4 apps]) --> col[Daily collector<br/>dedupe, drop names,<br/>mask phones/emails]
    col --> store[(Parquet + DuckDB<br/>~385k reviews)]
    store --> clf[Theme classifier<br/>TF-IDF + logistic regression]
    clf --> sql[SQL metrics<br/>expected-range alerts]
    sql --> wk([Weekly action list])
    sql --> mo([Monthly memo])
    sql --> dash([Dashboard])
```

1. **Collect.** A GitHub Actions job pulls new reviews every day. A 6-month backfill gave trends from day one. Data lives as monthly Parquet files in this repo's [`data` release](../../releases/tag/data), not in git.
2. **Clean.** Every data issue gets a decision and a reason in the [data-quality report](docs/DATA_QUALITY.md). For example, copy-paste and link reviews are excluded, and reviews before 6 May are excluded because they're skewed.
3. **Label themes, checked against people.** I hand-labelled 300 reviews into 8 themes. A local LLM (qwen2.5 7B) labelled 3,000 more, and a fast classifier learned from those. On 200 held-out hand-labelled reviews it scores **macro-F1 0.59**, statistically the same as the LLM (0.60), but it's about 10,000× faster: all ~385k reviews take under 20 seconds on a laptop. Details: [label evaluation](docs/LABEL_EVAL.md), [classifier evaluation](docs/CLASSIFIER_EVAL.md).
4. **Alert only on real changes.** A week is flagged when a metric falls outside its last 8 weeks' mean ± 3 standard deviations (or ± 3 sampling errors, if larger). Backtesting gave 0.7 alerts a week, down from 2.5 at the first setting. That's few enough that each one gets read ([calibration](docs/ALERT_CALIBRATION.md)).
5. **Size the impact.** For each theme: how much would the app's average review rating rise if those complaints were halved?
6. **Close the loop.** Each memo makes no-change predictions for next month, then scores them in the following memo.

## AI is checked by code

- **Every number in every report comes from SQL**, never from the language model.
- The weekly summary is written by a small local model (qwen2.5 3B) and then **fact-checked by code** against the computed numbers before it's published.
- **The monthly summary is written by code, not the model.** In testing, 2 of 3 model-written memo summaries passed the fact check but were still false, such as "Zepto's average rating stayed above 3.25" when it was 3.24. Rules only catch known patterns, so the richer monthly memo doesn't use the model.
- All theme labels, the LLM's included, are scored against my own hand labels.

## Limitations

- **Review ratings aren't the Play Store rating.** The Play Store uses its own weighting, so the figures here are averages of review stars.
- **The rating gains are estimates, not causal.** They assume that removing complaints removes their ratings, and they say nothing about what a fix costs.
- **The theme classifier is imperfect** (macro-F1 0.59). It's weakest on partner behaviour and stock availability, where there are few examples.
- **Play Store reviewers aren't all customers.** Unhappy customers are more likely to write reviews, and reviews in the app or on social media aren't covered.
- **The Diwali deep-dive isn't written yet**, so the memo's deep-dive section is still empty.
- `google-play-scraper` is unofficial and could break if Google changes its site.

## Privacy

Only public reviews are collected. Reviewer names and profile images are never stored, and phone numbers and emails in review text are masked.

## Run it

```bash
uv sync
uv run python -m qpulse.collect              # daily incremental collection (CI runs this every day)
uv run python -m qpulse.collect --backfill   # pull the last 6 months
uv run python -m qpulse.quality              # -> docs/DATA_QUALITY.md
uv run python -m qpulse.classify --evaluate  # -> docs/CLASSIFIER_EVAL.md
uv run python -m qpulse.weekly               # weekly action list (needs Ollama for the summary; --no-llm skips it)
uv run python -m qpulse.monthly              # monthly memo
uv run pytest
```

The dashboard is an [Observable Framework](https://observablehq.com/framework/) site in `dashboard/` (`npm install && npm run dev`).

**More:** [plan](PLAN.md) · [project log](docs/PROJECT_LOG.md): every decision and failure, including a silent-truncation bug caught by the coverage check and a timezone bug where the laptop stored IST and CI stored UTC

Stack: Python · DuckDB · SQL · scikit-learn · Ollama (qwen2.5) · Observable Framework · GitHub Actions · GitHub Pages · ₹0 budget
