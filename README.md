# 🛒 Super Stores Analysis Dashboard — Power BI

A high-performance retail analytics dashboard designed to transform transactional data into actionable business intelligence. This project demonstrates advanced data modeling, custom DAX implementation, and professional UI/UX design in Power BI.

---

## 📊 Dashboard Overview

The dashboard is structured into two main report pages for deep-dive analysis:
* **order_dashboard:** An executive overview featuring high-level KPIs and performance trends.
* **map:** A geographic visualization focusing on order distribution across different territories.

---

## 🧮 Technical Implementation & DAX

I developed several custom measures to provide dynamic insights. My focus was not just on totals, but on **contextual performance** (Year-over-Year analysis).

| Measure | Description |
| :--- | :--- |
| **Total Sales** | Sum of all revenue generated. |
| **Total Profit** | Total bottom-line earnings. |
| **Total Quantity** | Total units moved across all categories. |
| **Growth %** | **Critical Metric:** Calculates Year-over-Year (YoY) growth rate. |
| **Last Year Sales** | Time-intelligence calculation to compare current performance against previous periods. |

---

## 🔍 Key Insights & Business Value

* **Growth Momentum:** The business achieved a **29% YoY growth**, indicating successful scaling and strong upward momentum.
* **Regional Dominance:** The **West Region** is the top performer (805 orders), nearly doubling the volume of the South (413).
* **Category Mix:** **Office Supplies** dominate the volume (60.5%), while **Binders and Paper** remain the most consistent repeat-purchase items.
* **Seasonality:** A clear peak occurs in **November and December**, suggesting that Q4 is the critical period for resource allocation and inventory management.
* **Discount Strategy:** The average discount of **15.47%** was analyzed to ensure it drives volume without eroding profit margins.

---

## 🛠️ Built With

* **Power BI Desktop:** Data modeling, visualization, and dashboard orchestration.
* **DAX (Data Analysis Expressions):** Used for advanced time-intelligence and KPI calculations.
* **UI/UX Design:** Custom sidebar navigation utilizing **Buttons and Bookmarks** for a seamless, app-like user experience.
* **Dataset:** Super Stores retail transactional data.

---

## 🔘 Interactive Features

* **Navigation Sidebar:** One-click access to `Dashboard`, `Details`, and `Map` views.
* **Dynamic Year Slicer:** Allows stakeholders to filter data across 2018, 2019, 2020, and 2021.
* **Cross-Filtering:** All visuals are interconnected; clicking a region or category updates the entire dashboard instantly.


