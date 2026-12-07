# 📊 Sales Performance & Business Intelligence Dashboard

An interactive, five-page sales analytics dashboard built using **Microsoft Power BI** to analyze business performance across sales, markets, customers, products, and time periods.

The project transforms raw sales data into meaningful business insights through data modelling, DAX calculations, KPI development, and interactive visualizations.

## 📌 Project Overview

Businesses generate large volumes of sales data, but extracting meaningful insights from raw data can be challenging.

This project addresses that challenge by developing a centralized Power BI dashboard that helps analyze:

- Overall sales and revenue performance.
- Monthly and yearly sales trends.
- Market and geographical zone performance.
- Customer contribution and segmentation.
- Product-level revenue and quantity performance.
- Product data-quality issues.

## 🎯 Project Objectives

- Monitor overall business performance using KPIs.
- Analyze revenue trends and growth patterns.
- Identify high-performing markets and zones.
- Understand customer revenue contribution.
- Evaluate product performance by revenue and quantity.
- Build interactive reports for business analysis.
- Identify incomplete product mappings and their impact on reporting.

## 🛠️ Tools & Technologies

| Technology         | Purpose                                        |
| ------------------ | ---------------------------------------------- |
| Microsoft Power BI | Dashboard development and visualization        |
| Power Query        | Data preparation and transformation            |
| DAX                | Measures and analytical calculations           |
| Data Modelling     | Connecting related business datasets           |
| Power BI Visuals   | Interactive charts, KPIs, matrices and slicers |

## 📑 Dashboard Pages

The report is organized into five analytical sections.

### 1. Sales Overview

Provides a consolidated view of overall business performance.

- Revenue and Sales Quantity KPIs
- Revenue Trend Analysis
- Top 10 Markets by Revenue
- Top 10 Markets by Sales Quantity
- Top 5 Customers by Revenue
- Top 5 Products by Revenue

### 2. Sales Trends

Analyzes how sales performance changes over time.

- Monthly Revenue Trend
- Monthly Revenue Comparison
- Revenue Growth Analysis using a Waterfall Chart
- Revenue vs Previous Year
- Annual Revenue Performance

### 3. Market Performance

Evaluates sales performance across markets and geographical zones.

- Total Markets
- Average Revenue per Market
- Top 10 Markets by Revenue
- Revenue Contribution by Zone
- Sales Quantity by Zone
- Revenue vs Sales Quantity by Market
- Market Performance Breakdown

### 4. Customer Analytics

Focuses on customer contribution and customer-type performance.

- Customer KPIs
- Revenue by Customer Type
- Top 10 Customers by Revenue
- Customer Performance Breakdown
- Customer Type Analysis

### 5. Product Performance Analysis

Analyzes product-level sales and product-type contribution.

- Total Products
- Total Product Types
- Average Revenue per Product
- Average Sales Quantity per Product
- Revenue by Product Type
- Sales Quantity by Product Type
- Top 10 Products by Revenue
- Top 10 Products by Quantity Sold
- Product Type Performance Summary

## 📈 DAX & Analytical Measures

DAX was used to create measures for business KPIs, performance comparisons, and contribution analysis.

**Total Markets**

```dax
Total Markets =
DISTINCTCOUNT('sales markets'[markets_code])
```

**Average Revenue per Market**

```dax
Avg Revenue per Market =
DIVIDE([Revenue], [Total Markets], 0)
```

**Total Products**

```dax
Total Products =
DISTINCTCOUNT('sales transactions'[product_code])
```

**Average Revenue per Product**

```dax
Avg Revenue per Product =
DIVIDE([Revenue], [Total Products], 0)
```

**Market Revenue Contribution**

```dax
Market Revenue Contribution =
DIVIDE(
    [Revenue],
    CALCULATE(
        [Revenue],
        ALL('sales markets')
    ),
    0
)
```

## 🔍 Data Quality Analysis

An important data-quality issue was identified during product performance analysis.

The product master table contained product codes from `Prod001` to `Prod279`, whereas the transaction table also contained product codes beyond this range.

As a result, **59 distinct product codes** did not have matching records in the product master table.

Instead of excluding these transactions, a calculated column was created using `COALESCE()`:

```dax
Product Type =
COALESCE(
    RELATED('sales products'[product_type]),
    "Unmapped"
)
```

This ensured that unmatched transactions remained included in the analysis under the category **Unmapped**.

### Key Finding

- Unmapped product codes: **59**
- Revenue contribution from unmapped products: **Approximately 47.53%**

This finding highlights the importance of maintaining complete and accurate master data for reliable business reporting.

## 🎛️ Interactive Features

The dashboard includes:

- Year and Month slicers.
- Customer Type filtering.
- Product Type and Product Code filtering.
- Cross-filtering between visuals.
- Interactive page navigation.
- Consistent visual formatting.
- Tooltips for additional information.

These features allow users to explore business performance dynamically across different dimensions.

## 💡 Business Value

The dashboard helps business users:

- Monitor overall sales performance.
- Compare revenue across different time periods.
- Identify high-performing markets and customers.
- Understand product and customer contribution.
- Analyze geographical sales patterns.
- Detect data-quality issues affecting product analysis.
- Support data-driven business decisions.

## 🚀 Future Enhancements

Potential improvements include:

- Adding profitability and profit-margin analysis, if supporting data is available.
- Implementing sales forecasting using machine learning.
- Performing customer segmentation using clustering.
- Automating data refresh and reporting.
- Developing additional business performance indicators.

## 📂 Project Structure

```text
Sales-Performance-PowerBI-Dashboard/
│
├── Dashboard/
│   └── Sales_Performance_Dashboard.pbix
│
├── Screenshots/
│   ├── Sales_Overview.png
│   ├── Sales_Trends.png
│   ├── Market_Performance.png
│   ├── Customer_Analytics.png
│   └── Product_Performance.png
│
├── Documentation/
│   └── Sales_Performance_Project_Report.pdf
│
└── README.md
```

## 🎓 Skills Demonstrated

- Data Analytics
- Business Intelligence
- Microsoft Power BI
- DAX
- Power Query
- Data Modelling
- Data Cleaning and Transformation
- KPI Development
- Data Visualization
- Business Performance Analysis
- Data Quality Analysis

## 📝 Conclusion

This project demonstrates how Power BI can be used to transform raw sales data into an interactive business intelligence solution.

By combining data modelling, DAX, KPI development, and visualization techniques, the dashboard provides a structured view of sales performance across multiple business dimensions.

It also demonstrates the importance of data quality in producing reliable analytical results.

---

**Project Status:** Completed

**Developed using:** Microsoft Power BI

**Project Category:** Data Analytics & Business Intelligence
