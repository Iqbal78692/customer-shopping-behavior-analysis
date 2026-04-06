# customer-shopping-behavior-analysis
Customer behavior analysis using Python, SQL, and Power BI with interactive dashboard and business insights from 3,900+ transactions
# 📊 Customer Shopping Behavior Analytics & BI Dashboard

## 🧠 Executive Summary

This project delivers an end-to-end customer analytics solution using Python, SQL, and Power BI to uncover behavioral patterns across 3,900+ transactions.

The analysis identifies key drivers of customer spending, segmentation, and product performance, enabling businesses to optimize marketing strategies, improve retention, and increase revenue.

---

## 🎯 Business Context & Problem

A retail company is experiencing changing customer purchasing behavior across demographics, categories, and sales channels.

### Key Business Questions:

* What drives customer purchase decisions?
* Which customers contribute the most revenue?
* How do discounts, subscriptions, and shipping affect spending?
* How can the business improve retention and profitability?

---

## 📊 Data Overview

* 📦 Dataset Size: 3,900 transactions
* 📑 Features: 18 columns
* 🧩 Data Types:

  * Customer Demographics (Age, Gender, Location)
  * Transaction Data (Category, Purchase Amount, Season)
  * Behavioral Signals (Discount, Subscription, Reviews, Shipping)

### ⚙ Data Challenges:

* Missing values in review ratings → handled using median imputation
* Redundant features removed (promo_code_used)
* Multi-dimensional behavioral features engineered

---

## ⚙️ Analytical Approach

### 🔹 1. Data Processing (Python)

* Data cleaning and validation
* Missing value treatment
* Feature engineering:

  * Age segmentation (Young, Adult, Senior)
  * Purchase frequency metrics
* Data transformation for SQL integration

---

### 🔹 2. SQL-Based Business Analysis

Designed and executed analytical queries to simulate real-world business intelligence use cases:

* Revenue distribution by gender
* Identification of high-value discount users
* Top-performing products based on ratings
* Customer segmentation (New / Returning / Loyal)
* Subscription impact on revenue and spending
* Revenue contribution across age groups

---

### 🔹 3. Business Intelligence Dashboard (Power BI)

Developed an interactive dashboard enabling stakeholders to:

* Monitor KPIs (customers, revenue, ratings)
* Analyze category-level performance
* Evaluate customer segments
* Perform dynamic filtering by demographics and behavior

---

## 📊 Dashboard Preview

![Customer Behavior Dashboard](<img width="883" height="479" alt="image" src="https://github.com/user-attachments/assets/5288a91e-2f82-4fe9-b639-95108e8b2c15" />
)

---

## 📈 Key Insights (Deep Analysis)

### 👥 Customer Segmentation

* Majority customers are **new users**, indicating acquisition-driven business
* **Loyal customers are fewer but contribute disproportionately higher value**

---

### 💰 Revenue Drivers

* Average purchase value: ~$59.76
* Revenue is strongly influenced by **product category and customer segment**

---

### 🎯 Discount Behavior

* Identified a segment of **high-spending discount users**
* Insight: Discounts do not always reduce profitability → can drive volume + revenue

---

### 🚚 Shipping Impact

* **Express shipping users spend ~12% more**
* Indicates willingness to pay for convenience

---

### 👕 Product Performance

* Clothing dominates revenue contribution
* Top-rated products strongly correlate with higher purchase frequency

---

### 🔁 Subscription Analysis

* Subscribers show **higher average spend and repeat purchases**
* Opportunity to scale subscription-based revenue

---

## 💡 Strategic Recommendations

### 📌 Revenue Growth

* Focus marketing on high-value segments
* Upsell premium products to loyal customers

### 📌 Customer Retention

* Introduce loyalty programs targeting returning customers
* Incentivize subscription upgrades

### 📌 Pricing & Discounts

* Optimize discount strategies for high-value customers
* Avoid blanket discounting → use targeted promotions

### 📌 Operations

* Promote express shipping for premium users
* Align inventory with top-performing categories

---

## 🧱 Project Architecture

```
Python (EDA & Cleaning)
        ↓
SQL (Business Analysis)
        ↓
Power BI (Dashboard & Insights)
```

---

## 📂 Repository Contents

* 📓 Jupyter Notebook (EDA)
* 🗄 SQL Query File
* 📊 Power BI Dashboard
* 📁 Dataset
* 📑 Business Report & Presentation

---

## 👨‍💻 Author

**Iqbal Husain**
MSc Economics & Management | Data Analyst
📊 Skilled in Python | SQL | Power BI | Business Analytics

---

## 🏁 Conclusion

This project demonstrates the ability to transform raw transactional data into actionable business insights through structured analytics and visualization.

It reflects strong capabilities in:

* Data analysis
* Business understanding
* Dashboard storytelling
* Decision-driven insights

---
