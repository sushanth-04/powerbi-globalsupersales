# 📊 Power BI Capstone — GlobalSuper Sales Dashboard

![PowerBI](https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Measures%20%26%20KPIs-yellow)
![DataModeling](https://img.shields.io/badge/Data%20Modeling-Star%20Schema-blue)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

> Power BI capstone dashboard on GlobalSuper Sales data — star schema modeling, DAX measures, KPI visuals & executive-ready reporting.

---

## 📌 Project Overview

This capstone project transforms raw **GlobalSuper Sales** data into a fully interactive Power BI dashboard. It includes star schema data modeling, custom DAX measures for key business metrics, and a clean executive-ready layout designed for business stakeholders.

Built as a **Capstone Project under the Data Science Certification at [Innomatics Research Labs](https://www.innomatics.in/)**, Hyderabad.

---

## 🎯 Objectives

- Model raw sales data into a clean star schema for analysis
- Build calculated DAX measures for business KPIs
- Design an intuitive, executive-ready dashboard layout
- Enable drill-down insights across time, region, product & customer segments
- Bridge the gap between raw data and real business decision-making

---

## 📂 Dataset Information

| Attribute | Details |
|---|---|
| Source | GlobalSuper Sales Dataset |
| Domain | Retail / E-Commerce |
| Scope | Multi-region, multi-category sales data |

**Key Tables:**
- `Orders` — Fact table with sales transactions
- `Customers` — Customer dimension
- `Regions` — Geography dimension
- `Date` — Calendar/time dimension

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Power BI Desktop | Dashboard development |
| Power Query (M) | Data transformation & cleaning |
| DAX | Calculated measures & KPIs |
| Star Schema Modeling | Data model design |

---

## 🗄️ Data Model — Star Schema

```
         DimDate
            │
DimCustomer ─── FactOrders
            │
         DimRegion
```

All dimension tables connect to the central `FactOrders` table via one-to-many relationships — enabling clean, efficient slicing across all visuals.

---

## 📐 DAX Measures Built

```dax
-- Total Revenue
Total Revenue = SUM(Orders[Sales])

-- Total Profit
Total Profit = SUM(Orders[Profit])

-- Profit Margin %
Profit Margin % = DIVIDE([Total Profit], [Total Revenue], 0)

-- Year-over-Year Growth
YoY Growth % = 
DIVIDE(
    [Total Revenue] - CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(Date[Date])),
    CALCULATE([Total Revenue], SAMEPERIODLASTYEAR(Date[Date])),
    0
)

-- Average Order Value
Avg Order Value = DIVIDE([Total Revenue], DISTINCTCOUNT(Orders[Order ID]), 0)
```

---

## 📊 Dashboard Pages

| Page | Content |
|---|---|
| 📈 Executive Summary | Revenue, Profit, Orders KPI cards + trend lines |
| 🗺️ Regional Analysis | Sales breakdown by region & country (map visual) |
| 📦 Product Performance | Top/bottom products by revenue & margin |
| 👥 Customer Segments | Segment-wise profitability & order frequency |
| 📅 Time Intelligence | MoM, QoQ, YoY growth trends |

---

## 🔍 Key Insights

- **Technology** category drives the highest revenue but not the highest margin
- **West region** consistently outperforms other regions in total sales
- **Corporate segment** has higher average order value than Consumer segment
- Q4 shows a strong seasonal spike — driven by holiday demand
- Several **high-revenue products** have negative profit margins — flagged for review

---

## 📁 Repository Structure

```
powerbi-globalsupersales/
│
├── data/
│   └── globalsupersales.xlsx       # Source dataset
│
├── dashboard/
│   └── GlobalSuperSales.pbix       # Power BI report file
│
├── presentation/
│   └── GlobalSuperstore_Dashboard.pptx   # Dashboard page previews
│   └── GlobalSuperstore_Report.docx    # Report document
│
└── README.md
```

---

## ▶️ How to View the Dashboard

1. Download and install **[Power BI Desktop](https://powerbi.microsoft.com/desktop/)** (free)
2. Clone this repository:
   ```bash
   git clone https://github.com/bvssushanth/powerbi-globalsupersales.git
   ```
3. Open `dashboard/GlobalSuperSales.pbix` in Power BI Desktop
4. Explore the interactive dashboard pages

---

## 🙏 Acknowledgements

This project was completed as a **Capstone Project** under the **Data Science Certification Program** at **[Innomatics Research Labs](https://www.innomatics.in/)**, Hyderabad. Grateful to the mentors for building a curriculum that bridges Python-based analytics with real-world BI tooling.

---

## 🙋 About Me

**Venkata Sai Sushanth Bongarala**
Graduated in B.Tech — Computer Science (AI & ML)
📍 Hyderabad, India

**Vishal Manda**
Graduated in MBA - HRM
📍 Karimnagar, India


[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?logo=linkedin)](https://linkedin.com/in/bvssushanth)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?logo=github)](https://github.com/sushanth-04)
