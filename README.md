# Victor Services — AI Business Intelligence Platform

**Portfolio project by Victor Espanioli.** All data is **simulated** — Victor Services is a fictional company. No real clients, accounts, or financials.

An end-to-end BI platform: synthetic 24-month financial data (Jan 2024–Dec 2025) → relational star-schema model → validated KPIs → 3-month forecast → AI-generated management summary, risks, and recommendations → interactive dashboard.

## Headline results (simulated, validated)
- Total revenue **$37,225,724** · Expenses $29,176,840 · Net profit **$8,048,880** · Margin **21.6%**
- 2025 revenue **+14.1%** vs 2024 · Best profit contributor: **Commercial Lending**
- Receivables: $5,205,722 total · **$998,646 overdue (19.2%)** · $1,784,675 unpaid at 90+ days
- Forecast Jan–Mar 2026 revenue: $1.76M / $1.80M / $1.82M (Holt-Winters, 80% interval in `output/forecast_3_month.csv`)

## Run it (5 minutes)
```bash
pip install -r requirements.txt
python python/generate_data.py          # rebuilds data/ (seeded, reproducible)
python python/forecast_and_ai.py        # forecast + AI/fallback summary -> output/
python python/validate.py               # 10 checks — must all PASS
python python/build_workbook_and_charts.py  # Excel workbook + chart PNGs
```
AI (optional): set `OPENAI_API_KEY` in your environment (see `.env.example`). No key = offline rule-based fallback summary, clearly labelled. **Keys are never in source code.**

## Power BI
Open Power BI Desktop (free, Windows) → Get Data → the 6 CSVs in `data/` (+ `output/forecast_3_month.csv`) → relate on `DateKey`/`DeptKey` (see `docs/ARCHITECTURE.md`) → paste measures from `powerbi/DAX_Measures.dax` → apply the page spec in `powerbi/POWERBI_BUILD_SPEC.md` → Save As `VictorServices_BI_Dashboard.pbix`.
> Honest limitation: a `.pbix` is a proprietary binary that can only be saved by Power BI Desktop — it cannot be generated on this Linux environment. Everything needed to produce it in ~15 minutes is in `powerbi/`, and the interactive web dashboard in this repo delivers the same pages/filters in the meantime.

## Structure
`data/` CSV datasets · `python/` generation, forecasting, AI, validation · `powerbi/` DAX + Power Query + build spec · `output/` forecast, KPI pack, AI summary · `screenshots/` chart images · `docs/` architecture, user guide, AI config, case study · `VictorServices_Financial_Data.xlsx` workbook (8 sheets)

## Pages
1. Executive — KPI cards, revenue/expense/profit trend, forecast
2. Profitability — department comparison, margins
3. Receivables — ageing, overdue, top exposure
4. Budget vs Actual — variance by month/department
5. Operations & Forecast — collection days, CEI, satisfaction, uptime + forecast table
