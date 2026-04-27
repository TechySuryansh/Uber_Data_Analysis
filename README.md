# Uber Data Analysis Dashboard

![Tableau Profile Views](https://img.shields.io/badge/Tableau-Public-informational?style=for-the-badge&logo=tableau)
![Data Analysis](https://img.shields.io/badge/Data-Analysis-brightgreen?style=for-the-badge)

## 📌 Overview

This project showcases a comprehensive analysis of Uber trips using Tableau. The dashboard provides deep insights into trip statuses across various major cities, fare distributions, and passenger demographics. It is designed to help understand the volume of completed versus cancelled trips, revenue generation across different cities, and rider/driver engagement.

## 📊 Live Dashboard

**[View the Interactive Tableau Dashboard Here](https://public.tableau.com/app/profile/suryansh.singh4549/viz/Uber_Data_Analysis_17773129018750/Dashboard1?publish=yes)**

## 📸 Dashboard Preview

*(Please ensure your screenshot is named `dashboard_screenshot.png` and placed in this directory)*

![Uber Data Analysis Dashboard](./dashboard_screenshot.png)

## 🎯 Key Metrics Investigated

The dashboard tracks the following high-level KPIs during the analyzed timeframe:
- **Total Trip IDs:** ~1.25 Billion
- **Total Fare Amount:** 798,810
- **Total Drivers:** 8,963
- **Total Riders:** 38,352
- **Cities Covered:** 6 (Boston, Chicago, Los Angeles, New York, San Francisco, Seattle)
- **Distance Tracked:** 7.008k km

## 📈 Visualizations & Insights

The interactive dashboard comprises several detailed visualizations:
1. **Trip Status Distribution:** A comparative view (via Table, Donut Chart, and Pie Chart) of `Completed`, `Cancelled`, and `No-Show` trips.
2. **Fare Amount Histogram:** Analyzes the distribution of fare amounts, indicating the most common fare brackets.
3. **City-Wise Analysis:** 
    - Bar charts comparing Fare Amounts across various cities.
    - Status breakdown corresponding to individual cities (Boston, Chicago, LA, NY, SF, Seattle).
    - Treemaps detailing the proportion of completed trips segmented by city.
4. **Categorical Bubbles:** Highlighting the intersection between various ride categories with visual clustering.

## 🗄️ Dataset
* **Source:** `uber_trips_dataset_50k.csv` (Available in the repository)
* Contains roughly 50,000 records of sampled Uber trips, including details on fare amounts, statuses, participant counts, and geographic attributes.

## 🛠️ Tools Used
* **Tableau Public:** Data Visualization & Dashboarding
* **Data Processing:** Handled raw CSVs for parsing, structuring, and aggregating into meaningful bins and hierarchies.

---
*Created by [Suryansh Singh](https://public.tableau.com/app/profile/suryansh.singh4549)*
