# DEPI_R5-Store_Sales_Dataset_Analysis

# 🛒 Carrefour Egypt — Store Sales & Logistics Dataset Analysis (2013–2023)

![Project Roadmap](Roadmap%20Infographic%20.jpeg)

---

## 📌 Project Overview
This end-to-end data analytics capstone project transforms **10+ years of Carrefour Egypt retail e-commerce and delivery data (2013–2023)** into an executive decision-support system. Covering data preparation, Star Schema modeling, exploratory data analysis (EDA), machine learning sales forecasting, and interactive Business Intelligence dashboards, the project uncovers actionable insights to optimize inventory, logistics SLA performance, pricing margins, and customer retention.

---

## 🎯 Objectives
- **Resolve Data & Visibility Gaps:** Clean, validate, and enrich 10 years of historical records to eliminate missing data issues and move beyond short-term aggregated views.
- **Analyze Business Performance:** Answer 25 core business questions across revenue trends, profitability, regional/category concentration, carrier SLA bottlenecks, return drivers, and customer segmentation.
- **Forecast Future Demand:** Build statistical and machine learning models to detect seasonality and forecast future sales trends, helping mitigate stockout and inventory risks.
- **Enable Executive Decision-Making:** Deliver an interactive **Tableau** dashboard and a comprehensive final report for stakeholders.

---

## 📊 Dataset
- **Timeframe:** January 2013 – September 2023 (10+ years)
- **Volume & Scope:**
  - **118,123** Total Orders
  - **516** Repeat Customers across **6** Egyptian Cities
  - **187** Products across **4** Categories
  - **5** Shipping Carriers (Express & Standard modes)
- **Format:** Structured into 5 relational CSV tables ready for SQL, Python, and BI integration.

---

## 🗄️ Data Modeling
The dataset is modeled using a **Star Schema** architecture designed for high-performance analytical querying, with one central Fact table connected to four Dimension tables:

| Table Name | Type | Rows | Columns | Key Details |
| :--- | :--- | :---: | :---: | :--- |
| **`Fact_Orders`** | Fact | 118,123 | 32 | Financials (`value`, `expenses`, `profit`, `net_gross_profit`), order lifecycle dates, SLA delays, channels, ratings & returns |
| **`Dim_Customer`** | Dimension | 516 | 9 | Demographics (`gender`, `age_group`), `city`, `region`, `customer_segment` (RFM) & tenure |
| **`Dim_Product`** | Dimension | 187 | 6 | `product_name`, `category`, `price_tier`, `weight_kg` & `is_perishable` |
| **`Dim_Shipping`** | Dimension | 8,002 | 6 | `carrier_name`, `shipping_mode`, `sla_days`, `shipping_cost` & cost tiers |
| **`Dim_Date`** | Dimension | 3,956 | 12 | Full calendar (`year`, `quarter`, `month`, `season`, `day_name` & Egypt weekends) |

---

## 🛠️ Tools & Technology Stack
- **Data Cleaning & Enrichment:** Python (`Pandas`, `NumPy`), Microsoft Excel
- **Exploratory Data Analysis (EDA):** SQL, Python (`Matplotlib`)
- **Machine Learning & Forecasting:** Python (`Scikit-learn`)
- **Data Visualization & BI:** Tableau
- **Version Control & Collaboration:** Git & GitHub

---

## 👥 Team Members
- **Amr Khaled** – Project lead, Data Cleaning & Data Modeling
- **Ali Farag** – Data Cleaning, Feature Enrichment & Data Modeling
- **Mariam Esam** – Exploratory Data Analysis (EDA) & Business Question Answering (SQL & Python)
- **Hassan Hammad** – Sales Trend & Demand Forecasting (ML)
- **Heba Mohamed** – Data Visualization (Tableau Dashboard) & Final Reporting
