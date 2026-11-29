# Amazon India Sales Dashboard

**Student:** PUNITH KUMAR PATIL M  
**Tool used:** Microsoft Excel (Power BI compatible)

---

## 1. Project Overview

This project presents a clear, management-friendly sales dashboard built on Amazon India order data.  

The dashboard is designed for **Manoj** to share with his manager **Ravi**, who has a non-technical background. It consolidates Sales, Profit, Product & Category performance, Order Status, Payment methods, Fulfilment channels, and Geographic performance into one easy-to-understand view.  

The goal is to help Ravi quickly assess overall business health, identify strong and weak areas, and make informed decisions without needing technical knowledge.

---

## 2. Dataset

| Attribute              | Details                                      |
|------------------------|----------------------------------------------|
| Total Orders           | 10,000                                       |
| Columns                | 13                                           |
| Date Range             | 1 January 2024 – 30 August 2026              |
| Categories             | Electronics & Mobiles, Apparel & Fashion, Home & Kitchen, Beauty & Personal Care, Pantry & Groceries |
| States Covered         | 10 major Indian states                       |
| Key Metrics Available  | Sales, Profit, Quantity, Discount, Payment Method, Fulfilment, Order Status |

The dashboard fully addresses all four sections required in the project brief:
1. Overall Sales & Profit Performance  
2. Category & Product Performance  
3. Order Status & Revenue Loss  
4. Payment, Fulfilment & Geographic Performance  

---

## 3. Data Preparation

**Data Quality Checks**
- No missing values found in any column
- No duplicate Order IDs
- Data types validated and consistent
- Date range verified against source file

**Derived Fields Created**
- `YearMonth` – for monthly trend analysis
- `Is_Successful` – flag for Delivered + Shipped orders
- `Is_Returned` and `Is_Cancelled` – flags for revenue-loss tracking

**Treatment of Cancelled and Returned Orders**  
Main performance KPIs (Total Sales, Total Profit, Units Sold, Average Order Value, and Profit Margin) are calculated using **only Delivered and Shipped orders**.  

This approach reflects **realised revenue** and avoids inflating results with orders that did not complete successfully.  

Cancelled and Returned orders are tracked separately under **Revenue Loss**, along with Return Rate % and Cancellation Rate %. This is consistent with standard e-commerce reporting practices.

---

## 4. KPI Definitions

| KPI                    | Formula / Definition                                      |
|------------------------|-----------------------------------------------------------|
| Total Sales            | Sum of `Total_Sales_INR` for Delivered + Shipped orders   |
| Total Profit           | Sum of `Profit_INR` for Delivered + Shipped orders        |
| Total Orders           | Count of Delivered + Shipped orders                       |
| Total Units Sold       | Sum of Quantity on successful orders                      |
| Average Order Value    | Total Sales ÷ Total Orders                                |
| Profit Margin %        | (Total Profit ÷ Total Sales) × 100                        |
| Return Rate %          | (Returned Orders ÷ All Orders) × 100                      |
| Cancellation Rate %    | (Cancelled Orders ÷ All Orders) × 100                     |
| Revenue Loss           | Sum of `Total_Sales_INR` on Returned + Cancelled orders   |

---

## 5. Dashboard Preview

![Amazon India Sales Dashboard](screenshots/dashboard.png)

> Open `dashboard/Amazon_India_Dashboard.xlsx` and go to the **Dashboard** sheet for the full interactive version with charts and formatted tables.

---

## 6. Key Findings

1. **Electronics & Mobiles dominate the portfolio**  
   This category alone contributes **79.3%** of realised sales (₹11.11 Cr out of ₹14.01 Cr). Home & Kitchen is a distant second at approximately 11.5%. The business is heavily dependent on electronics performance.

2. **Strong overall profitability**  
   Realised sales stand at **₹14.01 Cr** with a profit of **₹3.32 Cr**, delivering a healthy **23.7% profit margin**. Average Order Value is ₹15,545 across 9,015 successful orders.

3. **Revenue leakage is moderate but material**  
   Combined Return Rate (4.9%) and Cancellation Rate (5.0%) result in nearly **10% of orders** not completing successfully. Absolute revenue loss is **₹1.56 Cr**. High-value electronics items appear frequently in both top-selling and high-loss lists.

4. **UPI and Amazon FBA are the preferred channels**  
   UPI accounts for nearly **50%** of successful orders. Amazon FBA handles **71%** of fulfilment. Cash on Delivery remains relevant but carries higher operational and cancellation risk.

5. **Sales are geographically concentrated**  
   Maharashtra, Karnataka, and Delhi together generate approximately **49%** of total realised sales. These three states represent the core markets for the business.

---

## 7. Recommendations

1. **Strengthen quality control on high-value Electronics**  
   Focus on Smartphones, Power Banks, Wireless Earbuds, and Smartwatches. Introduce tighter seller quality checks or return-score monitoring to protect the largest revenue segment.

2. **Prioritise the top three states**  
   Concentrate inventory placement, marketing spend, and promotional campaigns on Maharashtra, Karnataka, and Delhi while running controlled growth tests in Tamil Nadu, Uttar Pradesh, and Telangana.

3. **Shift payment mix further toward UPI and Amazon Pay Later**  
   Reduce reliance on Cash on Delivery where possible. This can improve cash conversion cycles and lower cancellation rates.

4. **Use the monthly trend as an early-warning system**  
   Sales are stable but not accelerating strongly. Regular review of the monthly Sales & Profit chart will help detect category or state-level softness early and allow timely corrective action.

---

## 8. How to Use the Dashboard

1. Open `dashboard/Amazon_India_Dashboard.xlsx`.
2. Navigate to the **Dashboard** sheet for the complete visual summary.
3. Review supporting sheets if needed:
   - `Raw_Data` – Original unedited dataset
   - `Cleaned_Data` – Dataset with helper columns
   - `Aggregates` – All summary tables (useful for Power BI import)

All primary KPIs already reflect only successful (Delivered + Shipped) orders.

---

## 9. Limitations

- The dataset is a sample/simulated extract; real production data would require additional freshness and anomaly checks.
- No customer-level or marketing-channel information is available, limiting deeper acquisition or lifetime-value analysis.
- Return and cancellation **reasons** are not provided — only the final status is available.
- Geographic coverage is limited to the 10 states present in the source file.
- Full interactive filtering (by month, category, or state) is best experienced after importing the model into Power BI Desktop.

---

### Repository Structure

```
amazon-india-sales-dashboard/
├── README.md
├── data/
│   └── Amazon_Sales_Data_India.xlsx
├── dashboard/
│   └── Amazon_India_Dashboard.xlsx
└── screenshots/
    ├── dashboard.png
    └── dashboard.pdf
```
