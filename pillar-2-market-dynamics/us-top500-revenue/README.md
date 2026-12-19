# America's Corporate Giants, Decoded

**What 482 of the largest US-reporting companies reveal about sectors, geography, growth, cash and the year ahead.**

An exploratory analysis of SEC filings for fiscal years 2015 to 2025, plus a model-based outlook for FY2026. Part of ROA Analytics, Pillar 2: Market Dynamics.

**Interactive dashboard:** [View on Tableau Public](https://public.tableau.com/app/profile/roa.analytics/viz/AmericasRevenueGiants/Page1Overview)

![Page 1: Overview](dashboard/screenshots/page-1-overview.png)
![Page 2: Company scorecard](dashboard/screenshots/page-2-scorecard.png)
![Page 3: FY2026 outlook](dashboard/screenshots/page-3-outlook.png)

## Headline findings

- **Manufacturing leads on revenue.** With \$6.00 trillion, about 31% of the total, it is the largest sector, but it is 18 industries in one, what you'll call sub sectors. Retail (18.8%) and Finance (18.1%) follow.
- **Concentration is real but milder than the 80/20 rule.** The top 10 companies hold 23% of revenue, and 45 companies account for half - 50% of the total revenue.
- **Size does not predict profitability.** The rank correlation between revenue and net margin is -0.001. Sectors differ through the trade-off between margin and asset turnover.
- **Weak profit is not always weak business.** 28% of companies show fading profit, but only about one in nine also shows falling cash flow.
- **Most giants weathered 2020.** Of 441 companies tested, 55% barely dipped and about 7% were still below their 2019 revenue in 2025.
- **FY2026 outlook.** The model estimates combined revenue rising about 5.6%, from \$19.50 trillion to \$20.59 trillion. These are estimates, not company guidance.

## The data

- **Source:** SEC EDGAR structured (XBRL) filings, FY2015 to FY2025. Headcounts come from Yahoo Finance.
- **Coverage:** the starting list holds 500 companies; two were removed in cleaning, leaving 498. Sixteen registrants whose revenue a parent already consolidates are flagged and excluded, so **482 companies** are analysed.
- Full cleaning steps are in `docs/data-cleaning-report.pdf`.

## Repository contents

| Path | What it holds |
|---|---|
| `data/input/` | The starting list of 500 companies used by the cleaning notebook |
| `notebooks/01-data-collection.ipynb` | Requests company filings from SEC EDGAR and headcounts from Yahoo Finance |
| `notebooks/02-data-cleaning.ipynb` | Cleans and validates the data, flags overlapping registrants and builds the analysis files |
| `notebooks/03-eda.ipynb` | Exploratory analysis behind the article and the dashboard |
| `notebooks/04-forecast-model.ipynb` | Forecast model, backtests and the FY2026 estimates |
| `docs/article-americas-corporate-giants.pdf` | The full written analysis, with Part Two on the FY2026 outlook |
| `docs/data-cleaning-report.pdf` | Every cleaning step and decision |
| `docs/glossary.pdf` | Plain-language definitions of the terms used |
| `data/processed/` | The processed files that feed the dashboard |
| `forecast-validation/` | The frozen FY2026 forecast and its inputs (see below) |
| `dashboard/` | Dashboard link and screenshots |

## The forecast and how it will be tested

A gradient-boosted regression model, trained on FY2015 to FY2025 filings, estimates each company's next-year revenue growth and net margin. In backtests on 2023 to 2025, its average sector-level error was 3.54% for revenue (against 5.75% for the best simple rule) and 1.21 percentage points for net margin (against 1.58). It tends to under-predict declines, so sector totals are more dependable than single-company numbers.

The forecast was saved before any FY2026 results existed. The files in `forecast-validation/` must not be edited or regenerated. When actual FY2026 filings are published, we will compare them with these files and report the differences.

## Reproducing the work

## Reproducing the work

1. Install the packages in `requirements.txt` (Python 3.13).
2. In `notebooks/01-data-collection.ipynb`, replace the placeholder `USER_AGENT` with your own name and contact email. The SEC requires this on every request.
3. Run the notebooks in order, `01` to `04`. Raw downloads are not stored in this repository; notebook 01 regenerates them.
4. Do not re-run the final cells of notebook 04 that write to `forecast-validation/`. Those files are a frozen record of the FY2026 forecast.

## Limitations

This is an exploratory analysis of reported figures. It shows what happened, not why. Asset-based ratios are not comparable for financial companies, spin-offs reduce a parent's reported revenue without implying weaker business, and forecasts are model estimates. Nothing here is investment advice.

## Contact

ROA Analytics, Kaduna, Nigeria.
roa.analytics@gmail.com