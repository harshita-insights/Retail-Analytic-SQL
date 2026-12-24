# Retail Analytics Case Study: Data Cleaning, Customer Segmentation & Product Performance Analysis

## Executive Summary

This study presents an end-to-end data analysis and SQL solution for a retail company experiencing stagnant revenue growth, inventory misalignment, and limited visibility into customer engagement. 
By analyzing **1,000 customer profiles**, **200 catalog products**, and **5,000 distinct sales transactions** (generating **$702,003.62 in clean gross revenue**), we identified key growth drivers, operational bottlenecks, and clear customer segments.

### Key Insights At a Glance

1. **High Retention, Medium Basket Size**: **95.0% of active purchasing customers are repeat buyers** (placing 2+ transactions). However, **55.9% of all customers** fall into the *Mid-Value* segment (11–30 items purchased), while only **0.7% (7 customers)** reach *High-Value* status (>30 items).
2. **Severe Inventory Imbalance**: **92 products (46.0% of catalog)** are severely overstocked with stock-to-sales ratios exceeding **5.0x**, tying up capital. Conversely, **14 high-demand products** face imminent stockout risks (e.g., `Product_93` is completely out of stock despite selling 52 units).
3. **Category Revenue Drivers**: **Home & Kitchen** is the top revenue generator ($217,755.94 across 58 products), followed by **Electronics** ($177,548.48) and **Clothing** ($162,874.21).
4. **Data Hygiene Vulnerability**: A 100x pricing entry typo on `Product_51` ($9,312.00 vs catalog $93.12) inflated raw transaction totals by over $184,000. Data deduplication and price normalization were required to establish true financial metrics.

---

## Data Quality & Cleaning Protocol

Prior to conducting business analysis, an exploratory data audit was executed across all three raw datasets (`customer_profiles.csv`, `product_inventory.csv`, and `sales_transaction.csv`).

```
                              RAW DATA AUDIT MATRIX
┌─────────────────────────┬──────────────┬──────────────────┬─────────────────────────────────────┐
│ Dataset                 │ Raw Rows     │ Clean Rows       │ Identified Issues & Remediation     │
├─────────────────────────┼──────────────┼──────────────────┼─────────────────────────────────────┤
│ sales_transaction       │ 5,002        │ 5,000            │ • 2 exact duplicate transactions    │
│                         │              │                  │   (IDs 4999 & 5000) removed.        │
│                         │              │                  │ • Product_51 price typo ($9,312 vs  │
│                         │              │                  │   $93.12) corrected via Catalog Join│
│                         │              │                  │ • DD/MM/YY dates converted to ISO.  │
├─────────────────────────┼──────────────┼──────────────────┼─────────────────────────────────────┤
│ customer_profiles       │ 1,000        │ 1,000            │ • 13 missing Location values        │
│                         │              │                  │   imputed as 'Unknown'.             │
│                         │              │                  │ • DD/MM/YY dates converted to ISO.  │
├─────────────────────────┼──────────────┼──────────────────┼─────────────────────────────────────┤
│ product_inventory       │ 200          │ 200              │ • 100% complete, no nulls.          │
│                         │              │                  │   Validated catalog unit prices.    │
└─────────────────────────┴──────────────┴──────────────────┴─────────────────────────────────────┘
```

---

## Business Overview & Baseline Performance

```
                           KEY PERFORMANCE INDICATORS
┌───────────────────────────────────────────────┬────────────────────────────────┐
│ Metric                                        │ Metric Value                   │
├───────────────────────────────────────────────┼────────────────────────────────┤
│ Total Registered Customers                    │ 1,000                          │
│ Active Purchasing Customers                   │ 989 (98.9%)                    │
│ Inactive / Zero-Order Customers               │ 11 (1.1%)                      │
│ Total Clean Transactions                      │ 5,000                          │
│ Total Volume Sold                             │ 12,325 units                   │
│ Net Gross Revenue                             │ $702,003.62                    │
│ Average Order Value (AOV)                     │ $140.40                        │
│ Average Units per Order                       │ 2.47 units                     │
└───────────────────────────────────────────────┴────────────────────────────────┘
```

---

## Product Performance & Inventory Analysis

### Top 5 Best-Selling Products by Revenue

