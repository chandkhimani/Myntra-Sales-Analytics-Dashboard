 
<div align="center">

<img width="122" height="87" alt="myntra_transparent6690496166874917" src="https://github.com/user-attachments/assets/62bf36c8-ac1d-4729-80d6-f982cfa0575d" />


# ✦ MYNTRA SALES & PRODUCT ANALYTICS ✦

### NEXT-GEN E-COMMERCE BUSINESS INTELLIGENCE

**An Interactive Power BI Dashboard | Data Analytics Project**

<br>

![Power BI](https://img.shields.io/badge/POWER%20BI-ADVANCED-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-ANALYTICS-0078D4?style=for-the-badge&logo=microsoft)
![Data Analytics](https://img.shields.io/badge/DATA-ANALYTICS-70071B?style=for-the-badge)
![E-Commerce](https://img.shields.io/badge/DOMAIN-E--COMMERCE-FC5A0A?style=for-the-badge)

<br>

**180K+ ORDERS** &nbsp; ◆ &nbsp; **2,500 PRODUCTS** &nbsp; ◆ &nbsp; **₹118.90 CR REVENUE**

<br>

*“Data is more than numbers. It is the story behind every decision.”*

</div>

---

# ◈ 01 — PROJECT INTRODUCTION

## 📌 Overview

The **Myntra Sales & Product Analytics Dashboard** is an interactive Business Intelligence project developed using Microsoft Power BI.

The project transforms large-scale e-commerce order and product datasets into meaningful visual insights. It provides a consolidated view of sales performance, revenue distribution, brand performance, category trends, city-tier analysis, and product inventory.

The dashboard is designed to make complex business data easier to understand through interactive visualizations, KPI cards, analytical measures, and dynamic filters.

### 🎯 Project Vision

To transform raw e-commerce data into actionable business intelligence through data preparation, analytical modeling, DAX calculations, and professional dashboard development.

---

# ◈ 02 — PROJECT AT A GLANCE

<div align="center">

| PROJECT METRIC | VALUE |
|:---:|:---:|
| 🛒 Total Orders | **180,000** |
| 📦 Total Products | **2,500** |
| 💰 Total Revenue | **₹118.90 Crore** |
| 📅 Data Coverage | **2023–2025** |
| 📊 Report Pages | **02** |
| 🗂️ Model Components | **05** |
| 📁 CSV Datasets | **06** |

</div>

### 📅 Data Coverage

**Start Date:** 01 January 2023

**End Date:** 04 December 2025

---

# ◈ 03 — BUSINESS PROBLEM & OBJECTIVES

## 🎯 Problem Statement

E-commerce platforms generate large volumes of transactional and product data. However, raw data alone does not provide an immediate understanding of business performance.

The challenge is to organize this information into an interactive analytical solution that helps users understand sales performance, revenue contribution, product distribution, and inventory patterns.

### Project Objectives

- Monitor total orders and overall revenue.
- Analyze brand-wise and category-wise performance.
- Understand sales distribution across city tiers.
- Track monthly revenue and quantity trends.
- Analyze product-level sales performance.
- Understand order-status distribution.
- Examine size-wise inventory.
- Develop an interactive and user-friendly Power BI report.

---

# ◈ 04 — DASHBOARD SHOWCASE

## 🛍️ PART A — SALES OVERVIEW

<div align="center">

### PAGE 01 — SALES PERFORMANCE

<img width="521" height="297" alt="PG-1" src="https://github.com/user-attachments/assets/0f352708-d5ea-4b4b-8daf-1292f75a0549" />


*An analytical overview of e-commerce sales performance.*

</div>

### 📊 What This Page Delivers

The Sales Overview page provides a high-level understanding of business performance.

| VISUALIZATION | CHART TYPE | ANALYTICAL PURPOSE |
|---|---|---|
| Total Orders | KPI Card | Tracks overall order volume |
| Total Revenue | KPI Card | Measures revenue performance |
| Orders by Brand | Bar Chart | Compares brand performance |
| Orders by Category | Column Chart | Analyzes category demand |
| Orders by City Tier | Donut Chart | Shows geographical distribution |
| Revenue Trend | Area Chart | Tracks monthly revenue |
| Quantity Trend | Area Chart | Analyzes quantity over time |

### 🎛️ Interactive Slicers

The page includes three interactive filters:

- **City Tier:** Filter data by city classification.
- **Category:** Explore individual product categories.
- **Brand:** Analyze selected brand performance.

These slicers allow users to explore different perspectives of the same dataset.

---

## 📦 PART B — PRODUCT ANALYSIS

<div align="center">

### PAGE 02 — PRODUCT INTELLIGENCE

<img width="580" height="329" alt="PG-2" src="https://github.com/user-attachments/assets/f7ec1c9f-9d52-4b24-b552-e5aad810d193" />

*Product-level analysis, inventory insights, and revenue distribution.*

</div>

### 🔍 What This Page Delivers

The Product Analysis page focuses on understanding product performance, revenue contribution, and inventory distribution.

| VISUALIZATION | CHART TYPE | ANALYTICAL PURPOSE |
|---|---|---|
| Total Products | KPI Card | Displays product count |
| City Tier Revenue | Column Chart | Compares revenue across city tiers |
| Brand Revenue | Bar Chart | Analyzes brand contribution |
| Size-wise Inventory | Column Chart | Displays inventory by size |
| Order Status | Donut Chart | Shows order-status distribution |
| Category Distribution | Donut Chart | Compares category contribution |
| Product Details | Data Table | Displays product-level metrics |

---

# ◈ 05 — DATASET ARCHITECTURE

## 🗂️ Dataset Information

This project uses six CSV datasets to support sales and product analysis.

| DATASET FILE | DESCRIPTION |
|---|---|
| `myntra_festive_orders.csv` | Festive season order data |
| `myntra_orders_master.csv` | Main transactional orders dataset |
| `myntra_product_catalog.csv` | Product catalog information |
| `myntra_summer_orders.csv` | Summer season order data |
| `myntra_web_catalog.csv` | Web product catalog |
| `myntra_winter_orders.csv` | Winter season order data |

### 🧠 Data Model Architecture

The Power BI model contains five major components:

| MODEL COMPONENT | ROLE |
|---|---|
| `myntra_orders_master` | Main orders fact table |
| `DimDate` | Date dimension for time-based analysis |
| `Brand_Group` | Brand grouping and classification |
| `Inventory_Unpivot` | Size-wise inventory analysis |
| `MeasuresTable` | Centralized DAX measures |

---

# ◈ 06 — PROJECT WORKFLOW

## 🔄 End-to-End Analytics Pipeline

```text
          RAW E-COMMERCE DATA
                   |
                   ▼
        ┌─────────────────────┐
        │   DATA COLLECTION   │
        │      CSV Files      │
        └──────────┬──────────┘
                   |
                   ▼
        ┌─────────────────────┐
        │    DATA CLEANING    │
        │     Power Query     │
        └──────────┬──────────┘
                   |
                   ▼
        ┌─────────────────────┐
        │    DATA MODELING    │
        │  Tables & Relations │
        └──────────┬──────────┘
                   |
                   ▼
        ┌─────────────────────┐
        │   DAX CALCULATIONS  │
        │   KPIs & Measures   │
        └──────────┬──────────┘
                   |
            ┌──────┴──────┐
            ▼             ▼
      ┌──────────┐  ┌──────────────┐
      │  SALES   │  │   PRODUCT    │
      │ OVERVIEW │  │   ANALYSIS   │
      └────┬─────┘  └──────┬───────┘
           |               |
           └──────┬────────┘
                  ▼
        ┌─────────────────────┐
        │ INTERACTIVE REPORT  │
        │ FILTERS & VISUALS   │
        └──────────┬──────────┘
                   |
                   ▼
          BUSINESS INSIGHTS
```

---

# ◈ 07 — TECHNOLOGY STACK

| TECHNOLOGY | APPLICATION |
|---|---|
| Microsoft Power BI Desktop | Dashboard development |
| Power Query | Data transformation and cleaning |
| DAX | Measures and analytical calculations |
| CSV | Dataset format |
| Data Modeling | Analytical data organization |
| GitHub | Project hosting and documentation |

### ⚡ Core Power BI Concepts

- Data transformation
- Data relationships
- Date hierarchy
- DAX measures
- KPI development
- Interactive slicers
- Data visualization
- Dashboard navigation

---

# ◈ 08 — ANALYTICAL CAPABILITIES

## 📈 Business Intelligence Insights

The dashboard supports the following analytical perspectives:

**01 — Sales Performance**

Understand order volume and revenue through headline KPIs.

**02 — Brand Intelligence**

Compare brand-level order and revenue contribution.

**03 — Category Analysis**

Understand category-wise order distribution.

**04 — Geographical Analysis**

Explore sales and revenue across city tiers.

**05 — Time-Series Analysis**

Observe revenue and quantity trends across dates.

**06 — Inventory Intelligence**

Understand the distribution of inventory across product sizes.

**07 — Product-Level Reporting**

Review individual product details alongside order and revenue metrics.

*Note: These are analytical capabilities provided by the dashboard; individual business conclusions should be drawn by interacting with the report filters and visuals.*

---

# ◈ 09 — KEY PROJECT FEATURES

| FEATURE | DESCRIPTION |
|---|---|
| Interactive Dashboard | Two connected analytical report pages |
| KPI Monitoring | Orders, revenue and product metrics |
| Dynamic Filtering | City Tier, Category and Brand |
| Brand Analytics | Brand-level comparisons |
| Category Analytics | Category distribution |
| Revenue Trends | Monthly revenue analysis |
| Inventory Analysis | Size-wise inventory visualization |
| Product Details | Product-level reporting |
| Page Navigation | Easy switching between report pages |

---

# ◈ 10 — PROJECT STRUCTURE

```text
Myntra_Sales_Dashboard/
│
├── assets/
│   ├── 01_bar_chart.png
│   ├── 02_cube.png
│   ├── 03_filter.png
│   ├── 04_circle_chart.png
│   ├── 08_calendar.png
│   ├── 09_cube_circle.png
│   ├── 10_cart_circle.png
│   ├── 11_rupee_circle.png
│   ├── myntra_transparent.png
│   ├── page 1.png
│   └── page 2.png
│
├── dataset/
│   ├── myntra_festive_orders.csv
│   ├── myntra_orders_master.csv
│   ├── myntra_product_catalog.csv
│   ├── myntra_summer_orders.csv
│   ├── myntra_web_catalog.csv
│   └── myntra_winter_orders.csv
│
├── Myntra_dashboard.pbix
│
└── README.md
```

*Make sure your actual image filenames match the names used in this documentation.*

---

# ◈ 11 — HOW TO RUN THE PROJECT

## 🚀 Getting Started

**Step 01 — Clone the Repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**Step 02 — Open the Project Folder**

```bash
cd Myntra_Sales_Dashboard
```

**Step 03 — Open Power BI File**

Open:

```text
Myntra_dashboard.pbix
```

**Step 04 — Configure Dataset Paths**

If Power BI asks for the source files, update the paths to the CSV files inside the `dataset` folder.

**Step 05 — Refresh the Data**

Use Power BI Desktop's Refresh option if required.

**Step 06 — Explore the Dashboard**

Navigate between Sales Overview and Product Analysis and interact with the available filters.

---

# ◈ 12 — SKILLS DEMONSTRATED

<div align="center">

![Power BI](https://img.shields.io/badge/Power%20BI-Expertise-F2C811?style=flat-square&logo=powerbi&logoColor=black)
![Data Cleaning](https://img.shields.io/badge/Data-Cleaning-0078D4?style=flat-square)
![DAX](https://img.shields.io/badge/DAX-Calculations-70071B?style=flat-square)
![Data Modeling](https://img.shields.io/badge/Data-Modeling-4CAF50?style=flat-square)
![Visualization](https://img.shields.io/badge/Data-Visualization-FC5A0A?style=flat-square)

</div>

- Data Analytics
- Data Cleaning and Transformation
- Power Query
- DAX Calculations
- Data Modeling
- Business Intelligence
- KPI Development
- Interactive Dashboard Design
- Data Visualization
- Analytical Thinking

---

# ◈ 13 — FUTURE ENHANCEMENTS

The project can be extended with additional analytical capabilities:

- Customer segmentation.
- Profitability analysis.
- Discount and pricing analysis.
- Returns and cancellation analysis.
- Advanced time-series forecasting.
- Customer purchase behavior.
- Additional interactive report pages.

These enhancements would require the relevant additional data and measures.

---

# ◈ 14 — PROJECT DEMONSTRATION

<div align="center">

## 🎬 WATCH THE DASHBOARD IN ACTION

**Explore the complete project demonstration video.**

https://drive.google.com/file/d/1fnR8LMqdRNluRQze5RhgJ_QnaHFU5bnK/view?usp=sharing

*Video demonstration will be added soon.*

</div>

---

# ◈ 15 — ABOUT THE DEVELOPER

<div align="center">

## 👩‍💻 CHAND KHIMANI

### BCA FINAL YEAR STUDENT

**Data Analytics | Power BI | Business Intelligence**

Currently exploring Data Analytics and building practical projects to strengthen my knowledge of data visualization, analytical thinking, and business intelligence.

**Academic Mentor:** Mr. Girish Gondaliya

**Project:** Myntra Sales & Product Analytics Dashboard

**Location:** India

</div>

---

# ◈ 16 — ACKNOWLEDGEMENTS

I would like to express my sincere gratitude to **Mr. Girish Gondaliya** for his valuable guidance, encouragement, and support throughout this learning journey.

I am also thankful to the learning resources and communities that helped me develop my understanding of Power BI and Data Analytics.

**Learning Resources:**

- [Microsoft Power BI Documentation](https://learn.microsoft.com/en-us/power-bi/)
- [Microsoft DAX Documentation](https://learn.microsoft.com/en-us/dax/)
- [Power BI Learning](https://learn.microsoft.com/en-us/training/powerplatform/power-bi)
- [DAX Guide](https://dax.guide/)
- [Power BI Community](https://community.fabric.microsoft.com/)

---

<div align="center">

# ✨ THANK YOU FOR VISITING! ✨

### Every number has a meaning.
### Every chart tells a story.
### Every insight opens a new opportunity.

**This project represents my journey of learning, exploring, and growing in the world of Data Analytics.**

<br>

**BUILT WITH PASSION • POWERED BY DATA • CREATED WITH POWER BI**

<br>

### — CHAND KHIMANI —

**BCA Final Year | Aspiring Data Analyst**

<br>

![Made With](https://img.shields.io/badge/Made%20With-❤️%20%26%20Power%20BI-E91E63?style=for-the-badge)

*Thank you for taking the time to explore my work!*

</div>

---

<div align="center">

<sub>MYNTRA SALES & PRODUCT ANALYTICS | POWER BI PROJECT</sub>

</div>
