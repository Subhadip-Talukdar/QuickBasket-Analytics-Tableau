# QuickBasket – Retail & Quick Commerce Analytics Dashboard
> **Live Interactive Dashboard:** [View QuickBasket Analytics Dashboard on Tableau Public](https://public.tableau.com/app/profile/subhadip.talukdar/viz/QuickBasketDashboard/QuickBasket)
## Introduction

I recently completed a **QuickBasket Retail & Quick Commerce Analytics Dashboard project** focused on transforming retail transaction data into meaningful business and operational insights.

The project analyzes QuickBasket business data to understand sales performance, profitability, store operations, delivery efficiency, customer satisfaction, and purchasing behavior.

The goal was not simply to create charts, but to understand retail business performance from a business perspective and build an interactive dashboard that can help stakeholders monitor performance and make data-driven decisions.

## Project Objective

- Analyze overall sales and revenue performance
- Understand monthly sales performance against targets
- Analyze store-wise sales and delivery performance
- Compare profit margins and discounts across product categories
- Analyze delivery performance across cities
- Identify delivery punctuality and SLA patterns
- Understand the impact of delivery performance on customer ratings
- Analyze customer loyalty and order frequency
- Compare business performance across different dimensions
- Build an interactive dashboard for business monitoring

## Project Goal

**Raw Data → Cleaning → Analysis → Visualization → Business Insights**

## Repository Structure

```text
QuickBasket-Tableau-Analytics/
│
├── 📁 Data/
│   └── QuickBasket_Dataset.xlsx
│
├── 📁 Dashboard/
│   └── QuickBasket_Dashboard.png
│   └── QuickBasket_Dashboard.twbx
│
└── 📄 README.md
```

### Folder Description

| Folder/File | Description |
|---|---|
| `Data/` | Contains the QuickBasket dataset used for analysis |
| `Dashboard/` | Contains the QuickBasket Tableau Dashboard |
| `README.md` | Complete project documentation and analysis |

## Dataset Overview

The dataset contains QuickBasket retail and quick-commerce business records.

The dataset includes fields covering:

- Order ID
- Customer ID
- Rider ID
- Store ID
- Store Name
- City
- Product Details
- Category
- Order Time
- Delivered Time
- Order Status
- Payment Mode
- Quantity
- MRP
- Discount Amount
- Line Cost
- Customer Rating
- Promised Delivery Minutes
- Sales Target
- Store Location

The dataset provides a foundation for analyzing both **retail business performance and delivery operations**.

## Tools & Technologies

- Excel
- Tableau
- Data Cleaning
- Data Analysis
- Calculated Fields
- Level of Detail (LOD) Expressions
- Table Calculations
- Parameters
- Dashboard Development
- KPI Analysis
- Business Intelligence
- Data Visualization

## Dashboard Overview

The **QuickBasket Retail & Quick Commerce Analytics Dashboard** provides a comprehensive view of sales, profitability, customer behavior, and delivery performance through interactive visualizations.

It contains:

- KPI cards
- Monthly Net Sales vs Target
- Store Punctuality Map
- Rating Impact Analysis
- Top 3 On-Time Performing Stores
- Top 3 Net Sales Performing Stores
- Customer Loyalty & Order Frequency
- Delivery SLA Breakdown by City
- Category Margin & Discount Analysis
- City-Wise Delivery Punctuality Heatmap

The KPI section provides an executive-level overview of:

- Net Sales
- Profit Margin
- Delivered Orders
- Average Order Value (AOV)
- On-Time Delivery Percentage
- Average Order Rating

**Filters:** City | Order Status | Payment Mode | Category

## Key Dashboard Metrics

| Metric | Value |
|---|---:|
| Net Sales | ₹18,70,610 |
| Profit Margin | 22.70% |
| Delivered Orders | 5,551 |
| Average Order Value | ₹337 |
| On-Time Delivery | 71.56% |
| Average Order Rating | 4.071 |

## Sales Analysis

The dashboard analyzes monthly sales performance against sales targets.

The analysis focuses on:

- Monthly Net Sales
- Sales Target Achievement
- Monthly Sales Trends
- Revenue Performance
- Store-Level Sales Contribution

The displayed dashboard highlights **₹18,70,610 in Net Sales** and **22.70% Profit Margin**.

## Store Performance Analysis

The dashboard compares store performance based on:

- Store-wise Net Sales
- Store-wise On-Time Delivery Percentage
- Geographical Store Locations

The top three stores by Net Sales are:

1. Whitefield Hub – ₹1,82,213
2. Koramangala Hub – ₹1,78,799
3. Powai Hub – ₹1,76,564

This analysis provides a comparison of store revenue contribution and delivery performance.

## Delivery Performance Analysis

The dashboard tracks delivery performance across different cities and order time slots.

It analyzes:

- Overall On-Time Delivery
- City-Wise Delivery Performance
- Delivery SLA Categories
- Late Delivery Distribution
- Store Punctuality
- Order Time Slot Performance

The displayed dashboard reports an overall **71.56% On-Time Delivery Rate**.

## Customer Rating Analysis

The dashboard analyzes the relationship between delivery punctuality and customer satisfaction.

It compares:

**On-Time Order Rating: 4.26**

**Late Order Rating: 3.60**

This analysis helps understand how delivery punctuality is associated with customer experience.

## Category Margin & Discount Analysis

The dashboard analyzes category-wise profitability and discount percentages.

It includes:

- Staples
- Snacks & Beverages
- Personal Care
- Household
- Fruits & Vegetables
- Dairy & Bakery

The displayed analysis shows **Personal Care as the highest-margin category**, while **Staples has the lowest profit margin**.

## Customer Loyalty Analysis

The dashboard analyzes customer purchasing frequency by grouping customers into different order-frequency bands.

The analysis includes:

- 1 Order
- 2–3 Orders
- 4–6 Orders
- 7–10 Orders
- 11+ Orders

The dashboard helps understand customer purchasing patterns and repeat-order behavior.

## Key Insights
1. **Net Sales missed the target in all 18 months**, finishing at **96.7% of target** overall.
2. The business generated **₹18,70,610** in Net Sales.
3. The overall Profit Margin was **22.70%**.
4. A total of **5,551** orders were successfully delivered.
5. The Average Order Value was **₹337**.
6. The overall On-Time Delivery Rate was **71.56%**.
7. Whitefield Hub recorded the highest Net Sales of **₹1,82,213** (followed by Koramangala Hub at **₹1,78,799** and Powai Hub at **₹1,76,564**).
8. Delhi recorded the highest city-level on-time delivery performance (led by **Saket Hub**, **Rohini Hub**, and **Dwarka Hub**).
9. Bengaluru recorded the lowest city-level on-time delivery performance.
10. Evening deliveries (**17–21**) were the weakest-performing time slot in Bengaluru at only **29.32% on time**. Increasing rider capacity during the **5 pm to 9 pm** window is recommended to address this bottleneck.
11. On-time orders received an average rating of **4.26**, compared with **3.60** for late orders (overall average rating: **4.071**).
12. **Personal Care** recorded the highest profit margin at **33.14%**.
13. The largest customer segment placed **2–3 orders** (**400 customers**), followed by **4–6 orders** (**342 customers**), highlighting strong repeat purchasing behavior.

## Conclusions

This project demonstrates how QuickBasket retail data can be transformed into an interactive business analytics dashboard.

The dashboard provides a consolidated view of:

**Sales → Profitability → Store Performance → Delivery → Customer Satisfaction → Customer Loyalty**

It can support business stakeholders in monitoring sales performance, identifying delivery challenges, understanding product profitability, evaluating customer satisfaction, and making more informed business decisions.

## Author

**Subhadip Talukdar**

**Excel | SQL | Python | Pandas | NumPy | Matplotlib | Tableau | Data Visualization | Dashboard Development | Data Analysis**