| Product ID | Product Name | Category | Unit Price | Current Stock | Units Sold | Total Revenue | Revenue Share |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **17** | Product_17 | Beauty & Health | $94.50 | 467 | 100 | **$9,450.00** | 1.35% |
| **87** | Product_87 | Home & Kitchen | $84.97 | 258 | 92 | **$7,817.24** | 1.11% |
| **179** | Product_179 | Clothing | $85.91 | 370 | 86 | **$7,388.26** | 1.05% |
| **96** | Product_96 | Electronics | $99.06 | 134 | 72 | **$7,132.32** | 1.02% |
| **54** | Product_54 | Electronics | $82.01 | 338 | 86 | **$7,052.86** | 1.00% |

### Bottom 5 Underperforming Products

| Product ID | Product Name | Category | Unit Price | Current Stock | Units Sold | Total Revenue | Inventory Status |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **139** | Product_139 | Beauty & Health | $10.30 | 390 | 47 | **$484.10** | Overstocked (8.3x) |
| **161** | Product_161 | Clothing | $10.95 | 329 | 50 | **$547.50** | Overstocked (6.6x) |
| **159** | Product_159 | Electronics | $17.42 | 240 | 35 | **$609.70** | Overstocked (6.9x) |
| **20** | Product_20 | Clothing | $10.53 | 476 | 58 | **$610.74** | Overstocked (8.2x) |
| **178** | Product_178 | Clothing | $11.21 | 247 | 55 | **$616.55** | Overstocked (4.5x) |

### Product Category Breakdown

```
                         CATEGORY REVENUE & STOCK MATRIX
┌─────────────────┬───────────────┬────────────────┬───────────────┬─────────────────┬──────────────┐
│ Category        │ Catalog Count │ Current Stock  │ Units Sold    │ Total Revenue   │ Revenue Share│
├─────────────────┼───────────────┼────────────────┼───────────────┼─────────────────┼──────────────┤
│ Home & Kitchen  │ 58 products   │ 14,357 units   │ 3,477 units   │ $217,755.94     │ 31.02%       │
│ Electronics     │ 47 products   │ 11,878 units   │ 3,037 units   │ $177,548.48     │ 25.29%       │
│ Clothing        │ 45 products   │ 11,460 units   │ 2,810 units   │ $162,874.21     │ 23.20%       │
│ Beauty & Health │ 50 products   │ 12,398 units   │ 3,001 units   │ $143,824.99     │ 20.49%       │
└─────────────────┴───────────────┴────────────────┴───────────────┴─────────────────┴──────────────┘
```

### Inventory Health & Stockout Risk Analysis

By calculating the **Stock-to-Sales Velocity Ratio** ($\frac{\text{Current Stock}}{\text{Units Sold}}$), products were categorized into 4 inventory health tiers:

1. **Severely Overstocked (> 5.0x Ratio)**: **92 products** (e.g., `Product_124` has 472 units in stock but sold only 37 units). Tying up excess working capital.
2. **Moderately Overstocked (2.0x–5.0x Ratio)**: **78 products**. Healthy buffer, but requires monitoring.
3. **Optimal Stock (0.8x–2.0x Ratio)**: **23 products**. Balanced turnover.
4. **High Stockout Risk (< 0.8x Ratio)**: **14 products** (e.g., `Product_93` has 0 stock remaining after 52 sales; `Product_35` has only 10 units left after 63 sales). Urgent replenishment required!

---

## Customer Segmentation Analysis

Customers were segmented based on their **Total Quantity Purchased** as specified in the business objectives:
- **No Orders**: $0$ items
- **Low**: $1\text{ to }10$ items
- **Mid**: $11\text{ to }30$ items
- **High Value**: $> 30$ items

### Segment Performance Summary

```
                           CUSTOMER SEGMENTATION SUMMARY
┌──────────────┬───────────────┬────────────────┬───────────────┬────────────────┬───────────────┬────────────┐
│ Segment      │ Cust. Count   │ Cust. Share    │ Total Revenue │ Revenue Share  │ Avg Spend/Cust│ Avg Qty/Cust│
├──────────────┼───────────────┼────────────────┼───────────────┼────────────────┼───────────────┼────────────┤
│ No Orders    │ 11            │ 1.1%           │ $0.00         │ 0.00%          │ $0.00         │ 0.0        │
│ Low          │ 423           │ 42.3%          │ $162,204.60   │ 23.11%         │ $383.46       │ 6.8        │
│ Mid          │ 559           │ 55.9%          │ $524,533.57   │ 74.72%         │ $938.35       │ 16.5       │
│ High Value   │ 7             │ 0.7%           │ $15,265.45    │ 2.17%          │ $2,180.78     │ 34.3       │
├──────────────┼───────────────┼────────────────┼───────────────┼────────────────┼───────────────┼────────────┤
│ Total        │ 1,000         │ 100.0%         │ $702,003.62   │ 100.00%        │ $702.00       │ 12.3       │
└──────────────┴───────────────┴────────────────┴───────────────┴────────────────┴───────────────┴────────────┘
```

