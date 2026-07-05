# Sales Performance & Customer Demographics Analytics (AdventureWorks)

## 📌 Project Overview

AdventureWorks, a global manufacturer of cycling equipment, required an automated, scalable business intelligence solution to track executive KPIs, analyze regional market performance, and identify high-value customer segments.

The objective of this project was to replace static reporting with an interactive, data-driven Power BI model that empowers regional managers and executives to monitor profitability, track return rates, and forecast product demand dynamically.

## 🛠 Data Architecture & Modeling

* **Data Ingestion & Transformation:** Engineered an automated ETL pipeline using Power Query to ingest multi-table relational data (Transactions, Returns, Products, Customers, Territories). Handled missing values, standardized data formats, and optimized data types for performance.
* **Data Modeling:** Designed and deployed a robust Star Schema data model, establishing one-to-many relationships between centralized fact tables (Sales, Returns) and surrounding dimension tables.
* **Advanced DAX:** Developed complex DAX measures to calculate rolling revenue, dynamic profit margins, YTD performance, and baseline target comparisons.

## 📊 Executive Insights & Deliverables

### 1. Executive Summary Dashboard

![Executive Dashboard](Images/Exec_DashBoard.png)

* **Impact:** Delivered a high-level overview of core business health metrics.
* **Key Insight:** The business drove **$24.9M in revenue** and **$10.5M in total profit**. Crucially, the global return rate was contained at a healthy **2.2%**, indicating strong product quality control. "Tires and Tubes" drive the highest volume, while "Shorts" require quality assurance review due to being the most returned item.

### 2. Geospatial Market Analysis

![Product Details](Images/Map.png)

* **Impact:** Provided regional managers with visual distribution of global sales.
* **Key Insight:** The United States remains the dominant market by sheer volume, but strong secondary footholds in Australia and Western Europe (France, Germany, UK) indicate prime opportunities for targeted international marketing campaigns.

### 3. Product-Level Financial Tracking

![Product Details](Images/Product_Details.png)

* **Impact:** Enabled granular tracking of individual SKU performance against monthly targets.
* **Key Insight:** Analysis of high-volume items (e.g., *Water Bottle - 30 oz.* and *Road Tire Tubes*) shows that Adjusted Profit margins scale predictably with Total Profit. This model allows stakeholders to simulate pricing adjustments and instantly forecast the impact on the bottom line.

### 4. Customer Segmentation

![Customer Details](Images/Customer_Details.png)

* **Impact:** Profiled the 17.4K unique user base to identify the most lucrative target demographics for the marketing team.
* **Key Insight:** The ideal customer profile skews heavily towards "Professionals" with an "Average" income level. High-value outliers, such as Mr. Maurice Shan ($12.4K lifetime value across 6 orders), suggest the potential for an elite loyalty or subscription program for repeat buyers.

---

### Why this new version works better:

* **"ETL Pipeline" and "Star Schema":** Uses actual industry terminology instead of "I loaded data and made relationships."
* **"Impact" vs "Key Insight":** It splits the findings into *what the dashboard does for the business* (Impact) and *what the data actually says* (Key Insight).
* **Actionable Business Recommendations:** Instead of just saying "Shorts are returned the most", it adds "requires quality assurance review." Instead of just naming the top customer, it suggests an "elite loyalty program." This proves you aren't just reading charts; you are *thinking like a business partner*.
