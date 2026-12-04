# Victor Services: Business Intelligence Dashboard

A business intelligence project built by Victor Espanioli (Calgary, AB). It turns 24 months of financial data into a working dashboard with revenue, profit, department performance, receivables, budget comparison, and a three month forecast.

All data in this project is simulated. Victor Services is a fictional company, and no real clients, accounts, or financial results are used.

## What it does

* Shows the main financial KPIs in one place: revenue, expenses, net profit, and profit margin.
* Compares performance by department so strong and weak areas are easy to spot.
* Tracks unpaid receivables by age, with the overdue amount and the 90 plus day amount shown clearly.
* Compares actual revenue against budget.
* Forecasts the next three months of revenue, expenses, and profit using Holt-Winters exponential smoothing in Python.
* Produces a short management summary with the main risks and recommended actions.
* Checks every calculation with automated validation before the numbers are used.

## Headline results (simulated data)

* Reporting period: January 2024 to December 2025
* Total revenue: $37,225,724
* Total expenses: $29,176,840
* Net profit: $8,048,880 (21.6% margin)
* Revenue in 2025 was up 14.1% compared with 2024
* Best profit contributor: Commercial Lending. Fastest growing: Digital Services
* Receivables: $5,205,722 in total, $998,646 overdue (19.2%), $1,784,675 unpaid at 90 plus days
* Forecast revenue for January to March 2026: $1,761,217, $1,799,471, and $1,815,039

## How to view the dashboard

Open `index.html` in any browser, or use the GitHub Pages link for this repository. The Year and Department filters at the top update the KPIs and charts.

## How the project is built

* `index.html` is the interactive dashboard.
* `data/` holds the datasets in CSV form, set up as a star schema with two dimension tables and four fact tables.
* `python/` holds the code that creates the data, builds the forecast, writes the management summary, and validates the results.
* `powerbi/` holds the DAX measures, the Power Query code, and the build spec used to recreate the dashboard in Power BI Desktop.
* `VictorServices_Financial_Data.xlsx` is the Excel workbook. It holds all datasets plus the KPI and forecast sheets.
* `docs/` holds the architecture notes, user guide, AI configuration notes, and the portfolio case study.
* `screenshots/` holds chart images from the project.
* `output/` holds the forecast file, the KPI pack, and the management summary.

## Run the Python code

```bash
pip install -r requirements.txt
python python/generate_data.py
python python/forecast_and_ai.py
python python/validate.py
python python/build_workbook_and_charts.py
```

Validation runs 10 checks, including that revenue minus expenses equals net profit on every row, that budget and financial tables use the same keys, and that the forecast range is in the right order. All 10 checks pass on the current data.

## Tools used

Power BI (data model, DAX, Power Query), Python (pandas, NumPy, statsmodels, matplotlib, openpyxl), Excel, and the OpenAI API for the management summary. The API key is read from an environment variable only and is never stored in the code. Without a key, the summary step uses a clearly labelled offline fallback, so the project still runs end to end.

## Power BI note

A .pbix file can only be saved from Power BI Desktop on Windows. The files in `powerbi/` contain everything needed to build it: import the CSV files, connect the tables on DateKey and DeptKey, paste in the DAX measures, and follow the page spec.

## Author

Victor Espanioli, Calgary, AB. Accounts receivable, collections, and financial operations.