> [!IMPORTANT]
> **Key Finding**: The **Mid-Value Segment** is the primary growth engine, contributing **74.72% of total revenue ($524,533.57)** across 559 customers. Converting just 10% of Mid-Value customers into High-Value (>30 items) would add over **$70,000 in incremental revenue**.

### Regional Results
- **West**: 272 customers (3 No Orders, 114 Low, 154 Mid, 1 High Value)
- **North**: 248 customers (3 No Orders, 102 Low, 143 Mid, 0 High Value)
- **South**: 242 customers (3 No Orders, 109 Low, 128 Mid, 2 High Value)
- **East**: 225 customers (2 No Orders, 93 Low, 127 Mid, 3 High Value)
- **Unknown**: 13 customers (0 No Orders, 5 Low, 7 Mid, 1 High Value)

---

## Customer Purchasing Behavior & Loyalty Analysis

### Repeat Purchase Cohort Analysis

```
                        PURCHASE FREQUENCY & LOYALTY COHORTS
┌───────────────────────────┬──────────────┬───────────────┬────────────────┬───────────────┬────────────────┐
│ Loyalty Cohort            │ Cust. Count  │ Cust. Share   │ Total Orders   │ Total Revenue │ Avg Spend/Cust │
├───────────────────────────┼──────────────┼───────────────┼────────────────┼───────────────┼────────────────┤
│ 0 Orders (Inactive)       │ 11           │ 1.10%         │ 0              │ $0.00         │ $0.00          │
│ 1 Order (One-Time Buyer)  │ 39           │ 3.90%         │ 39             │ $5,458.97     │ $139.97        │
│ 2–5 Orders (Repeat Buyer) │ 551          │ 55.10%        │ 2,058          │ $281,322.38   │ $510.57        │
│ 6+ Orders (Loyal Buyer)   │ 399          │ 39.90%        │ 2,903          │ $415,222.27   │ $1,040.66      │
└───────────────────────────┴──────────────┴───────────────┴────────────────┴───────────────┴────────────────┘
```

> [!NOTE]
> **Retention Insight**: Over **95.0% of purchasing customers** return for multiple transactions. The **6+ Orders cohort** accounts for **59.1% of company revenue** ($415,222.27), demonstrating strong brand loyalty among active buyers.

---

## Strategic Business Recommendations

Based on empirical data analysis and SQL insights, we recommend four targeted initiatives:

### 1. Customer Retention & Segment Conversion Strategy
- **Mid to High-Value Nudge**: Introduce tiered loyalty rewards (e.g., "Spend $150 more this quarter to unlock VIP 15% discount"). Since 559 customers are in the Mid segment, a targeted push can migrate 50+ customers into High-Value status.
- **Re-engage 11 Inactive Customers**: Execute an automated win-back email workflow offering a $15 first-purchase coupon to activate the zero-order profiles.
- **Convert One-Time Buyers**: Provide post-purchase cross-sell recommendations within 14 days of first order to reduce drop-off.

### 2. Supply Chain & Inventory Optimization
- **Urgent Purchase Orders**: Immediately reorder the **14 high-velocity understocked items** (`Product_93`, `Product_35`, `Product_85`, `Product_69`) to capture lost demand.
- **Clearance Sales for Overstocked Catalog**: Run bundled promo packages or markdown campaigns for the **92 severely overstocked products** (>5x stock-to-sales ratio) to free up warehouse space and cash flow.

### 3. Data Governance & Operational Controls
- **Input Validation Rules**: Implement database schema validation (e.g., `CHECK (Price BETWEEN 0.01 AND 1000.00)`) to prevent data entry errors like `Product_51`'s $9,312.00 typo.
- **Deduplication Constraints**: Enforce `UNIQUE` constraints on `TransactionID` to prevent duplicate transaction entries.

---

## Built By Jayesh
*Data Analyst*
[LinkedIn](https://www.linkedin.com/in/jayesh-s-5566b9220/) · [Portfolio](https://jayesh-analytics.github.io/)