# Sales-IQ-Power-BI-Dashboard
Interactive Power BI dashboard analyzing sales performance, profitability and customer behaviour using DAX, Power Query and business intelligence techniques.







# Sales IQ | Power BI Business Intelligence Dashboard

## Project Overview

Sales IQ is an interactive Business Intelligence dashboard developed using Microsoft Power BI to analyze sales performance, profitability, and customer purchasing behaviour.

The project transforms raw transactional data into meaningful business insights, enabling data-driven decision-making through interactive visualizations, dynamic KPIs, and year-over-year performance comparisons.

## Project Objectives

- Analyze overall sales and revenue performance.
- Monitor profitability and cost efficiency.
- Identify high-performing products and regions.
- Understand customer purchasing behaviour.
- Analyze repeat customer activity.
- Compare year-over-year business performance.
- Enable interactive and data-driven decision-making.

## Tools and Technologies

- Microsoft Power BI Desktop
- Microsoft Excel
- Power Query
- DAX (Data Analysis Expressions)
- Data Modelling
- Data Visualization
- Business Intelligence

## Dataset Overview

| Attribute | Details |
|---|---|
| Data Source | Synthetic retail sales dataset |
| Total Orders | 1,500 |
| Total Columns | 21 |
| Reporting Period | January 2024 – December 2025 |
| Currency | INR |
| Regions | North, South, East, West |
| Categories | Technology, Furniture, Office Supplies |
| Customer Segments | Consumer, Corporate, Home Office |

The dataset is synthetic and was created for educational and portfolio purposes.

## Dashboard Pages

### 1. Sales Overview

Provides a comprehensive overview of business sales performance.

Key features:

- Total Sales
- Total Orders
- Total Profit
- Profit Margin
- Year-over-Year Growth
- Monthly Sales Trends
- Regional Sales Analysis
- Category and Segment Analysis
- Top 5 Products by Sales
- Dynamic Business Insights

![Sales Overview](Screenshots/Sales_Overview.png)

### 2. Profit Analysis

Focuses on profitability, operational costs, and product performance.

Key features:

- Total Profit
- Total Cost
- Profit Margin
- Profit per Order
- Monthly Profit Trends
- Regional Profitability
- Category Profit Margins
- Discount vs Profit Margin Analysis
- Top 5 Profitable Products

![Profit Analysis](Screenshots/Profit_Analysis.png)

### 3. Customer Analysis

Provides insights into customer purchasing patterns and repeat purchase behaviour.

Key features:

- Total Customers
- Repeat Customers
- Repeat Customer Rate
- Revenue per Customer
- Monthly Active Customers
- Regional Customer Distribution
- Single vs Repeat Customers
- Revenue by Customer Segment
- Top 5 Customers by Revenue
- Preferred Payment Mode

![Customer Analysis](Screenshots/Customer_Analysis.png)

## Key Business Metrics

### Overall Performance: 2024–2025

| Metric | Value |
|---|---:|
| Total Sales | ₹50.57 Million |
| Total Profit | ₹14.36 Million |
| Total Orders | 1,500 |
| Profit Margin | 28.39% |
| Total Customers | 180 |
| Repeat Customers | 179 |
| Repeat Customer Rate | 99.44% |
| Revenue per Customer | ₹280.93K |

### Performance: 2025

| Metric | Value |
|---|---:|
| Total Sales | ₹24.66 Million |
| Total Profit | ₹7.04 Million |
| Total Orders | 726 |
| Profit Margin | 28.53% |
| Total Customers | 177 |
| Repeat Customers | 163 |
| Repeat Customer Rate | 92.09% |
| Revenue per Customer | ₹139.31K |

## Key Business Insights

- Technology contributes approximately 79.25% of total revenue across the two-year period.
- Laptop is the highest-revenue product.
- Consumer is the leading customer segment by revenue.
- South is the highest-revenue region across 2024–2025.
- West has the highest number of unique purchasing customers.
- Customer 043 is the highest-revenue customer across the two-year period.
- Approximately 92.09% of purchasing customers placed multiple orders during 2025.
- Net Banking is the most frequently used payment mode across the two-year period.

