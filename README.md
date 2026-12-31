# Ecommerce Sales Analysis & Interactive Power BI Dashboard

## Project Overview

This project focuses on analysing ecommerce sales data and developing an interactive business intelligence dashboard using **Microsoft Power BI**.

The dashboard transforms raw ecommerce transaction data into meaningful business insights by analysing sales revenue, gross profit, profit margin, product performance, monthly trends, sales platforms, and country-wise performance.

It enables users to interact with the data through dynamic filters and explore different aspects of business performance.

## Dashboard Preview

📊 [View ecommerce power bI dashboard (PDF)](./ecommerce%20power%20bi%20dashboard.pdf)

## Project Objectives

- Analyse overall ecommerce sales and profitability.
- Monitor key business performance indicators through interactive KPI cards.
- Compare sales and gross profit across different ecommerce platforms.
- Identify high-performing product categories and top-selling products.
- Analyse monthly sales and profitability trends.
- Evaluate country-wise sales performance.
- Build an interactive dashboard for business performance monitoring.

## Tools & Technologies

- **Microsoft Power BI** – Interactive dashboard development and data visualisation.
- **Microsoft Excel** – Dataset storage and source data.
- **Power Query** – Data preparation and transformation.
- **DAX** – Calculated measures and KPI analysis.

## Dataset Overview

The dataset contains **1,000 ecommerce order records** covering January 2026 to December 2026.

It includes information related to:

- Order ID and order date
- Customer country and region
- Product category and product name
- Quantity, item price, and product cost
- Ecommerce platform
- Discount information
- Return and order status
- Customer segment
- Payment method and shipping mode
- Customer ratings and sales representatives

The analysis covers 10 countries, 3 ecommerce platforms, and 6 product categories.

## Dashboard Features

### 1. Key Performance Indicators (KPIs)

The dashboard displays five important business metrics:

| KPI | Value |
|---|---:|
| Total Sales | 1.79M |
| Gross Profit | 588.35K |
| Profit Margin | 32.84% |
| Units Sold | 6,490 |
| Total Orders | 1,000 |

### 2. Global Sales Distribution

A geographic visual representing sales distribution across customer countries, helping explore regional sales performance.

### 3. Sales by Category

A donut chart comparing revenue contributions across six product categories:

- Electronics
- Home & Kitchen
- Sports
- Fashion
- Beauty
- Books

### 4. Sales & Profit by Platform

Compares total sales revenue and gross profit across:

- Shopify
- eBay
- Amazon

### 5. Monthly Sales & Profit Trends

Analyses monthly revenue and gross profit throughout 2026 to identify variations in business performance.

### 6. Top 10 Products by Sales

Ranks the ten products generating the highest sales revenue, helping identify important product contributors.

### 7. Country Performance

A comparative table presenting:

- Customer Country
- Total Cost
- Gross Profit
- Revenue

## Interactive Dashboard Functionality

The dashboard includes interactive slicers that allow users to dynamically filter the visualisations:

- **Year Month** – Explore performance by month.
- **Customer Country** – Analyse specific geographic markets.
- **Platform** – Compare performance across ecommerce platforms.

The visualisations respond to filter selections, allowing users to explore business performance from different perspectives.

## Key Business Insights

### Product Category Performance

Electronics is the highest revenue-generating category, contributing approximately 1.05M in sales. Books records the lowest category revenue at approximately 51.73K.

### Platform Performance

Shopify leads the three platforms with approximately 627.38K in sales and 205.15K in gross profit.

### Top-Selling Products

Headphones is the highest revenue-generating product, followed by Laptop, Smartphone, Tablet, and Smartwatch.

### Monthly Sales Performance

September recorded the highest monthly sales at approximately 174.09K, while April recorded the lowest at approximately 98.87K.

### Geographic Performance

Japan generated the highest country-wise revenue at approximately 222.58K, followed by France at approximately 204.66K.

India and Singapore recorded the highest order counts, with 114 orders each.

## Business Problems & Recommendations

| Business Problem | Recommended Solution |
|---|---|
| Uneven revenue across product categories | Review product demand, pricing, inventory, and promotional strategies. |
| Differences in platform performance | Compare platform costs, fulfilment expenses, and profitability. |
| Revenue concentration among leading products | Monitor inventory and explore complementary product opportunities. |
| Monthly sales fluctuations | Investigate seasonal demand and plan marketing activities accordingly. |
| Differences in country-wise performance | Analyse average order value, product mix, and regional purchasing behaviour. |

## KPI Calculation Logic

The dashboard metrics are based on the following calculation definitions:

- **Total Sales** = SUM(Quantity × Item Price)
- **Total Cost** = SUM(Quantity × Product Cost)
- **Gross Profit** = Total Sales − Total Cost
- **Profit Margin** = (Gross Profit / Total Sales) × 100
- **Units Sold** = SUM(Quantity)
- **Total Orders** = DISTINCTCOUNT(Order ID)

*Note: The displayed Total Sales calculation is before applying the Discount field. Monetary figures are shown without a currency symbol because the source dataset does not specify a currency.*

## Project Structure

```text
Ecommerce-Sales-Analysis/
│
├── Dataset/
│   └── Ecommerce_Sales_Dataset.xlsx
│
├── Dashboard/
│   └── Ecommerce_Sales_Dashboard.pbix
│
├── Screenshots/
│   └── Ecommerce_Sales_Dashboard.png
│
├── Report/
│   └── Ecommerce_Sales_Analysis_Final_Project_Report.pdf
│
└── README.md
```

## Conclusion

This project demonstrates the application of business intelligence and data visualisation techniques to ecommerce transaction data.

By combining interactive KPI cards, analytical charts, geographic visualisations, and dynamic slicers, the dashboard provides a consolidated view of ecommerce sales and profitability.

The project highlights how data-driven analysis can support business understanding, performance monitoring, and informed decision-making.

---

**Project Domain:** Ecommerce Analytics & Business Intelligence

**Developed Using:** Microsoft Power BI and Microsoft Excel
