# E-Commerce Performance and Customer Insights Dashboard

## Project Overview

This project focuses on analysing e-commerce order data to understand order performance, product contribution, customer purchasing patterns, payment preferences and order distribution.

Using Microsoft Power BI, I transformed the dataset into an interactive dashboard that presents key business metrics and visual insights. The goal was to make the data easier to understand and identify patterns that could support better business decisions.

## Project Objectives

The main objectives of this project were to:

- Analyse the overall value and volume of e-commerce orders.
- Examine monthly order value trends.
- Identify products contributing the most to recorded order value.
- Understand the distribution of orders across different statuses.
- Analyse customer payment preferences.
- Compare product quantities ordered.
- Examine order distribution by referral source and order status.

## Dataset Description

The dataset contains **1,200 e-commerce order records** covering the period from January 2023 to June 2025.

It includes information such as:

- Order ID
- Order Date
- Customer ID
- Product
- Quantity
- Unit Price
- Shipping Address
- Payment Method
- Order Status
- Tracking Number
- Items in Cart
- Coupon Code
- Referral Source
- Total Price

## Tools Used

- **Microsoft Excel:** Dataset inspection and preparation.
- **Microsoft Power BI Desktop:** Data analysis, visualisation and dashboard development.

## Key Performance Indicators (KPIs)

The dashboard presents three major performance indicators:

| KPI | Result |
|---|---:|
| Recorded Order Value | 1,264,761.96 |
| Total Orders | 1,200 |
| Unique Customers | 1,189 |

## Dashboard Visualisations

The dashboard contains six major visualisations:

1. **Monthly Order Value Trend:** Shows changes in recorded order value over time.
2. **Order Value by Product:** Compares the recorded order value contributed by each product.
3. **Order Status Distribution:** Shows the distribution of orders across delivered, shipped, pending, returned and cancelled statuses.
4. **Orders by Payment Method:** Examines the different payment methods used by customers.
5. **Quantity Sold by Product:** Compares the quantities ordered across products.
6. **Orders by Referral Source and Status:** Examines how orders from different referral sources are distributed across order statuses.

The dashboard also includes date and product slicers for interactive filtering.

## Key Findings

Some of the major findings from the analysis include:

- A total of 1,200 orders were recorded, with 1,189 unique customers.
- The recorded order value was 1,264,761.96.
- June 2024 recorded the highest monthly order value, at 68,068.54.
- Chair recorded the highest product order value at 195,620.11, closely followed by Printer at 195,612.61.
- Cancelled orders accounted for 250 records, while returned orders accounted for 247.
- Combined, cancelled and returned orders represented approximately 41.4% of all recorded orders.

## Important Analytical Note

The recorded order value represents the sum of the `TotalPrice` column across all order statuses. It includes cancelled and returned orders and should therefore not be interpreted as realised revenue or net sales.

## Project Structure

```text
DecodeLabs-Project-4/
│
├── Dataset/
│   └── Dataset for Data Analytics 2.xlsx
│
├── PowerBI/
│   └── DecodeLabs_Ecommerce_Performance_Dashboard.pbix
│
├── Screenshots/
│   └── Dashboard screenshots
│
└── README.md
```

## Conclusion

This project provided an opportunity to apply data analytics concepts using a real-world-style e-commerce dataset.

Through data exploration, KPI development and interactive visualisation, I was able to identify order patterns, compare product performance and examine customer purchasing behaviour.

Beyond presenting figures, the dashboard demonstrates how data can be transformed into meaningful information that supports business understanding and decision-making.

---

**Project:** DecodeLabs Data Analytics Project 4  
**Focus:** E-Commerce Data Analysis and Business Intelligence  
**Tool:** Microsoft Power BI Desktop
