# SectorScope — project brief for Claude Code

## Who I am
- T S S V Vikyath. Data science student (Python, SQL, Excel, learning deep learning). BE in ECE.
- I'm a complete beginner in stocks and finance. Explain every finance term in simple, plain language the first time it appears, with an example (HAL is a good one).
- Explain what each piece of code does and why, step by step. I need to be able to defend every choice in an interview.

## The project
**Research question:** Can policy and news signals, read with deep learning, flag Indian sectors and companies with high growth potential before their stock prices move?

**Inspiration:** Hindustan Aeronautics (HAL, NSE: HAL) rose about 595% over 5 years. Much of that followed defence "Make in India" policy (positive indigenisation lists from Aug 2020) that was visible before the price moved.

**What this is NOT:** a price predictor or investment advice. It's an idea generator, and the backtest must honestly report failures and false alarms.

## Scope (finish in 4 weeks, ~2–3 hrs/day)
- About 60 NSE companies in 4 sectors: defence; semiconductors and electronics; pharma and nutraceuticals; AI and data centres.
- Pick companies from official Nifty index constituent lists where possible.
- Data from 2014 onwards. Label: did the stock at least double (2x) in the next 5 years? Starting years 2014–2021.
- Include companies that fell or got delisted (avoid survivorship bias).

## Stack
Excel (exploration) → SQL (SQLite to start) → Python (collection, cleaning, features) → deep learning (FinBERT for text; neural network vs XGBoost for the "winner" model) → LLM agent → Streamlit website, deployed on Streamlit Community Cloud. Use Git from day one.

## Data sources (original sources first)
1. NSE reports / bhavcopy — daily prices and volume — https://www.nseindia.com/all-reports
2. NSE corporate actions — splits, bonuses, dividends — https://www.nseindia.com/companies-listing/corporate-filings-actions
3. NSE announcements — order wins, contracts — https://www.nseindia.com/companies-listing/corporate-filings-announcements
4. Nifty Indices — sector index history and constituents — https://www.niftyindices.com/indices/equity/sectoral-indices
5. Screener.in — 10+ years of financials (manual Export to Excel, needs my login; no API) — https://www.screener.in
6. BSE announcements — annual reports for cross-checking — https://www.bseindia.com/corporates/ann.html
7. PIB — government press releases — https://pib.gov.in
8. Union Budget documents — https://www.indiabudget.gov.in
9. SRIJAN Defence portal — positive indigenisation lists — https://srijandefence.gov.in
10. India Semiconductor Mission — approved projects — https://ism.gov.in
11. Invest India PLI schemes — https://www.investindia.gov.in/production-linked-incentives-schemes-india
12. GDELT — news headlines, dates, tone — https://www.gdeltproject.org/data.html
13. yfinance — prototyping only, cross-check with bhavcopy
Helper library for NSE: jugaad-data (https://marketsetup.in/documentation/jugaad-data/)

## Data rules
- Every table has `source` (URL) and `downloaded_on` columns.
- Raw downloads go in `raw/` and are never edited; all cleaning happens in Python.
- When two sources disagree, the original filing wins.
- Adjust prices for splits and bonuses.
- Download politely: wait between requests and respect site terms.

## SQL tables (first draft)
companies, sectors, prices_daily, financials_yearly, corporate_actions, documents (date, source, sector, title, text, url)

## 4-week plan
- Week 1: company list in Excel, SQL tables, price data, Screener exports
- Week 2: policy and news text, cleaning, features (sales growth, profit growth, ROE, debt to equity, margin trend, momentum)
- Week 3: FinBERT monthly sector "policy momentum" score; winner model (NN vs XGBoost) with a TIME-based split, never random; metric = how many of the top 20 picks actually doubled vs random; HAL 2020–21 backtest
- Week 4: agent (tools: query SQL, sector score, company score), Streamlit app (sector heatmap, ranked companies with reasons, HAL case study, ask the agent), deploy, README

## Related docs (written in claude.ai)
- Problem statement: https://claude.ai/artifact/HbnPaaiBxTJFEdUXCmKi5c
- Project workflow + data sources: https://claude.ai/artifact/DkgTpgE3rLQdUJszsm9ecW
