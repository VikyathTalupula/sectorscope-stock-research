# SectorScope: Spotting high-growth Indian sectors from policy and news signals

**Status: planning / in progress**

**Research question:** Can government policy and news signals, read with deep learning, flag Indian sectors and
companies with high growth potential *before* their stock prices move?

**Inspiration:** Hindustan Aeronautics (HAL) rose roughly 6x over five years, and much of that followed defence
"Make in India" policy that was public before the price moved.

> This is an idea generator, **not** a price predictor or investment advice. The backtest is meant to report
> failures and false alarms honestly.

## Scope
- ~60 NSE companies across 4 sectors: defence; semiconductors & electronics; pharma & nutraceuticals; AI & data centres
- Data from 2014 onward. Label: did the stock at least double within the next 5 years?
- Includes companies that fell or were delisted, to avoid survivorship bias

## Planned stack
Excel (exploration) → SQL (SQLite) → Python (collection, cleaning, features) → FinBERT for policy/news text →
neural network vs XGBoost "winner" model (time-based split) → LLM agent → Streamlit app

## Plan
| Week | Work |
|---|---|
| 1 | Company list, SQL tables, price data, financials |
| 2 | Policy and news text, cleaning, features (sales growth, ROE, debt/equity, momentum…) |
| 3 | FinBERT sector "policy momentum" score; winner model; HAL 2020–21 backtest |
| 4 | Agent, Streamlit app (sector heatmap, ranked companies, HAL case study), deploy |

Full brief, data sources and data rules: [`PROJECT_BRIEF.md`](PROJECT_BRIEF.md)

## Author
**T S S V Vikyath**
