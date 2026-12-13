<div align="center">

# 🛒 Brazilian E-Commerce Performance Analysis (Olist)

### From raw marketplace data to business decisions with SQL and Power BI

<img width="1290" height="721" alt="Screenshot 2026-12-13 104954" src="https://github.com/user-attachments/assets/7720fe7d-a4d0-4780-8200-ab7a8282482d" />

<img width="1291" height="723" alt="Screenshot 2026-12-13 105013" src="https://github.com/user-attachments/assets/7dc41c42-76d4-4d9c-a788-a8120cb394d7" />



[Overview](#-overview) • [Dashboard](#-dashboard) • [Insights](#-key-insights) • [SQL](#-sql-analysis) • [Run It](#-how-to-run)

</div>

---

## 📌 Overview

Olist is a Brazilian e-commerce marketplace that connects sellers with customers. This project examines **99,441 orders** to answer four questions:

- 💰 Where do sales come from?
- 🔁 Do customers come back?
- 🚚 Where are deliveries running late?
- ⭐ What do review scores say about the customer experience?

## 📊 At a Glance

| 🧾 Orders | 💵 Product Sales | 👥 Unique Customers | 🛍️ Avg. Order Value |
|:---:|:---:|:---:|:---:|
| **99,441** | **R$ 13.59M** | **96,096** | **R$ 137.75** |

| 🔁 Repeat Customers | 🚚 Avg. Delivery | ⏰ Late Deliveries | 🏪 Sellers with Delivered Orders |
|:---:|:---:|:---:|:---:|
| **3.12%** | **~12.5 days** | **8.11%** | **2,970** |

**Filters:** Year · Customer State · Product Category · Payment Type

## 💡 Key Insights

| Area | Finding | Suggested Action |
|---|---|---|
| Retention | Only 2,997 customers (3.12%) ordered more than once | Test follow-up offers after the first purchase |
| Geography | SP, RJ and MG account for about two-thirds of orders | Protect service levels in these states |
| Categories | The top 5 categories bring about 40% of product sales | Prioritize their stock and marketing |
| Delivery | AL (23.93%) and MA (19.67%) are far above the 8.11% average | Review carriers and delivery estimates there |
| Payments | Credit card is about 75% of orders by payment type, boleto about 19% | Keep both checkout options reliable |
| Reviews | Delivered orders average 4.16, other statuses 2.50 or lower | Follow up on orders that stall |

🏆 **Top category:** Health & Beauty, with R$ 1.26M in product sales.

## 🧭 Workflow

```mermaid
flowchart LR
    A[Olist CSV files] --> B[PostgreSQL tables]
    B --> C[Data validation]
    C --> D[Business analysis in SQL]
    A --> E[Power BI dashboard]
    D --> F[Insights and actions]

## 🧮 SQL Analysis

The [SQL script](sql/olist_analysis.sql) covers:

| Section | What it answers |
|---|---|
| Data validation | Row counts, unique keys, multiple payments and reviews |
| Executive KPIs | Sales, AOV, order status, customers, sellers |
| Sales and revenue | Monthly trend, categories, states |
| Customers | Repeat buyers, top customers, concentration |
| Products and sellers | Items sold, top sellers, average prices |
| Delivery and reviews | Delivery time, late rate, review scores |

**Techniques:** joins, CTEs, subqueries, `FILTER`, `HAVING`, `DATE_TRUNC`, `EXTRACT`

<details>
<summary><b>Sample query: late delivery rate by state</b></summary>

```sql
SELECT c.customer_state,
       COUNT(*) AS delivered_orders,
       ROUND(COUNT(*) FILTER (
             WHERE o.order_delivered_customer_date > o.order_estimated_delivery_date
       ) * 100.0 / COUNT(*), 2) AS late_delivery_rate
FROM customers c
JOIN orders o USING (customer_id)
WHERE o.order_status = 'delivered'
GROUP BY c.customer_state
HAVING COUNT(*) >= 500
ORDER BY late_delivery_rate DESC;
```
</details>

## 📁 Repository Structure

```
├── images/                 # Dashboard screenshots
├── sql/
│   └── olist_analysis.sql  # Schema and analysis queries
├── dashboard/              # Power BI (.pbix) file
└── README.md
```

## 🚀 How to Run

1. Download the [Olist dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) from Kaggle.
2. Run the `CREATE` statements in `sql/olist_analysis.sql` in PostgreSQL.
3. Import each CSV into its matching table.
4. Run the analysis queries.
5. Open the `.pbix` file in `dashboard/` with Power BI Desktop.

## 📝 Notes

- Monetary values are in Brazilian reais (BRL). Product sales exclude freight.
- The first and last months are incomplete, so the trend's final drop is not a real decline.

## 👤 Author

**Syed Auliya Mohiddin**, aspiring Data Analyst

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github)](https://github.com/Syed-Auliya)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square)](https://linkedin.com/in/syed-auliya)

⭐ *If you found this project useful, consider giving it a star.*
