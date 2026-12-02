# E-Commerce Revenue, Delivery Performance & Customer Retention Analysis

## Business Problem
An end-to-end commercial analytics case study on **99,441 real e-commerce orders** (Brazilian E-Commerce Public Dataset by Olist, 2016–2018) across 9 relational tables. The analysis investigates three core business challenges:
1. **Revenue & Growth Drivers:** Identifying top product categories, seasonality, and payment mix.
2. **Delivery Delays & Root Cause:** Quantifying how late deliveries impact customer ratings and separating carrier delays from seller dispatch delays.
3. **Customer Retention & Leakage:** Diagnosing low repeat purchase rates via RFM segmentation, cohort retention analysis, and order cancellation leakage.

## Tech Stack
* **Database & SQL:** MySQL (Complex Joins, CTEs, Window Functions, Root-Cause Auditing)
* **Python:** Pandas, SQLAlchemy, PyMySQL, Matplotlib, Seaborn (ETL Pipeline, RFM Segmentation, Cohort Retention Matrix)
* **BI & Visualization:** Power BI Desktop (Power Query Cleaning, Star Schema Modeling, DAX Measures, 3-Page Interactive Executive Dashboard)

## Key Insights
* **Revenue Overview:** Realized **$15.42M** across **96,477 delivered orders** (**93,357 unique customers**, AOV **$159.85**), led by `Health & Beauty` ($1.23M) and `Watches & Gifts` ($1.17M), with **78.5%** of payments via Credit Card.
* **Severe Delivery Impact:** **8.11% (7,826)** of delivered orders arrived late (averaging **8.87 days** past ETA), causing average customer review scores to plummet from **4.29 (On-Time)** to **2.57 (Late)**.
* **Logistics Root Cause:** **72.81% (5,697)** of late deliveries were caused by **Carrier/Logistics Transit Delays**, compared to **27.19% (2,128)** by **Seller Dispatch Delays**. **Rio de Janeiro (RJ)** is the highest-priority bottleneck (**12,350 orders, 13.47% late**).
* **Retention & Churn Crisis:** Only **3.00% (2,801)** of customers made a repeat purchase, and Month-1 cohort retention remains below **1%** (0.18%–0.72%) across all cohorts.
* **Revenue Leakage:** **1,234 canceled/unavailable orders** resulted in **$269.7K** in direct revenue loss ($143.3K canceled, $126.5K unavailable).

## Dashboard Previews
### 1. Executive Revenue Overview
![Executive Overview](images/01_executive_overview.png)

### 2. Operations & Delivery Performance
![Delivery Operations](images/02_delivery_operations.png)

### 3. Customer Retention & RFM Segmentation
![Customer Retention](images/03_customer_retention__rfm.png)

### 4. Monthly Cohort Retention Heatmap (Python)
![Cohort Retention](images/04_cohort_retention_heatmap.png)

## Strategic Business Recommendations
1. **Fix Regional 3PL Logistics:** Onboard alternate courier partners in high-delay/high-volume states (**RJ, BA, MA**) and enforce seller dispatch SLAs to cut the 8.11% late delivery rate.
2. **Launch Targeted RFM Campaigns:** Deploy 15–45 day post-purchase incentives for **14,446 Recent High-Spenders ($4.36M)** and automated win-back campaigns for **6,949 At-Risk High-Value customers ($2.15M)**—recovering even 10% of at-risk users yields **~$215K**.
3. **Eliminate Stockout Leakage:** Implement real-time seller inventory sync to prevent the **$126.5K** lost to unavailable orders.
