📊 Superstore Sales & Profitability Dashboard (Power BI)
🔎 Project Overview

This project analyses the performance of a US-based retail company (Superstore) using Power BI.

The objective was to diagnose profit leakage, understand the impact of discounting, evaluate regional performance, and provide data-driven business recommendations through an interactive dashboard.

Dataset Source: Superstore Dataset (Kaggle, 2021)

🎯 Business Problem

Although Superstore generated over $2.8M in sales, profitability was inconsistent across:

Product categories

Customer segments

Geographic regions

Discount levels

High sales volumes were not consistently translating into sustainable profits.

🛠 Tools & Technologies

Power BI

Power Query

DAX

Excel

Data Visualisation

Business Intelligence (BI) Techniques

📈 Key KPIs Analysed

Total Sales

Total Profit

Profit Margin (%)

Discount Impact on Profit

Regional & Segment Profitability

Product Sub-Category Contribution

📊 Dashboard Features
1️⃣ KPI Cards

Total Sales: $2.30M

Total Profit: $286K

Provided executive-level performance overview.

2️⃣ Discount vs Profit Analysis

Discounts above 20% significantly reduced profit margins

High discount ranges (60–80%) consistently generated losses

📌 Insight: Over-discounting is the primary driver of profit leakage.

3️⃣ Sub-Category Profit Contribution (Waterfall Chart)

Most Profitable: Copiers, Phones

Largest Loss Maker: Tables

📌 Insight: Product portfolio rationalisation required.

4️⃣ Regional Performance (Treemap & Decomposition Tree)

West region: Highest profitability

Central region: Weak profitability despite strong sales

📌 Insight: Regional strategy misalignment.

5️⃣ Segment Performance (Bubble & Funnel Charts)

Consumers drive highest revenue

Home Office segment shows strong profit margin

Furniture underperforms across segments

6️⃣ Key Influencers (AI Visual)

Identified:

Controlled discounting increases profitability

Certain segments are more discount-sensitive

Sales volume alone does not guarantee profit

📌 DAX Measures Used
Profit Margin % = 
DIVIDE(SUM(Superstore[Profit]), SUM(Superstore[Sales])) * 100

💡 Key Business Recommendations

Limit discount rates below 20%

Re-evaluate loss-making product lines (Tables, Bookcases)

Strengthen performance in Central region

Institutionalise dashboard use for data-driven decision-making

📂 Repository Contents

Power BI dashboard (.pbix file)

Screenshots of interactive dashboard

README documentation

🚀 Skills Demonstrated

Business Intelligence Reporting

Dashboard Design

DAX Calculations

KPI Development

Profitability Analysis

Data Storytelling

Analytical Problem Solving
