# superstore-powerbi-dashboard
Interactive Power BI dashboard analyzing retail sales performance
# Superstore Retail Analytics Dashboard

An interactive 5-page Power BI dashboard analyzing retail sales performance across 9,994 orders spanning 2014 to 2018.

## Overview

Each page was built around one clear business question rather than one page trying to answer everything.

- **Overview** — Total sales, profit, margin, and trend at a glance
- **Sales Trends** — Year over year and month over month growth analysis
- **Products** — Discount versus profit scatter plot, category and sub-category breakdown
- **Customers** — Segment analysis paired with order frequency
- **Geography** — Profit margin by state, regional performance comparison

## Key Insight

Cross referencing discount rates against profit revealed that several sub-categories consistently turn unprofitable once discounts pass a certain threshold — a clear, actionable insight for pricing strategy.

## Technical Approach

- **Power Query** for data cleaning and transformation
- **Data Modeling** — dedicated date table with relationships to support accurate time intelligence
- **DAX** — SUM, DIVIDE, DISTINCTCOUNT, CALCULATE, SAMEPERIODLASTYEAR, DATEADD, RANKX
- **Visualization** — custom theme, page navigation, cross filtering, treemaps, scatter analysis, geographic mapping

## Screenshots

![Overview](overview.png)
![Sales Trends](sales_trend.png)
![Products](products.png)
![Customers](customers.png)
![Geography](geography.png)

## Demo Video

[Watch the dashboard walkthrough](demo.mp4)

## Files in this Repository

- `Superstore Dashboard.pbix` — the Power BI file
- `Sample - Superstore.csv` — raw dataset
- `demo.mp4` — screen recording walkthrough
- Screenshots of all 5 pages

## Tools

Power BI Desktop, DAX, Power Query
