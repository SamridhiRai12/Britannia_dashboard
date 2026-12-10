<div align="center">

# Britannia Industries
### Five-Year Interactive Financial Dashboard

**A financial performance explorer · FY2022–FY2026**

[![Python](https://img.shields.io/badge/Python-3B5B4B?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-3B5B4B?style=flat-square&logo=streamlit&logoColor=white)](https://streamlit.io/)
[![Pandas](https://img.shields.io/badge/Pandas-3B5B4B?style=flat-square&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Plotly](https://img.shields.io/badge/Plotly-3B5B4B?style=flat-square&logo=plotly&logoColor=white)](https://plotly.com/)

[**Open live dashboard ↗**](https://britanniadashboard-3amnychma8aokvq2e9uxjb.streamlit.app/)

</div>

---

## Overview

An interactive financial dashboard analysing **Britannia Industries Ltd.** across FY2022–FY2026. It brings together profitability, liquidity, solvency, balance sheet and cash-flow analysis using audited annual-report data.

Amounts are in **INR crore**, unless stated otherwise. EPS is in INR.

## Dashboard preview

The screenshots below show selected views from the interactive dashboard.

### Executive overview
![Executive Overview](Screenshot%202026-12-10%20211139.png)

### Profitability ratios
![Profitability Ratios](Screenshot%202026-12-10%20211242.png)

### Cash flow analysis
![Cash Flow Analysis](Screenshot%202026-12-10%20211306.png)

## FY2026 snapshot

<sub>Consolidated view · INR crore unless stated otherwise</sub>

| Indicator | FY2026 |
|---|---:|
| Revenue from operations | ₹19,452 crore |
| Net profit (PAT) | ₹2,537 crore |
| Total assets | ₹9,732 crore |
| Total debt | ₹1,380 crore |
| Operating cash flow | ₹2,612 crore |
| Free cash flow | ₹2,406 crore |
| Gross profit margin | 41.9% |
| EBITDA margin | 18.5% |
| EBIT margin | 16.7% |
| Net profit margin | 13.2% |
| ROE | 49.6% |
| ROA | 26.1% |
| ROCE | 57.8% |

These are dashboard snapshot figures. Refer to the *Data, Sources & Method* page and the annual reports for definitions and source-level verification.

## What you can explore

- **Performance:** Revenue, profit and expense trends.
- **Profitability:** Gross profit, EBITDA, EBIT and net margins; ROE, ROA and ROCE.
- **Liquidity & solvency:** Short-term liquidity and debt position.
- **Cash flow:** Operating, investing and financing cash flows, including free cash flow.
- **Balance sheet:** Assets, liabilities and funding composition.
- **Compare years:** Focus-year selection and two-year comparisons.
- **Data & sources:** Annual-report references, PDF page details, formulas and methodology.

### Interactive features

- Consolidated and standalone statement views.
- Financial-year range and focus-year filters.
- Metric explorer and two-year comparison.
- Optional other-income treatment for EBITDA.
- Dark / light mode.
- Excel and CSV downloads.
- Excel upload to replace or extend the dataset.

## Run locally

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py
```

Open `http://localhost:8501`.

Optional checks:

```bash
python tests/test_data.py
python -m pytest -q tests/test_app.py
```

## Project structure

| File | Purpose |
|---|---|
| `app.py` | Streamlit interface, filters, pages, exports and upload |
| `data.py` | Financial dataset, sources and restatement notes |
| `calculations.py` | Derived metrics, ratios and validation checks |
| `charts.py` | Plotly visualisations |
| `theme.py` | Dark/light palettes and styling |
| `utils.py` | KPI cards, tables and Excel utilities |
| `financial_data.csv` | Raw financial data in tidy long format |
| `britannia_financials.xlsx` | Excel workbook and upload template |
| `tests/` | Data-integrity and application smoke tests |

## Data, methodology & definitions

- **Consolidated** includes Britannia Industries Ltd. with subsidiaries, associates and joint venture. **Standalone** represents the parent company only.
- Each year uses the latest annual report available in the project that contains it; restated comparatives are preferred.
- FY2024 and FY2025 cash-flow lines were restated in the following year's report; the dashboard uses the restated figures.
- Missing values are shown as `n/a`. FY2022 growth rates are unavailable because FY2021 is outside the dataset.
- Ratios use year-end balances, not average balances. Full formulas are available in the app and `calculations.py`.
- EBITDA, gross profit, ROE, ROA, ROCE, quick ratio, total debt, net debt and free cash flow follow the definitions documented in the application.

The *Data, Sources & Method* page lists the report, file and PDF page for each year and statement basis. PDF page numbers refer to file page indices, not printed page folios.

## Updating the data with Excel

1. Download the template from the sidebar or use `britannia_financials.xlsx`.
2. Edit the `Raw_Consolidated` / `Raw_Standalone` sheets. Keep the `line_item` keys and add FY columns as needed.
3. Upload the workbook in the sidebar.
4. Review the *Data quality* tab for accounting-identity mismatches. Use *Revert to built-in data* to restore the original dataset.

## Deployment

1. Push the project folder to GitHub with `app.py` at the repository root.
2. Open [Streamlit Community Cloud](https://share.streamlit.io).
3. Select **New app**, choose this repository, branch and `app.py`.
4. Deploy. Streamlit Cloud installs packages from `requirements.txt`.

## Notes & limitations

- Fonts load from Google Fonts; system fonts are used offline.
- Dark/light styling is applied with CSS on top of Streamlit's theme; minor widget details can vary by Streamlit version.
- This dashboard is an analytical learning project, not investment advice. Re-check figures against source reports before relying on them.

---

<div align="center">

**Built as an academic financial analytics project.**

[Back to GitHub profile](https://github.com/SamridhiRai12)

</div>
