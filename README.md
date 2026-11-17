# E-Commerce Funnel & CRO Analysis
**Stack:** Python · DuckDB · Pandas · Matplotlib · Seaborn  
**Dataset:** [Olist Brazilian E-Commerce](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) — 100K+ orders, 2016–2018

---

## Overview
End-to-end exploratory data analysis and conversion rate optimisation (CRO) audit on a real-world e-commerce dataset. The analysis maps the full purchase funnel, segments customers by behaviour, identifies drop-off points, and delivers prioritised business recommendations — written for both technical and non-technical stakeholders.

All analysis is performed directly in SQL against raw event data using DuckDB, with no pre-built dashboards or aggregated views.

---

## Key Findings

- **Funnel drop-off:** Identified the exact stage in the purchase funnel with the highest order abandonment, with percentage drop-off quantified at each step (placed → approved → shipped → delivered)
- **One-time buyer rate:** The vast majority of customers place only a single order — a critical retention gap representing significant untapped LTV
- **Delivery impact on satisfaction:** Late deliveries (4–7 days beyond estimate) correlate with a measurable drop in review scores, directly affecting seller ranking and repeat conversion
- **Category cancellation variance:** Cancellation rates vary by 3–5x across product categories, pointing to fulfilment and expectation-setting issues concentrated in specific verticals
- **RFM segmentation:** Customers segmented into Champions, Loyal, New, Potential Loyalists, At Risk, and Lost — with revenue contribution and avg spend quantified per segment

---

## Analysis Sections

| # | Section | Techniques Used |
|---|---------|----------------|
| 1 | Data loading & schema overview | DuckDB `read_csv_auto`, multi-table views |
| 2 | Dataset overview | Aggregations, status distribution |
| 3 | Purchase funnel analysis | CTEs, conditional counts, funnel visualisation |
| 4 | Conversion rate by category | Multi-table JOINs, GROUP BY, HAVING |
| 5 | Monthly revenue trend | DATE_TRUNC, dual-axis chart |
| 6 | RFM customer segmentation | NTILE window functions, CASE segmentation |
| 7 | Delivery performance vs satisfaction | DATE_DIFF, bucket analysis |
| 8 | Repeat purchase analysis | Customer-level aggregation |
| 9 | Seller performance ranking | Multi-join aggregation, cancel rate |
| 10 | CRO recommendations memo | Prioritised findings for stakeholders |

---

## CRO Recommendations Summary

| Priority | Finding | Recommendation |
|----------|---------|----------------|
| 🔴 High | High one-time buyer rate | Post-purchase email sequence with personalised recommendations; A/B test discount thresholds |
| 🔴 High | Late delivery hurts review scores | Surface estimated delivery date at checkout; A/B test "guaranteed by [date]" messaging |
| 🟡 Medium | At Risk & Lost segments | Win-back campaign with time-limited offer; measure reactivation rate |
| 🟡 Medium | Category cancellation variance | Investigate high-cancel categories; A/B test real-time stock level display |

---

## Project Structure

```
ecommerce-funnel-analysis/
├── ecommerce_analysis.ipynb   # Main analysis notebook
├── data/                      # Olist CSV files (not committed — see below)
├── funnel_analysis.png        # Purchase funnel chart
├── revenue_trend.png          # Monthly revenue & orders chart
├── rfm_segments.png           # RFM customer segmentation chart
└── README.md
```

---

## Setup & Usage

**1. Install dependencies**
```bash
pip install duckdb pandas matplotlib seaborn notebook
```

**2. Download the dataset**  
Download from [Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) and extract all CSVs into a `data/` folder.

**3. Run the notebook**
```bash
python -m notebook ecommerce_analysis.ipynb
```

Update `DATA_DIR` in cell 1 to point to your local `data/` folder.

---

## Tech Stack
- **DuckDB** — in-process SQL analytics engine; all queries run directly against CSV files
- **Python / Pandas** — data manipulation and dataframe output
- **Matplotlib / Seaborn** — visualisation
- **Jupyter Notebook** — interactive analysis environment
