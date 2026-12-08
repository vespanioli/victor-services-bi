Victor Services – Financial Reporting Dashboard

An independent business intelligence project built around a fictional financial services company.

I wanted to build something that brings together the kind of reporting commonly used in finance and operations: revenue, expenses, profitability, department performance, budgets and outstanding receivables.

The project uses two years of simulated financial data (January 2024 – December 2025) and presents the results through an interactive dashboard.

Note: Victor Services is fictional. All company information, transactions and financial figures are simulated.

Dashboard overview

The dashboard covers several areas of the business:

* Financial performance – Revenue, expenses, net profit and profit margin.
* Department reporting – A comparison of financial performance across departments.
* Accounts receivable – Outstanding balances, overdue accounts and ageing categories.
* Budget tracking – Actual revenue compared with budgeted revenue.
* Forecasting – A three-month forecast of revenue, expenses and profit.
* Management reporting – A summary of the main financial results and areas requiring attention.

Some of the results

The figures below come from the simulated dataset used in the project.

Metric	Result
Total revenue	$37.23M
Total expenses	$29.18M
Net profit	$8.05M
Profit margin	21.6%
Revenue growth (2025)	14.1%
Outstanding receivables	$5.21M
Overdue receivables	$998.6K

Revenue increased by 14.1% in 2025 compared with the previous year. The receivables report also highlights balances that have remained unpaid for extended periods.

Forecasting

The project includes a three-month forecast for January to March 2026.

The forecast uses Holt-Winters exponential smoothing through Python’s statsmodels library.

The purpose is to demonstrate how historical financial information can be used to estimate future performance and support planning.

Tools and technologies

* Power BI – Reporting, data modelling and visualization.
* Excel – Financial data and supporting calculations.
* Python – Data processing, forecasting and validation.
* Pandas / NumPy – Working with financial datasets.
* SQL / DAX / Power Query – Reporting and data analysis concepts, where implemented.

An OpenAI API integration is also used for generating a management summary. An offline fallback is available.

Viewing the project

Open index.html in a web browser to explore the dashboard.

The dashboard includes Year and Department filters that allow the displayed figures and charts to be changed.

Why I built it

My background is in accounts receivable, collections and financial operations. I wanted to work on a project that connects that experience with business intelligence and financial reporting.

This was an opportunity to work with financial datasets, explore forecasting methods and build a dashboard that brings different areas of financial performance together.

Author

Victor Espanioli
Calgary, Alberta, Canada

GitHub: https://github.com/vespanioli
