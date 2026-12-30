# Customer Shopping Behavior Analysis | Python, MySQL & Power BI
## 📌 Project Overview
This project explores customer shopping behavior across product categories, demographics, purchase amounts, reviews, subscriptions, and shipping preferences. It demonstrates a practical analyst workflow from raw CSV data to business recommendations.
**Business objective:** Understand what customers buy, where purchase value comes from, and how a retailer might improve customer satisfaction and grow clothing sales without sacrificing profitability.
## 🧰 Tech Stack
| Tool | Purpose |
|---|---|
| **Python + Pandas** | Load, inspect, clean, transform and summarize raw CSV data |
| **MySQL** | Store cleaned records and query purchasing patterns |
| **Power BI** | Create KPIs, interactive charts, slicers and a stakeholder-friendly dashboard |
| **Git & GitHub** | Document, version and share the analysis |
### Step 1: Clean and prepare data with Pandas
1. Import the CSV and inspect column names, types, nulls and duplicates.
2. Trim whitespace and convert numeric fields to numeric types.
3. Check invalid ages, amounts, ratings and previous-purchase counts.
4. Handle missing ratings transparently; in this analysis, **37 missing ratings** were filled with the observed median for the cleaned dataset.
5. Standardize equivalent frequency labels (`Fortnightly` → `Bi-Weekly`, `Every 3 Months` → `Quarterly`).
6. Create age groups and binary indicators for subscription and discounts.
7. Export a clean CSV for database loading and dashboard use.
### Step 2: Load and analyze in MySQL
Import the cleaned CSV into a MySQL table. For easier SQL queries, map the original CSV headings to snake_case column names, such as `purchase_amount_usd`, `review_rating`, `item_purchased`, and `customer_id`.
### Step 3: Build the Power BI Dashboard
The supplied dashboard screenshot shows:
- **KPI cards:** Number of Customers (**3.9K**), Average Purchase Amount (**$59.76**), Average Review Rating (**3.75**)
- **Category visuals:** Purchase amount by category and sales/record count by category
- **Age group visuals:** Purchase amount and sales/record count by age group
- **Subscription chart:** Subscribed vs. non-subscribed customers
- **Interactive slicers:** Subscription Status, Gender, Category and Shipping Type
