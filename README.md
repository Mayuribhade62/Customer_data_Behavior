# Customer_data_Behavior
Data analytics project showcasing customer behavior analysis using Python, SQL and Power Bi.
# Customer Shopping Behavior Analysis

## 📌 Project Overview
This project focuses on analyzing customer shopping behavior to identify purchasing patterns, customer preferences, and revenue trends.

The project follows an end-to-end data analytics workflow, starting with data loading and exploratory data analysis (EDA) in Python, followed by data cleaning, SQL-based analysis using PostgreSQL, and interactive dashboard development in Power BI.

## 🎯 Project Objectives
- Understand customer purchasing behavior and shopping patterns.
- Analyze revenue across different customer segments.
- Identify popular products and product categories.
- Evaluate the impact of discounts and subscriptions on purchasing behavior.
- Build an interactive Power BI dashboard to present key business insights.

## 🛠️ Tools & Technologies
- **Python:** Data loading, data cleaning, and exploratory data analysis.
- **Pandas & NumPy:** Data manipulation and preprocessing.
- **Matplotlib & Seaborn:** Data visualization.
- **PostgreSQL:** Database management and SQL analysis.
- **Power BI:** Interactive dashboard development.

## 📂 Dataset Information
The project uses a Customer Shopping Behavior dataset containing **3,900 records and 18 columns**.

Key attributes include:
- Customer ID
- Age and Gender
- Item Purchased
- Product Category
- Purchase Amount
- Location
- Review Rating
- Subscription Status
- Shipping Type
- Discount Applied
- Previous Purchases
- Payment Method
- Frequency of Purchases

## 🔄 Project Workflow

### 1. Data Loading
- Imported the dataset into Python using Pandas.
- Explored the dataset structure, columns, and data types.
- Checked dataset dimensions and initial records.

### 2. Exploratory Data Analysis (EDA)
- Analyzed customer demographics.
- Explored purchasing patterns and product preferences.
- Examined purchase amounts and customer ratings.
- Identified trends across different customer segments.

### 3. Data Cleaning & Preprocessing
- Checked for missing values and duplicate records.
- Reviewed data types and inconsistencies.
- Prepared the dataset for further analysis.

### 4. SQL Analysis Using PostgreSQL
Connected the cleaned dataset to PostgreSQL and performed business-oriented SQL queries.

Key analyses included:
- Revenue comparison between male and female customers.
- Identifying customers using discounts who spend above average.
- Finding the top 5 products based on average review ratings.
- Comparing average spending across shipping types.
- Analyzing subscriber and non-subscriber purchasing behavior.
- Identifying products with the highest discount rates.
- Segmenting customers into New, Returning, and Loyal.
- Finding the top 3 purchased products within each category.
- Analyzing repeat buyers and subscription status.
- Evaluating revenue contribution by age group.

SQL concepts used:
- SELECT, WHERE, GROUP BY, ORDER BY
- Aggregate Functions
- Subqueries
- CASE Statements
- CTEs (Common Table Expressions)
- Window Functions
- Ranking Functions

### 5. Power BI Dashboard
Developed an interactive Power BI dashboard to visualize customer shopping insights and business performance.

The dashboard helps understand:
- Customer purchasing trends.
- Revenue distribution.
- Product and category performance.
- Customer segmentation.
- Subscription and discount patterns.

## 📊 Key Business Insights
The analysis focuses on understanding:
- Which customer segments contribute to revenue.
- Which products receive better customer ratings.
- How discounts influence purchasing behavior.
- Whether subscribers and repeat customers show different spending patterns.
- Which product categories perform better.

## 📁 Project Structure

```text
Customer-Shopping-Behavior-Analysis/
│
├── customer_shopping_behavior.csv
│
├── customer_behavior_sql_queries.sql
│
├── Python/
│   └── customer_behavior_analysis.ipynb
│
├── PowerBI/
│   └── customer_behavior_dashboard.pbix
│
└── README.md
```

## 🚀 Conclusion
This project demonstrates an end-to-end data analytics workflow using Python, PostgreSQL, and Power BI.

It showcases practical skills in data cleaning, exploratory data analysis, SQL querying, business analysis, and data visualization to transform raw customer data into meaningful business insights.
