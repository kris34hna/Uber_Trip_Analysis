#  Uber Data Analysis — New York City (2014–2015)

> Analyzing Uber pickup data across New York City to uncover monthly demand trends, rush hour patterns, dispatching base performance, and airport-specific ride demand — enabling smarter fleet allocation and operational decisions.

---

Brief Summary
=============

An exploratory data analysis project on Uber NYC pickup data (Jan–Jun 2015 sample + Apr–Sep 2014) — involving data cleaning, time-based feature engineering, and interactive visualizations using Plotly and Seaborn — to answer: **"When, where, and from which bases are Uber rides most in demand across New York City?"**

---

Overview
========

This project analyses Uber's raw pickup data for New York City to surface actionable operational insights. It examines which months and weekdays have peak demand, which hours of the day see the highest rush, which dispatching bases handle the most trips (Pareto analysis), and how airport-specific demand (JFK vs LGA) varies by hour — providing a full picture of Uber's NYC ride patterns.

---

Problem Statement
=================

Uber generates millions of ride records daily, but without proper analysis, this data sits unused. Understanding demand patterns by time, location, and dispatching base helps Uber optimize driver allocation, reduce wait times, and improve revenue. This project aims to answer:

> *"When and where is Uber demand highest in New York City — and which dispatching bases and airports drive the most trips?"*

**Key Business Questions:**

| # | Question |
|---|----------|
| 1 | Which month has the maximum Uber pickups in New York City? |
| 2 | What are the hourly rush patterns across all days of the week? |
| 3 | Which dispatching bases handle the majority of trips (Pareto Analysis)? |
| 4 | How does airport demand (JFK vs LGA) vary by hour of the day? |

---

Dataset
-------

| Detail | Info |
|--------|------|
| Files | `uber-raw-data-janjune-15_sample.csv` + `uber-raw-data-apr14.csv` to `uber-raw-data-sep14.csv` |
| Records | Jan–Jun 2015 (sample) + Apr–Sep 2014 (6 monthly files merged) |
| City | New York City |
| Source | Uber raw pickup data |

**Columns:**

| Column | Description |
|--------|-------------|
| `Dispatching_base_num` | Unique ID of the Uber dispatch base that assigned the ride to a driver |
| `Pickup_date` | Date and time when the passenger was picked up (datetime) |
| `Affiliated_base_num` | Uber base with which the driver/vehicle is affiliated (may differ from dispatch base) |
| `locationID` | Numeric identifier for the pickup location (1 = EWR, 132 = JFK, 138 = LGA) |

**Engineered Columns:**

| Column | Source | Description |
|--------|--------|-------------|
| `Month` | `Pickup_date` | Abbreviated month name (Jan–Jun) |
| `Weekday` | `Pickup_date` | Day of week (Monday–Sunday) |
| `Hour` | `Pickup_date` | Hour of pickup (0–23) |
| `Location_Name` | `locationID` | Mapped airport name (EWR / JFK / LGA) |

---

Tools & Technologies
--------------------

| Tool | Purpose |
|------|---------|
| **Python (Jupyter Notebook)** | Data cleaning, analysis & visualization |
| **Pandas / NumPy** | Data manipulation & feature engineering |
| **Matplotlib / Seaborn** | Static visualizations (Pareto chart) |
| **Plotly Express / Graph Objects** | Interactive bar charts, line charts & airport demand charts |

---

Methods
-------

| Step | Description |
|------|-------------|
| **1. Initial Inspection** | Checked shape, data types, duplicates, and missing value % |
| **2. Data Type Correction** | Converted `Pickup_date` from string to proper datetime format |
| **3. Duplicate Removal** | Identified and removed all exact duplicate rows |
| **4. Missing Value Check** | Computed null % for each column — `Affiliated_base_num` has some missing values |
| **5. Feature Engineering** | Extracted `Month`, `Weekday`, and `Hour` from `Pickup_date`; mapped `locationID` to `Location_Name` for airport analysis |
| **6. Monthly & Weekday Analysis** | Grouped trips by Month × Weekday → interactive grouped bar chart + crosstab pivot table |
| **7. Rush Hour Analysis** | Grouped trips by Hour × Weekday → interactive multi-line chart showing hourly patterns per day |
| **8. Pareto Analysis** | Counted trips per dispatching base → computed cumulative % → Pareto bar + line chart |
| **9. Airport Demand Analysis** | Filtered JFK & LGA pickups → grouped by Hour × Airport → dual-line chart comparing hourly demand |
| **10. Data Export** | Saved cleaned datasets as `uber_dataset.csv` and merged 2014 data as `final.csv` for further use |

---

Key Insights
------------

| # | Insight |
|---|---------|
| 1 | **June has the highest Uber pickups** in the Jan–Jun 2015 sample — demand consistently grows month-over-month |
| 2 | **Thursdays and Fridays** show the highest trip volumes across most months — end-of-week demand spike |
| 3 | **Rush hours peak between 5 PM – 9 PM** across all weekdays — evening commute dominates Uber usage |
| 4 | **Morning rush (7 AM – 9 AM)** is a secondary peak — particularly strong on weekdays |
| 5 | **Late night / early morning (1 AM – 5 AM)** trips are lowest on weekdays but see a spike on **Friday and Saturday nights** |
| 6 | **A small number of dispatching bases handle the majority of trips** — Pareto analysis confirms the 80/20 rule applies to Uber base operations |
| 7 | **JFK airport has significantly higher Uber demand than LGA** across all hours of the day |
| 8 | **JFK peak demand** occurs in the **late afternoon to evening hours** — aligning with international flight arrival patterns |
| 9 | **EWR (Newark)** has near-zero mapped pickups in the dataset — likely outside the primary NYC coverage zone |

---

Dashboard / Output
------------------

This project's output is the **Jupyter Notebook** (`Uber_data_analysis.ipynb`) containing:

| # | Visualization |
|---|--------------|
| 1 | Uber Trips by Month & Weekday — Interactive Grouped Bar Chart (Plotly) |
| 2 | Month × Weekday Crosstab Pivot Table |
| 3 | Rush Hour Analysis by Weekday — Interactive Multi-Line Chart (Plotly) |
| 4 | Pareto Analysis — Dispatching Base Trip Share + Cumulative % (Matplotlib) |
| 5 | Airport Demand — JFK vs LGA Hourly Trips — Dual-Line Chart (Plotly) |

---

Results & Conclusion
====================

The analysis reveals that **June is the peak month**, **Thursday–Friday evenings (5–9 PM) are the busiest windows**, and **JFK airport far outpaces LGA** for Uber pickup demand. The Pareto analysis confirms that a small number of dispatching bases are responsible for the vast majority of trips — making them critical operational hubs that need prioritized driver allocation. These insights give Uber's operations team a clear roadmap for surge pricing windows, driver incentive programs, and fleet positioning strategies across NYC.

---

Author & Contact
----------------

| Field | Info |
|-------|------|
| **Name** | *KRISHNA* |
| **LinkedIn** | *https://www.linkedin.com/in/krishna-krishna-26a106231/* |
| **GitHub** | *https://github.com/* |

---

⭐ *If you found this project helpful, consider giving it a star!*
