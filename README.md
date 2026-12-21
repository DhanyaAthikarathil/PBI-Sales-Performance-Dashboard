# PBI-Sales-Performance-Dashboard
Interactive Power BI sales performance dashboard analyzing $154.57M revenue, 68K units and $57.79M profit (2017–2019) by customer, product, sales channel, city and year, with slicers for products, channels, customers and period.
# Sales Dashboard | Power BI

An interactive Power BI dashboard that analyses **$154.57M in sales revenue, 68K units sold and $57.79M in total profit** across 2017–2019. Users can filter every visual by product, sales channel, customer and year to move from the big picture to the detail.

![Dashboard preview](images/dashboard-preview.png)

<img width="1183" height="789" alt="Screenshot 2026-12-20 152315" src="https://github.com/user-attachments/assets/a6f66525-bc92-445b-bf2f-d79557b24bc4" />

## Headline KPIs

| Total Revenue | Total Quantity | Total Profit | Period |
|---|---|---|---|
| $154.57M | 68K | $57.79M | 2017–2019 |

## Business questions it answers
- What are total revenue, quantity sold and profit?
- Which sales channels and products drive the most revenue?
- Which customers contribute the most, and is revenue overly dependent on any one of them?
- Where in the world is revenue generated?
- How did performance change from 2017 to 2019?

## Key insights
- **Wholesale is the main channel:** about $83M, or roughly 54% of total revenue, followed by Distributor ($49M, about 32%) and Export ($23M, about 15%).
- **Revenue is concentrated in a few products:** the top 5 products generate about $112M (around 72% of revenue). Product 7 ($26M), Product 1 ($25M) and Product 2 ($23M) lead, while seven products each contribute only about $3M.
- **The customer base is well spread:** the top 7 customers are each worth $3.5M–$4.1M, with Medline the largest at $4.08M. No single customer dominates, which reduces dependency risk.
- **Revenue dipped in 2019:** yearly totals were broadly flat from 2017 to 2018 (about $53M to $54M), then fell to about $48M in 2019, with Wholesale and Distributor both lower.
- **Geographic concentration:** the largest revenue clusters are in Australia and North America, with smaller markets in Europe and South America.
- **Healthy profitability:** total profit of $57.79M on $154.57M revenue is a margin of roughly 37%.


## Dashboard features
- **KPI cards and gauge:** Total Revenue, Total Quantity and Total Profit
- **Top 7 Customers** (pie chart, using a Top N filter)
- **Total Revenue by City** (map)
- **Revenue by Channel and Year** (stacked bar chart)
- **Revenue by Products** (column chart with colour-scale formatting)
- **Slicers:** Products, Channels and Customer dropdowns, plus a Year period selector that filters every visual at once

## Data model
The model has four tables:
- `Sales_Data` (sales transactions: revenue, quantity, profit, order date, channel)
- `Customer_Data`
- `Products_Data`
- `Regions_Table`

Reports use the date hierarchy for year-level analysis.

## Skills demonstrated
- Data modelling across multiple related tables
- KPI and management information (MI) reporting
- Data visualisation and dashboard design in Power BI
- Interactive filtering with slicers and Top N filters
- Date hierarchy analysis (year-on-year comparison)
- Geographic analysis with map visuals
- Turning raw data into clear reporting and business insight for non-technical audiences

## Tools
Power BI Desktop

## Data
Data source: Practice dataset created for learning purposes— public data

## How to use
1. Download `PBI – Sales Performance Dashboard.pbix` from this repository.
2. Open it in Power BI Desktop.
3. Use the slicers to filter by product, channel, customer or year.

## About me
I'm a data administration and reporting professional with over six years' experience in quality control and compliance reporting. I'm currently completing the Microsoft Power BI Data Analyst and IBM Data Analyst certificates.

www.linkedin.com/in/dhanya-athikarathil


