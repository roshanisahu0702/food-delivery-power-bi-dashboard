# 🍔 FoodDash – Food Delivery Analytics Dashboard | Power BI

An end-to-end business analytics project built using **Microsoft Power BI** and a food delivery dataset. This project covers data preparation, data modelling, business analysis, and interactive dashboard development.

The dashboard provides insights into revenue, orders, customer behaviour, restaurant performance, and delivery operations through six interactive report pages.

---

## 📌 Project Overview

Food delivery businesses need to understand customer behaviour, restaurant performance, sales trends, and delivery efficiency.

**FoodDash** transforms raw food delivery data into meaningful business insights to support data-driven decision-making.

### Dataset Overview

- Approximately 200K orders
- Data covering 2023–2025
- Approximately 14K customers
- Approximately 165M total revenue
- Average delivery time of 44.55 minutes

*Note: Figures represent the dataset and report results; they may vary depending on applied filters.*

---

## 🖼️ Dashboard Pages

The Power BI report contains six interactive pages:

| # | Dashboard Page | Description |
|---|---|---|
| 1 | Executive Overview | Overall business performance, revenue, orders, city analysis, order status, and trends. |
| 2 | Customer Analytics | Customer behaviour, repeat customers, customer segmentation, and signup trends. |
| 3 | Restaurant Performance | Restaurant revenue, ratings, cuisine analysis, and top-performing restaurants. |
| 4 | Delivery & Operation | Delivery time, delayed orders, cancellations, and city-wise delivery performance. |
| 5 | Advanced Insights | Metric comparisons, city analysis, and advanced business trends. |
| 6 | Restaurant Details | Restaurant-level analysis using interactive drillthrough functionality. |

### Dashboard Screenshots

All six dashboard pages are included below.

#### 1. Executive Overview
![Executive Overview]()

#### 2. Customer Analytics
![Customer Analytics](images/02-customer-analytics.png)

#### 3. Restaurant Performance
![Restaurant Performance](images/03-restaurant-performance.png)

#### 4. Delivery & Operation
![Delivery & Operation](images/04-delivery-operation.png)

#### 5. Advanced Insights
![Advanced Insights](images/05-advanced-insights.png)

#### 6. Restaurant Details
![Restaurant Details](images/06-restaurant-details.png)

---

## 🛠️ Tools & Technologies

- **Microsoft Power BI Desktop** – Dashboard development and data visualization
- **Power Query** – Data cleaning and transformation
- **DAX** – Calculated measures and analytical calculations
- **Microsoft Excel** – Dataset storage and preparation
- **Data Modelling** – Relationships between fact and dimension tables

---

## 🧹 Data Cleaning & Preparation

The dataset was prepared using Power Query before building the dashboard.

Key preparation steps included:

- Removing invalid restaurant records.
- Standardising city and locality names.
- Correcting data types.
- Removing duplicate and blank records.
- Preparing tables for data modelling.
- Creating a date table for time-based analysis.

---

## 🧱 Data Model

The project uses a structured data model with fact and dimension tables.

| Table | Purpose |
|---|---|
| Orders | Stores order-level information, revenue, dates, status, and delivery time. |
| Customers | Contains customer information and city details. |
| Restaurants | Contains restaurant names, cuisine, ratings, and cost categories. |
| Date | Supports year, month, and time-based analysis. |

---

## ✨ Interactive Dashboard Features

- **City Slicer:** Filter report data by city across all six pages.
- **Page Navigation:** Navigate between dashboard pages using the sidebar.
- **Year Selection:** Analyse delivery performance across different years.
- **Metric Switching:** Compare different business metrics using bookmarks.
- **Drillthrough:** Explore detailed performance for individual restaurants.
- **Dynamic Titles:** Display selected restaurant information.
- **Interactive Visuals:** Explore trends, comparisons, and performance metrics.

---

## 💡 Key Skills Demonstrated

- Data cleaning and transformation
- Data modelling and relationships
- Business analysis
- DAX and KPI development
- Interactive dashboard development
- Data visualization and storytelling
- Report navigation and drillthrough

---

## 🎨 Dashboard Design

The dashboard follows a consistent visual theme across all six pages.

- **Primary Orange:** `#FC5A2B`
- **Dark Brown:** `#2B1B14`
- **Cream Background:** `#FFF7F0`
- Dark sidebar with navigation and city filter.
- Consistent KPI cards, charts, tables, and layouts.

---

## 📁 Project Files

This repository contains the following project resources:

| File / Folder | Description |
|---|---|
| `FoodDash.pbix` | Complete interactive Power BI report. |
| Excel dataset | Source food delivery dataset. |
| `images/` | Screenshots of all six dashboard pages. |
| Calculated Measures and Columns.txt | DAX calculated measures and calculated columns |
| `README.md` | Project overview and documentation. |

---

