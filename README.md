# Global Tea Trade Supply Chain Dashboard

Interactive Tableau dashboard analyzing global tea trade patterns, production volumes, pricing, and supply chain dynamics across 2019-2022.

Built as a solo project for the **Data Visualization & Storytelling 2** course at SRH University Heidelberg (Jan - Feb 2026).

## Project Overview

Took an existing Tableau dashboard on global tea trade data, cleaned the underlying datasets, and redesigned it with improved visualizations, new KPIs, and interactive filters. The goal was to turn raw trade data into an analytical tool that supports pattern recognition and regional comparison.

## Dashboards

The workbook contains **2 dashboards** and **13 worksheets**:

### Dashboard 1 - Overview
High-level view of global tea trade with geographic mapping, KPI summary cards, and trade flow breakdown.

### Analysis Dashboard
Detailed analytical views for deeper exploration of trade patterns, pricing, and supply chain dynamics.

### Worksheets

**KPI Cards:**
- Average Price per kg
- Tea Type breakdown
- Top Arbitrage opportunity
- Total Trade value (USD)
- Trade Volume (tonnes)

**Charts & Visualizations:**
- Map: Trade Balance by country (geographic choropleth)
- Bar Chart: Re-Export Hubs
- Bubble Chart: Export Sources
- Heatmap: Tea Pricing across countries and tea types
- Line Chart: Domestic Consumption trends
- Top Consumer and Top Supplier rankings
- Re-Export Market analysis

**Interactive Filters:**
- Country
- Trade Flow (Export / Import / Re-Export)
- Area / Region

## Data

The dashboard uses 5 CSV datasets covering tea trade from 2019 to 2022:

| File | Description |
|------|-------------|
| `data/tea_trade.csv` | Trade flows (export, import, re-export) by country, tea type, year, with USD values and weight in tonnes |
| `data/tea_trade_clean.csv` | Cleaned version of trade data with standardized weight values and removed formatting issues |
| `data/tea_production.csv` | Tea production quantities by country and year (processed tea, in tonnes) |
| `data/domestic_supply.csv` | Domestic supply quantities by country and year |
| `data/production_voronoi.csv` | Production data formatted for Voronoi/geographic visualization |

### Data Cleaning

- Standardized country names across datasets
- Converted weight values from mixed formats (e.g., "9,063t") to numeric tonnes
- Handled missing values and removed inconsistent records
- Merged trade and production datasets for cross-analysis

## How to View

1. Download the `.twbx` file
2. Open with [Tableau Desktop](https://www.tableau.com/products/desktop) or [Tableau Public](https://public.tableau.com/)
3. Both dashboards are available in the workbook tabs

## Tech Stack

- **Tableau** (dashboard design, visualization, interactive filters)
- **Python / Pandas** (data cleaning and preparation)

## Course

Data Visualization & Storytelling 2, SRH University Heidelberg, Winter Semester 2025/26

## Author

**Sarvesh Uday Mokal**
- MSc Applied Data Science & Analytics, SRH University Heidelberg
- [LinkedIn](https://linkedin.com/in/sarveshmokal)
- [GitHub](https://github.com/sarveshmokal)
