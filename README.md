# Amazon India Power BI Dashboard
**Student's Name:** 
SHALINI GHOSH 
**Tools Used:**
- Microsoft Power BI
- Microsoft Excel
- DAX

## Project Files

## Project Overview
A four-page interactive Power BI dashboard
analysing Amazon India sales and business performance.

## 2. Dataset
- **Size:** 10,000 rows and 13 columns (Columns A to M)
- **Date range:** 2024 to 2025
- **Key fields included:** Order ID, Order Date, Category, Product, Quantity, Unit Price INR, Discount Pct, Total Sales INR, Profit INR, Payment Mode, Fullfilment, Ship Status and Order Status.
- **Scope:** Covers Executive Overview, Sales & Profit Analysis, Product & Order Insights, and Payment & Operations as outlined in the project brief.

## 3. Data preparation
- **Checks done:** Checked all 10,000 rows in Power Query for missing/null values, verified `Order_ID` for duplicates, and confirmed proper data types (dates formatted as Date, currency fields as Decimal Number, and quantities as Whole Number).
- **Fields & measures created:** Used Power BI's built-in date hierarchy on `Order_Date` (Year, Quarter, Month, Day) for trend analysis, and created DAX measures for **Total Sales**, **Total Profit**, **Profit Margin**, **Total Orders**, and **Average Order Value**.
- **How I treated cancelled and returned orders:** Kept all records in the model and used `Order_Status` to track completed, cancelled, and returned orders across visuals (or filtered by `Order_Status` via slicers) so both gross activity and order fulfillment performance can be analyzed transparently.

## 4. KPI definitions
- **Total Sales** = `SUM(Sheet1[Total_Sales_INR])`
- **Total Profit** = `SUM(Sheet1[Profit_INR])`
- **Profit Margin %** = `DIVIDE([Total Profit], [Total Sales], 0)`
- **Total Orders** = `DISTINCTCOUNT(Sheet1[Order_ID])`
- **Average Order Value** = `DIVIDE([Total Sales], [Total Orders], 0)`

## 5. Dashboard preview

### Executive Overview
![Dashboard](screenshots/executiveoverview.png)

### Additional Dashboard Pages
- **Sales & Profit Analysis:** ![Sales & Profit Analysis](screenshots/sales-and-profit-analysis.png)
- **Product & Order Insights:** ![Product & Order Insights](screenshots/product-and-order-insights.png)
- **Payment & Operations:** ![Payment & Operations](screenshots/payment.png)

## 6. Key findings
1. **Overall Business Scale & Margin:** Across **10,000 orders** (**25,000 units sold**) from January 2024 to August 2026, Amazon India generated **₹155.79M** in Total Sales and **₹33.17M** in Total Profit, maintaining a healthy overall **Profit Margin of 21%** and an **Average Order Value of ₹15.58K**.
2. **Electronics & Mobiles Dominates Revenue & Volume:** **Electronics & Mobiles** is the single largest category, generating over **₹110M** in sales (roughly **70%+** of total revenue) and **3,050 orders**, led by high-ticket items such as **Laptop Backpacks**, **Power Banks (20000mAh)**, **5G Smartphones**, and **Wireless Earbuds**. By contrast, **Pantry & Groceries** accounts for the smallest share at **990 orders** (**32.4%** of top category volume).
3. **High Fulfillment Completion Rate:** **81.47%** (**8,150 orders**) were successfully **Delivered**, while **8.68%** (**870 orders**) were **Cancelled** and **4.85%** (**490 orders**) were **Returned**, meaning **13.53%** of total order volume did not convert into completed deliveries.
4. **Digital Payments & FBA Lead Operations:** **UPI** is the primary payment method at **₹78.32M** (**50.4%** of sales), followed by **Credit/Debit Cards** at **₹31.07M** (**19.94%**) and **Cash on Delivery (COD)** at **₹23.10M** (**14.83%**). On the fulfillment side, **Amazon (FBA)** consistently handles the vast majority of monthly sales compared to **Merchant (FBM)** and **Seller Flex**.

## 7. Recommendations
1. **Expand High-Margin Accessories & Bundling in Electronics:** Since **Electronics & Mobiles** drives over **70%** of total sales (**₹110M+**) with a strong **₹15.58K** Average Order Value, introduce cross-sell product bundles (e.g., pairing **5G Smartphones** with **Wireless Earbuds** and **Power Banks**) and targeted seasonal promotions around peak months (such as January and August) to boost basket size further.
2. **Reduce the 13.53% Cancellation & Return Leakage:** With **870 cancelled** and **490 returned** orders eroding realized profit, audit the top return reasons in high-volume categories like **Electronics & Mobiles** and **Apparel & Fashion**, and improve pre-shipment confirmation for **COD orders** (**14.83%** of sales) to cut down avoidable cancellations.
3. **Incentivize UPI & Migrate FBM Sellers to FBA:** Because **UPI** already accounts for **50.4%** (**₹78.32M**) of sales and **Amazon (FBA)** drives the bulk of fulfilled volume, offer instant bank/UPI cashback incentives to shift remaining COD customers to prepaid digital payments, and onboard top-performing **Merchant (FBM)** sellers into **FBA** to improve delivery reliability across high-demand states.

## 8. How to use the dashboard
- **Page Navigation:** Switch between the four report pages (**Executive Overview**, **Sales & Profit Analysis**, **Product & Order Insights**, and **Payment**) using the page tabs at the bottom of the Power BI report.
- **Interactive Cross-Filtering:** Click on any bar, donut slice, map region, or funnel stage (such as a specific **Category**, **Order Status**, **Payment Method**, or **Ship State**) to dynamically cross-filter all KPIs and visuals on that page.
- **Filters Pane:** Use the Power BI **Filters** panel on the right to slice the data by specific years, months, fulfillment channels, or product categories.

## 9. Limitations
- **No Customer-Level Demographics:** The dataset does not include customer IDs, age groups, or repeat-purchase history, so customer lifetime value (CLV) and retention cohorts cannot be measured.
- **No Marketing or Logistics Cost Breakdown:** Profit figures reflect product-level margins (`Profit_INR`) and do not account for external advertising spend, warehouse storage fees, or return shipping costs.

enshots.