## Business Recommendations

- Investigate opportunities to diversify revenue beyond Technology products.
- Prioritize high-performing products while monitoring their profitability.
- Evaluate regional sales strategies to improve performance in lower-revenue regions.
- Develop targeted campaigns for single-purchase customers.
- Analyze discount effectiveness before implementing promotional strategies.
- Monitor customer purchasing behaviour and segment-level profitability.

## Data Preparation and Modelling

- Imported transactional data from Excel.
- Verified and configured appropriate data types using Power Query.
- Created a dedicated Calendar table using DAX.
- Established a one-to-many relationship between the Calendar and Sales tables.
- Created calculated measures for business performance analysis.
- Implemented time intelligence for previous-year comparisons.
- Validated filter contexts and dashboard interactions.

## Sample DAX Measures

### Total Sales

```dax
Total Sales = SUM(SalesData[Sales])
```

### Total Profit

```dax
Total Profit = SUM(SalesData[Profit])
```

### Total Orders

```dax
Total Orders = DISTINCTCOUNT(SalesData[Order ID])
```

### Profit Margin

```dax
Profit Margin =
DIVIDE([Total Profit], [Total Sales], 0)
```

### Total Customers

```dax
Total Customers =
DISTINCTCOUNT(SalesData[Customer ID])
```

### Repeat Customers

```dax
Repeat Customers =
COALESCE(
    COUNTROWS(
        FILTER(
            VALUES(SalesData[Customer ID]),
            CALCULATE([Total Orders]) > 1
        )
    ),
    0
)
```

### Repeat Customer Rate

```dax
Repeat Customer Rate =
DIVIDE([Repeat Customers], [Total Customers], 0)
```

### Previous Year Sales

```dax
Previous Year Sales =
CALCULATE(
    [Total Sales],
    SAMEPERIODLASTYEAR('Calendar'[Date])
)
```

### Sales YoY Growth

```dax
Sales YoY Growth =
IF(
    HASONEVALUE('Calendar'[Year]),
    DIVIDE(
        [Total Sales] - [Previous Year Sales],
        [Previous Year Sales]
    ),
    BLANK()
)
```

## Interactive Features

- Dynamic date range filtering
- Region, category, and segment slicers
- Page navigation buttons
- Individual Reset Filters bookmarks
- Conditional formatting
- Dynamic business insights
- Cross-visual interactions
- Top N performance analysis
- Year-over-year comparisons

## Project Structure

```text
Sales-IQ-Power-BI-Dashboard/
│
├── Dashboard/
│   └── Sales_IQ_Dashboard.pbix
│
├── Dataset/
│   └── Sales_Performance_Dataset.xlsx
│
├── Screenshots/
│   ├── Sales_Overview.png
│   ├── Profit_Analysis.png
│   └── Customer_Analysis.png
│
├── Documentation/
│   └── Business_Insights.pdf
│
└── README.md
```

## How to Use

1. Download the repository.
2. Install Microsoft Power BI Desktop.
3. Open the PBIX file from the Dashboard folder.
4. If required, update the Excel source path in Power Query.
5. Explore the three dashboard pages using the navigation buttons.
6. Apply slicers to analyze specific reporting periods.
7. Use Reset Filters to restore the default reporting view.

## Skills Demonstrated

- Data Analysis
- Data Preparation
- Data Modelling
- DAX Programming
- Time Intelligence
- KPI Development
- Dashboard Design
- Business Intelligence
- Analytical Problem Solving
- Data Storytelling

## Limitations

- The dataset is synthetic and does not represent an actual company's performance.
- Repeat customer rate measures multiple purchases within the selected period, not year-over-year customer retention.
- Regional customer counts may overlap because customers can purchase in multiple regions.
- Year-over-year comparisons require an available previous-year reporting period.

## Conclusion

This project demonstrates an end-to-end Business Intelligence workflow, from data preparation and modelling to interactive dashboard development and business insight generation.

The dashboard converts transactional data into actionable information that supports sales, profitability, and customer-focused business decisions.

## Author

Mihir Kataria

Aspiring Data Analyst | Power BI | SQL | Python | Excel
