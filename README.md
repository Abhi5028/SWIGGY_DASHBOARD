# SWIGGY_DASHBOARD
This `README.md` is tailored specifically for your **Swiggy Data Analysis** project. It highlights the transformation from messy raw data to the polished dashboard shown in your image, focusing on key metrics like **Order Volume**, **Revenue Trends**, and **User Growth**.

---

# Swiggy Operations & Sales Analysis Dashboard 📊🛵

## Project Overview

This repository contains a comprehensive data analysis of Swiggy’s operational performance. Using Power BI, I transformed raw transactional data into an interactive dashboard to track business health, customer behavior, and sales trends. The project demonstrates end-to-end BI capabilities: from data cleaning in Power Query to advanced analytical modeling with DAX.

## Key Insights & Visuals

* **Performance KPIs:** Real-time tracking of **Total Revenue**, **Total Orders**, and **Active Users**.
* **Sales Trends:** A Month-over-Month (MoM) line chart identifying seasonal peaks and growth plateaus.
* **Order Distribution:** Breakdown of orders by category (Food vs. Grocery/Instamart) and time of day.
* **Regional Analysis:** A map-based visual showing top-performing cities and delivery hubs.
* **Customer Retention:** Analysis of new vs. returning users to measure platform loyalty.

## Technical Workflow

### 1. Data Transformation (Power Query)

* **Cleaning:** Handled missing values in "Delivery Time" and "Ratings" columns.
* **Standardization:** Normalized payment methods (UPI, Credit Card, Cash) and neutralized "ERROR" values in the cost columns.
* **Schema Design:** Created a robust Star Schema with a dedicated Calendar Table for time-intelligence calculations.

### 2. Analytical Modeling (DAX)

Created custom measures to drive business logic:

* **Total Sales:** `SUM(Sales[Amount])`
* **MoM Growth %:** Used `CALCULATE` and `DATEADD` to compare current month performance with the previous month.
* **Average Order Value (AOV):** `DIVIDE([Total Revenue], [Total Orders])`

### 3. Visualization Design

* Used a **Dark Mode** theme for high-contrast, professional readability.
* Integrated **Slicers** for City, Date Range, and Product Category for deep-dive analysis.
* Applied **Conditional Formatting** on KPI cards to instantly highlight positive or negative growth.

## Tech Stack

* **Business Intelligence:** Power BI Desktop
* **Data Prep:** Power Query (M Language)
* **Analysis:** DAX (Data Analysis Expressions)
* **Source Data:** Excel/CSV (Operational Logs)

## Project Structure

* `Swiggy_Analysis.pbix`: The main Power BI file.
* `Data/`: Folder containing the raw and cleaned datasets.
* `Screenshots/`: High-resolution images of the dashboard.

---

### About the Author

**Abhiroop Ghosh** *Data Analyst | Business Intelligence Developer* I specialize in turning complex datasets into visual stories that drive decision-making.

---

**Would you like me to help you draft a LinkedIn post to share this dashboard with your network?**
