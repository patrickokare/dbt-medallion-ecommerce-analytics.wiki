---

# 📖 GitHub Wiki Page (more detailed narrative)

```markdown
# Medallion Architecture in dbt + Databricks

This wiki explains the design and implementation details of the **dbt-medallion-ecommerce** project.

---

## 🔹 Medallion Architecture Overview
The Medallion Architecture organizes data pipelines into layered zones:
- **Bronze Layer** → Raw ingestion, minimal transformation
- **Silver Layer** → Clean, standardized, and conformed data
- **Gold Layer** → Aggregated and curated for analytics

---

## 🛠️ Layers & Models

### Bronze (Raw)
- **bronze_orders** → Raw order transactions
- **bronze_users** → Raw customer/user data
- **bronze_products** → Raw product catalog
- **bronze_reviews** → Raw customer reviews

### Silver (Cleaned & Conformed)
- **silver_orders** → Validated orders (dates parsed, null handling)
- **silver_products** → Cleaned product attributes
- **silver_users** → Conformed customer profiles

### Gold (Analytics & BI)
- **gold_sales_daily** → Daily sales fact table
- **gold_avg_rating_daily** → Daily product review averages

---

## 🔑 Business Value
- **Bronze** captures raw ecommerce events for traceability.  
- **Silver** ensures data quality (deduplication, type casting, null handling).  
- **Gold** powers BI dashboards for **sales KPIs** and **customer sentiment analysis**.

---

## 🧰 Tech Stack
- **dbt**: data transformations, testing, and lineage
- **Databricks SQL / Delta Lake**: compute + storage
- **GitHub**: version control & collaboration

---

## 📊 Analytics Examples
- **Daily Revenue**: `gold_sales_daily`
- **Top Products by Review Score**: `gold_avg_rating_daily`
- **User Activity Trends**: via `silver_users`

---

## 🚦 Next Steps
- Add **data quality tests** in `tests/` folder.  
- Add **dimension tables** (e.g., `dim_date`, `dim_product`) for richer analytics.  
- Extend Gold layer to include monthly sales rollups.

---

## ✍️ Author
Maintained by **[PATRICK OKARE]** as part of a data engineering portfolio project.