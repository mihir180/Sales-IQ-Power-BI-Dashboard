Sales IQ | Power BI Business Intelligence Dashboard
![Power BI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811) ![DAX](https://img.shields.io/badge/DAX-Analytics-2563EB) ![Excel](https://img.shields.io/badge/Excel-Dataset-217346)
Project Overview
Sales IQ is an interactive Power BI portfolio project that analyzes retail sales performance, profitability and customer purchasing behaviour across 2024–2025. It combines data preparation, data modelling, DAX measures and interactive visualizations to support business analysis.
Download Power BI dashboard | Download Excel dataset
Objectives
Monitor revenue, orders, profit and profit margins.
Compare annual business performance and identify leading products, regions and segments.
Explore discount and profitability patterns.
Analyze repeat purchases and customer revenue.
Provide interactive filtering, navigation and reset functionality.
Tools and Dataset
Tools: Power BI Desktop, Power Query, DAX and Microsoft Excel.
Attribute	Details
Source	Synthetic retail sales practice dataset
Records	1,500 orders
Columns	21
Period	January 2024 – December 2025
Currency	INR
Regions	North, South, East, West
Categories	Technology, Furniture, Office Supplies
Segments	Consumer, Corporate, Home Office
Sales = Quantity × Unit Price × (1 − Discount). Profit = Sales − Cost.
Dashboard Previews
1. Sales Overview
Tracks sales, orders, profit, profit margin, monthly trends, regional and category performance, customer segments and top products.
![Sales Overview](Dashboard%20Picture/Sales%20Overview.png)
2. Profit Analysis
Examines total profit, cost, profit per order, regional profitability, category margins, discount versus profit margin and top profitable products.
![Profit Analysis](Dashboard%20Picture/Product%20Analysis.png)
The preview illustrates the South region and Technology category filters for 2024–2025.
3. Customer Analysis
Tracks unique customers, repeat purchases, revenue per customer, monthly active customers, regional distribution, customer segments and top customers by revenue.
![Customer Analysis](Dashboard%20Picture/Customer%20Analysis.png)
Business Performance
Figures below were recalculated from the Excel dataset and rounded for presentation. Dashboard previews may use different filter selections.
Metric	2024	2025	2024–2025
Total Sales	₹25.91M	₹24.66M	₹50.57M
Total Profit	₹7.32M	₹7.04M	₹14.36M
Total Orders	774	726	1,500
Profit Margin	28.26%	28.53%	28.39%
Unique Customers	178	177	180
Repeat Customers	170	163	179
Repeat Customer Rate	95.51%	92.09%	99.44%
Revenue per Customer	₹145.56K	₹139.31K	₹280.93K
Key Insights
Sales declined approximately 4.83% in 2025, while profit declined 3.91% and orders declined 6.20%.
Profit margin improved by approximately 0.27 percentage points despite lower revenue.
Technology generated ₹40.07M, approximately 79.25% of two-year revenue.
Laptop led product revenue at ₹20.19M across both years.
Consumer was the leading segment by two-year revenue (₹29.00M).
South led two-year regional revenue, while West led in 2025.
Repeat purchase rate fell from 95.51% to 92.09% between 2024 and 2025.
Net Banking was the most frequently recorded payment mode across both years.
Business Recommendations
Investigate the decline in order volume and revenue by region, product and segment.
Assess revenue concentration in Technology and evaluate diversification opportunities.
Monitor margins alongside sales volume when planning promotions.
Explore targeted campaigns for single-purchase customers.
Investigate discount effectiveness before drawing causal conclusions.
Data Preparation and Modelling
The project imports Excel transactions into Power BI, configures date types in Power Query, and uses a dedicated Calendar table related to SalesData through Order Date. DAX measures support KPI calculations and previous-year comparisons. Interactive slicers, Top N filters, conditional formatting, page navigation and page-specific reset bookmarks support report exploration.
Sample DAX Measures
```dax
Total Sales = SUM(SalesData[Sales])
Total Profit = SUM(SalesData[Profit])
Total Orders = DISTINCTCOUNT(SalesData[Order ID])
Profit Margin = DIVIDE([Total Profit], [Total Sales], 0)
Total Customers = DISTINCTCOUNT(SalesData[Customer ID])
Revenue per Customer = DIVIDE([Total Sales], [Total Customers], 0)
```
```dax
Repeat Customers =
COALESCE(
    COUNTROWS(
        FILTER(
            VALUES(SalesData[Customer ID]),
            CALCULATE([Total Orders]) > 1
        )
    ), 0
)

Repeat Customer Rate = DIVIDE([Repeat Customers], [Total Customers], 0)
```
```dax
Previous Year Sales =
CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Calendar'[Date]))

Sales YoY Growth =
IF(
    HASONEVALUE('Calendar'[Year]),
    DIVIDE([Total Sales] - [Previous Year Sales], [Previous Year Sales]),
    BLANK()
)
```
Repository Structure
```text
Sales-IQ-Power-BI-Dashboard/
├── Dashboard/
│   └── Sales_IQ_Dashboard.pbix
├── Dashboard Picture/
│   ├── Sales Overview.png
│   ├── Product Analysis.png
│   └── Customer Analysis.png
├── Dataset/
│   └── Sales_Performance_Practice_Dataset.xlsx
├── png/
│   └── Icon assets
└── README.md
```
How to Use
Download the PBIX and Excel files using the links above.
Open the PBIX in Microsoft Power BI Desktop.
If refreshing data, update the Excel source path in Power Query to the downloaded workbook.
Explore the three report pages and use the date, region, category and segment slicers.
Use Reset Filters to restore each page's saved default view.
Limitations
All customer and transaction records are synthetic and intended for learning, not actual business reporting.
Repeat customer rate measures multiple purchases within the selected period, not year-over-year retention.
Regional unique customer counts may overlap when customers purchase in multiple regions.
Previous-year comparisons require prior-year data; the dataset contains no 2023 records.
Discount and margin relationships do not establish causation.
Skills Demonstrated
Data analysis · Power Query · Data modelling · DAX · Time intelligence · KPI development · Dashboard design · Business intelligence · Data storytelling · Filter-context troubleshooting
Asset Credits
The project includes icon assets identified in the supplied archive as Icons8 assets. See Icons8 for attribution and licensing requirements. Third-party assets remain subject to their respective terms.


## Business Insights Report

A detailed business analysis covering sales performance,
profitability, customer behaviour, year-over-year comparisons,
and actionable business recommendations.

[Download Business Insights Report (PDF)](Documentation/Business_Insights.pdf)


Author
Mihir Kataria — Aspiring Data Analyst
