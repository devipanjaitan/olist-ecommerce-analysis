# 🛒 E-Commerce Consumer Behavior Analysis
### Olist Brazilian Marketplace — Exploratory Data Analysis

![Python](https://img.shields.io/badge/Python-3.13-blue?style=flat-square&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-2.0-150458?style=flat-square&logo=pandas)
![Matplotlib](https://img.shields.io/badge/Matplotlib-3.8-11557c?style=flat-square)
![Seaborn](https://img.shields.io/badge/Seaborn-0.13-4c72b0?style=flat-square)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square)

---

## 📌 Project Overview

This project analyzes **96,478 delivered orders** from Olist — Brazil's largest e-commerce marketplace — to uncover consumer behavior patterns and generate actionable business recommendations.

As a Data Analyst, I approached this dataset with three core business questions:

1. **How has revenue grown over time, and what drives seasonal peaks?**
2. **When and how do customers make purchasing decisions?**
3. **Which product categories and payment methods generate the most value?**

---

## 📊 Key Metrics

| Metric | Value |
|---|---|
| Total Delivered Orders | 96,478 |
| Total Revenue | R$19,881,945 |
| Average Order Value | R$171.81 |
| Average Review Score | 4.08 / 5.0 |
| Average Delivery Time | 12.0 days |
| Top Product Category | Bed, Bath & Table |
| Most Used Payment Method | Credit Card (75.3%) |

---

## 🔍 Key Findings & Visualizations

### 1. Revenue grew 8× in 14 months with a clear seasonal pattern

![Monthly Revenue](images/01_monthly_revenue.png)

Revenue scaled from ~R$20K in September 2016 to a peak of **R$1.55M in November 2017**, aligned with Brazil's Black Friday. Post-peak revenue stabilized at R$1.2M–R$1.5M, indicating healthy platform maturity rather than decline.

---

### 2. Customers shop on weekdays, not weekends

![Order Heatmap](images/02_order_heatmap.png)

Order volume peaks on **Monday–Friday between 10 AM–2 PM and 8–10 PM**. Weekend orders are significantly lower, suggesting the platform's core users are working professionals who browse during lunch breaks and after office hours. This is counterintuitive but data-backed — weekend campaign-heavy strategies are likely misaligned with actual customer behavior.

---

### 3. Home & lifestyle dominates revenue — not electronics

![Top Categories](images/03_top_categories.png)

**Bed, Bath & Table (R$1.72M)** leads all categories, narrowly beating Health & Beauty (R$1.63M) and Computers & Accessories (R$1.56M). The top 3 revenue categories are all home & lifestyle products — a counterintuitive finding that should directly inform marketing budget allocation away from the assumed electronics focus.

---

### 4. Credit card dominates, but boleto users spend equally

![Payment Analysis](images/04_payment_analysis.png)

**75.3%** of transactions use credit card. However, boleto (Brazil's bank slip) users have a nearly identical average order value (R$176 vs R$179 for credit card), proving boleto users are not lower-value customers — they simply prefer an alternative payment method. Vouchers average only R$65, indicating they drive low-ticket impulse purchases.

---

### 5. Slow delivery is the #1 driver of bad reviews

![Delivery vs Review](images/05_delivery_vs_review.png)

Orders rated **1-star took 18.2 days** to arrive vs **10.1 days for 5-star orders** — an **80% difference**. Every additional day of delivery delay statistically predicts a lower review score. This is the single most actionable finding: faster logistics = better reviews = more platform trust = more revenue.

---

### 6. Strong satisfaction base with a critical 1-star segment

![Review Distribution](images/06_review_distribution.png)

**57.5%** of customers give a perfect 5-star rating and **76.8%** give 4 or 5 stars — indicating overall healthy satisfaction. However, **1-star reviews at 11.4%** represent a disproportionately large dissatisfied segment. Combined with finding #5, this is directly addressable through logistics improvement alone.

---

## 💡 Business Recommendations

### ✅ Recommendation 1: Target Peak Purchase Windows for Campaigns
Schedule email marketing, push notifications, and flash sales between **10 AM–2 PM and 8–10 PM on weekdays**.
> **Estimated impact:** 10–15% lift in conversion from existing traffic at zero additional acquisition cost.

### ✅ Recommendation 2: Implement a Logistics SLA to Protect Platform Rating
Flag orders projected to exceed 14 days and trigger proactive customer communication (delay alert + compensatory voucher). Audit and penalize sellers with consistent delivery times above 20 days.
> **Estimated impact:** 20–30% reduction in 1–2 star reviews, improving platform rating from 4.08 toward 4.3+.

### ✅ Recommendation 3: Double Down on Home & Lifestyle Categories
Increase seller recruitment and ad spend for Bed, Bath & Table and Health & Beauty. Introduce curated seasonal "Home Collections" during Q4 to capitalize on the November Black Friday spike.
> **Estimated impact:** 15–20% revenue growth in top categories within 2 quarters of focused investment.

---

## 📂 Project Structure

```
olist-ecommerce-analysis/
├── README.md
├── analysis.ipynb              ← Main analysis notebook
├── data/                       ← Raw CSV files (not tracked by Git)
│   ├── olist_orders_dataset.csv
│   ├── olist_order_items_dataset.csv
│   ├── olist_products_dataset.csv
│   ├── olist_customers_dataset.csv
│   ├── olist_order_payments_dataset.csv
│   ├── olist_order_reviews_dataset.csv
│   ├── olist_sellers_dataset.csv
│   ├── olist_geolocation_dataset.csv
│   └── product_category_name_translation.csv
└── images/
    ├── 01_monthly_revenue.png
    ├── 02_order_heatmap.png
    ├── 03_top_categories.png
    ├── 04_payment_analysis.png
    ├── 05_delivery_vs_review.png
    └── 06_review_distribution.png
```

---

## ⚙️ How to Run

```bash
# 1. Clone this repository
git clone https://github.com/[your-username]/olist-ecommerce-analysis.git
cd olist-ecommerce-analysis

# 2. Create virtual environment
python -m venv .venv
source .venv/bin/activate        # Mac/Linux
.venv\Scripts\activate           # Windows

# 3. Install dependencies
pip install pandas numpy matplotlib seaborn jupyter ipykernel

# 4. Download dataset from Kaggle
# https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce
# Place all CSV files inside the /data folder

# 5. Run the notebook
# Open analysis.ipynb in VS Code or Jupyter
```

---

## 📚 Dataset

- **Source:** [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) via Kaggle
- **Period:** September 2016 – August 2018
- **Size:** 100,000 orders across 9 relational CSV files
- **License:** CC BY-NC-SA 4.0

---

## 👤 Author

**[Nama Kamu]**
- 📧 [email kamu]
- 💼 [LinkedIn URL]
- 🐙 [GitHub URL]

---

*This project is part of my data analyst portfolio. Feel free to reach out if you have any questions or feedback!*
