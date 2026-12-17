# Amazon India Sales Dashboard

**Student:** Sanu Kumar Singh  
**Tool Used:** Microsoft Excel  
**Project Type:** Data Analytics and Business Intelligence  
**Internship:** Sapphire IQ

## 1. Project Overview

This project is an interactive sales and business performance dashboard developed using Microsoft Excel to analyze Amazon India sales data. It helps business managers understand sales performance, profitability, product demand, order status, payment preferences, fulfillment methods and regional performance.

The dashboard supports data-driven business decisions through interactive visualizations, dynamic KPIs and multidimensional filtering.

## 2. Dataset

The dataset was provided by Sapphire IQ for educational and internship purposes.

| Dataset Attribute | Details |
|---|---|
| Total Records | 10,000 |
| Original Columns | 13 |
| Columns After Preprocessing | 14 |
| Starting Date | 1 January 2024 |
| Ending Date | 30 August 2026 |
| Product Categories | 5 |
| Payment Methods | 5 |
| Fulfillment Methods | 3 |
| Order Statuses | 4 |

The analysis covers overall business performance, monthly trends, product categories, top-selling products, order status, payment methods, fulfillment and state-wise sales.

## 3. Data Preparation

The following data quality checks and preprocessing operations were performed:

- Verified all 10,000 order records.
- Checked missing values and found none.
- Checked duplicate order IDs and found none.
- Checked duplicate records and found none.
- Preserved all original order dates and source values.
- Converted the working dataset into a structured Excel table named AmazonSales.
- Created a Month_Year field for monthly trend analysis using the formula `=DATE(YEAR(B2),MONTH(B2),1)`.
- Created nine PivotTables for business analysis and dynamic KPI calculations.

### Treatment of Cancelled and Returned Orders

Cancelled and returned orders were retained to support order status and operational performance analysis.

The Total Sales KPI represents gross recorded sales across all order statuses. Cancelled and returned orders contribute sales values in the source dataset but have zero recorded profit.

Excluding cancelled and returned orders reduces recorded sales from approximately ₹15.58 crore to ₹14.01 crore. This remaining amount includes shipped orders and should not be interpreted as confirmed realized revenue.

## 4. KPI Definitions

| KPI | Calculation | Overall Value |
|---|---|---:|
| Total Sales | SUM of Total_Sales_INR | ₹15.58 Cr |
| Total Profit | SUM of Profit_INR | ₹3.32 Cr |
| Total Orders | Count of Order_ID | 10,000 |
| Total Units Sold | SUM of Quantity | 24,926 |
| Profit Margin | Total Profit / Total Sales × 100 | 21.29% |
| Average Order Value | Total Sales / Total Orders | ₹15,578.99 |
| Return Rate | Returned Orders / Total Orders × 100 | 4.85% |
| Cancellation Rate | Cancelled Orders / Total Orders × 100 | 5.00% |

The six dashboard KPI cards are dynamically linked to PivotTable values and respond to connected filters. Return and cancellation rates are calculated separately in the KPIs worksheet.

## 5. Dashboard Preview

![Amazon India Sales Dashboard](screenshots/dashboard.png)

[View Dashboard PDF](screenshots/dashboard.pdf)

### Dashboard Features

- Six dynamic KPI cards.
- Eight analytical charts.
- Five interactive slicers.
- Interactive monthly timeline.
- Amazon-inspired navy and orange visual theme.
- Dynamic PivotTable-based calculations.

### Dashboard Visualizations

1. Monthly Sales and Profit Trend
2. Category Performance Analysis
3. Top 10 Products by Sales
4. Order Status Distribution
5. Category-wise Returns and Cancellations
6. Sales by Payment Method
7. Fulfillment Method Analysis
8. State-wise Sales Performance

## 6. Key Findings

1. **Category Performance:** Electronics & Mobiles generates approximately ₹12.36 crore, representing 79.32% of gross recorded sales. This indicates significant revenue concentration in one product category.

2. **Payment Preferences:** UPI contributes 50.40% of total recorded sales, making it the leading payment method.

3. **Fulfillment Performance:** Amazon FBA contributes approximately 69.02% of recorded sales, indicating strong dependence on Amazon-managed fulfillment.

4. **Regional Performance:** Maharashtra leads state-wise sales with approximately ₹2.96 crore, followed by Karnataka and Delhi.

5. **Order Performance:** Out of 10,000 orders, 8,147 were delivered, 868 were shipped, 500 were cancelled and 485 were returned. Cancelled and returned orders represent 9.85% of total orders and approximately ₹1.56 crore in gross recorded order value.

## 7. Recommendations

1. **Optimize Inventory and Diversify Revenue:** Prioritize inventory availability for Electronics & Mobiles while developing growth opportunities in other categories to reduce revenue concentration risk.

2. **Reduce Returns and Cancellations:** Investigate product quality, inaccurate product descriptions, inventory availability and delivery issues to identify potential causes of unsuccessful orders. Monitor category-wise return and cancellation rates regularly.

3. **Improve Payment and Fulfillment Performance:** Maintain reliable UPI payment processing and evaluate Amazon FBA performance against other fulfillment methods using additional delivery cost, delivery time and customer satisfaction data.

## 8. How to Use the Dashboard

1. Download the Excel dashboard from the dashboard folder.
2. Open the workbook using Microsoft Excel.
3. Navigate to the Dashboard worksheet.
4. Use the available slicers to filter the analysis:

   - Category
   - Ship State
   - Payment Method
   - Order Status
   - Fulfillment Method

5. Use the monthly timeline to analyze selected periods.
6. Use the clear-filter buttons to restore the overall dashboard.

The category-wise returns and cancellations chart retains its dedicated order-status filter so it can focus on unsuccessful orders.

### Repository Structure

- `README.md` — Project documentation.
- `data/` — Original unmodified dataset.
- `dashboard/` — Interactive Excel dashboard.
- `screenshots/dashboard.png` — Dashboard preview.
- `screenshots/dashboard.pdf` — Printable dashboard export.

## 9. Limitations

- The analysis is limited to the dataset provided by Sapphire IQ.
- The dashboard does not use live Amazon sales data.
- Gross recorded sales include cancelled and returned orders and do not represent confirmed realized revenue.
- Customer demographics, delivery costs, delivery times and reasons for returns are not available.
- The dashboard provides descriptive analytics rather than predictive forecasting.
- Full interactive functionality requires a compatible version of Microsoft Excel.

---

**Developed by:** Sanu Kumar Singh  
**Education:** B.Tech in Artificial Intelligence  
**University:** SAGE University, Bhopal

**Acknowledgment:** Sapphire IQ for providing the dataset and internship project guidelines.

This project was developed for educational and portfolio purposes and is not an official Amazon dashboard.
