# 📊 Customer Shopping Behavior Analysis

> An end-to-end data analytics project using **Python, MySQL, SQL, and Power BI** to analyze customer purchasing behavior and generate actionable business insights.

---

## 📌 Project Overview

Understanding customer behavior is essential for improving sales, customer satisfaction, retention, and marketing effectiveness.

This project analyzes a retail customer shopping dataset to identify patterns in purchasing behavior across **customer demographics, product categories, seasons, discounts, subscription status, payment methods, and purchase frequency**.

The project follows an end-to-end analytics workflow:

**Raw Data → Python → MySQL → SQL Analysis → Power BI → Business Insights**

The primary business objective is to understand:

> **How can a retail company leverage consumer shopping data to identify trends, improve customer engagement, and optimize marketing and product strategies?**

The project was developed as a hands-on learning project by following an online tutorial and independently implementing the workflow, analysis, and dashboard.

---

## 🎯 Business Problem

A retail company wants to better understand its customers' shopping behavior to improve:

- 📈 Sales performance
- 🤝 Customer engagement
- ❤️ Customer loyalty
- 🎯 Marketing strategies
- 🛍️ Product strategies
- 💰 Discount and promotional effectiveness

Management is particularly interested in understanding how factors such as **demographics, product categories, discounts, reviews, seasons, payment preferences, subscriptions, and purchasing frequency** influence customer decisions and repeat purchases.

The complete business problem and expected deliverables are documented in the project materials. :contentReference[oaicite:1]{index=1}

---

## 📊 Dataset

The project uses a retail customer shopping behavior dataset containing:

- **3,900 customer records**
- **18 original attributes**

### Key Attributes

| Attribute | Description |
|---|---|
| Customer ID | Unique identifier for each customer |
| Age | Customer age |
| Gender | Customer gender |
| Item Purchased | Product purchased |
| Category | Product category |
| Purchase Amount | Purchase amount in USD |
| Location | Customer location |
| Size | Product size |
| Color | Product color |
| Season | Season of purchase |
| Review Rating | Customer review rating |
| Subscription Status | Whether the customer has a subscription |
| Shipping Type | Shipping method selected |
| Discount Applied | Whether a discount was applied |
| Promo Code Used | Whether a promotional code was used |
| Previous Purchases | Number of previous purchases |
| Payment Method | Payment method used |
| Frequency of Purchases | Customer purchasing frequency |

---

# 🔄 Project Workflow

```text
                    ┌──────────────────────┐
                    │    Raw CSV Dataset   │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │       Python         │
                    │ Data Cleaning & EDA  │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │      MySQL           │
                    │ Data Storage/Modeling│
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │        SQL           │
                    │ Business Analysis   │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │      Power BI        │
                    │ Dashboard & Insights │
                    └──────────┬───────────┘
                               │
                               ▼
                    ┌──────────────────────┐
                    │ Business Insights &  │
                    │ Recommendations      │
                    └──────────────────────┘

## 🐍 1. Data Preparation & Analysis — Python

Python was used to inspect, clean, transform, and prepare the raw dataset before performing SQL analysis.

Key Tasks
Imported the raw CSV dataset using Pandas
Performed initial data inspection
Analyzed dataset structure and data types
Generated descriptive statistics
Checked for missing values
Handled missing Review Rating values using category-level median imputation
Standardized column names using snake_case
Created an age_group feature
Converted purchase frequency categories into numerical day intervals
Identified redundant attributes
Prepared the cleaned dataset for SQL analysis
Example Data Transformations
Age Group

Customers were categorized into groups such as:

Young Adult
Adult
Middle-aged
Senior
Purchase Frequency

Purchase frequency was transformed into an approximate number of days:

Weekly          → 7 days
Fortnightly     → 14 days
Monthly         → 30 days
Quarterly       → 90 days
Annually        → 365 days

This makes categorical purchase-frequency information easier to analyze quantitatively.

🗄️ 2. SQL Data Analysis — MySQL

After data preparation, the transformed dataset was loaded into a MySQL database.

Database Workflow
Python DataFrame
       ↓
SQLAlchemy
       ↓
MySQL Database
       ↓
Customer Table
       ↓
SQL Business Queries

SQL was used to answer business-oriented questions related to:

Customer segmentation
Customer loyalty
Purchase behavior
Product categories
Discounts
Subscription status
Payment preferences
Purchase frequency
Customer purchasing patterns
SQL Concepts Applied
SELECT
WHERE
GROUP BY
ORDER BY
Aggregate functions
CASE
Subqueries
Common Table Expressions
Window functions
Joins
Customer segmentation
Business-oriented analytical queries
📈 3. Power BI Dashboard

The cleaned and analyzed data was connected to Power BI to create an interactive customer behavior dashboard.

Dashboard Objectives

The dashboard is designed to help stakeholders explore:

Customer demographics
Purchase behavior
Product categories
Revenue patterns
Customer segmentation
Subscription behavior
Discount usage
Payment preferences
Purchase frequency
Review ratings
Dashboard Features
Interactive filters
KPI cards
Customer and purchase analysis
Category-level analysis
Demographic analysis
Comparative visualizations
Business-focused insights

The dashboard enables users to interactively explore customer behavior instead of relying only on static reports.

💡 Business Questions

The analysis focuses on questions such as:

Customer Behavior
Which customer segments contribute the most purchases?
How does purchasing behavior vary across age groups?
Which product categories are most popular?
How frequently do customers make purchases?
Customer Loyalty
Do customers with more previous purchases demonstrate different purchasing behavior?
How does subscription status relate to customer activity?
Which customer segments appear to have stronger repeat-purchase behavior?
Marketing & Discounts
How frequently are discounts used?
What is the relationship between discounts and purchasing behavior?
Which customer segments respond more strongly to promotions?
Product & Customer Experience
Which categories receive higher review ratings?
Which products and categories have stronger customer engagement?
How do seasons influence purchasing behavior?
Payment & Operations
Which payment methods are most frequently used?
Which shipping methods are preferred?
Are purchasing patterns different across customer locations?
🛠️ Tech Stack
Technology	Purpose
🐍 Python	Data cleaning, transformation & EDA
🐼 Pandas	Data manipulation
🧮 SQL	Business analysis
🗄️ MySQL	Data storage
🔗 SQLAlchemy	Python–MySQL connection
📊 Power BI	Dashboard & visualization
📓 Jupyter Notebook	Data analysis environment
🔧 Git & GitHub	Version control & project management
📁 Project Structure
Customer-Shopping-Behavior-Analysis/
│
├── 📂 data/
│   └── customer_shopping_behavior.csv
│
├── 📂 python/
│   └── Customer_Shopping_Behavior_Analysis.ipynb
│
├── 📂 sql/
│   └── customer_behavior_sql_queries.sql
│
├── 📂 powerbi/
│   └── Customer_Dashboard.pbix
│
├── 📂 documentation/
│   ├── Business_Problem_Document.pdf
│   └── Project_Report.pdf
│
├── 📂 presentation/
│   └── Project_Presentation.pdf
│
└── README.md

Update the filenames above to match the exact files present in your repository.

🚀 Getting Started
1. Clone the Repository
git clone <YOUR-GITHUB-REPOSITORY-URL>
cd Customer-Shopping-Behavior-Analysis
2. Install Python Dependencies
pip install pandas sqlalchemy pymysql jupyter
3. Run the Jupyter Notebook

Open:

Customer_Shopping_Behavior_Analysis.ipynb

The notebook performs:

Data Import
    ↓
Data Exploration
    ↓
Data Quality Checks
    ↓
Data Cleaning
    ↓
Feature Engineering
    ↓
SQL Database Connection
    ↓
Data Loading
4. Configure MySQL

Create a MySQL database:

CREATE DATABASE customer_behavior;

Update your database connection details in the Python notebook:

connection_url = URL.create(
    drivername="mysql+pymysql",
    username="YOUR_USERNAME",
    password="YOUR_PASSWORD",
    host="127.0.0.1",
    port=3306,
    database="customer_behavior",
)

Never commit real database passwords or credentials to GitHub.

5. Load Data into MySQL

The cleaned Pandas DataFrame can be written into MySQL using SQLAlchemy:

df.to_sql(
    "customer",
    engine,
    if_exists="replace",
    index=False
)
6. Run SQL Analysis

Open:

sql/customer_behavior_sql_queries.sql

Execute the queries against the customer_behavior database to reproduce the business analysis.

7. Open the Power BI Dashboard

Open:

Customer_Dashboard.pbix

Configure the database connection if required and refresh the dataset.

📌 Key Learning Outcomes

This project helped me gain practical experience with an end-to-end analytics workflow.

Technical Skills
Data cleaning with Python
Exploratory Data Analysis
Pandas data manipulation
Feature engineering
SQL querying
MySQL database management
Python–SQL integration
Power BI dashboard development
Data visualization
Git/GitHub workflow
Analytical Skills
Translating business problems into analytical questions
Identifying customer behavior patterns
Customer segmentation
Understanding purchasing frequency
Evaluating discount and promotional behavior
Interpreting customer reviews
Converting analysis into business recommendations
🧠 What I Learned

One of the major takeaways from this project was understanding that data analytics is not simply about writing SQL queries or creating dashboards.

A complete analytics workflow involves:

Business Problem
       ↓
Data Understanding
       ↓
Data Cleaning
       ↓
Data Transformation
       ↓
Data Analysis
       ↓
Visualization
       ↓
Business Insights
       ↓
Actionable Recommendations

The project gave me hands-on exposure to how these stages connect together in a practical business analytics workflow.

🎓 Project Context

This project was completed as a hands-on learning and portfolio project based on an online data analytics tutorial.

The tutorial provided the overall project guidance, while I worked through the implementation to understand the workflow involving:

Python → SQL → MySQL → Power BI → Business Intelligence

The purpose of including this project in my portfolio is to demonstrate my understanding of the tools and concepts used in an end-to-end data analytics project.

📸 Dashboard Preview

Add screenshots of your Power BI dashboard here.

![Customer Behavior Dashboard](images/customer-dashboard.png)
📚 Project Deliverables

The project follows the major deliverables defined for the analysis:

✅ Data Preparation & Modeling using Python
✅ SQL-based Data Analysis
✅ Interactive Power BI Dashboard
✅ Business Insights & Recommendations
✅ Project Documentation
✅ GitHub Repository

These deliverables align with the project's stated requirements for Python-based data preparation, SQL analysis, Power BI visualization, reporting, and repository organization.

🔮 Future Improvements

Possible improvements to the project include:

Implementing a proper star-schema data model
Adding automated ETL pipelines
Adding more advanced customer segmentation
Implementing RFM analysis
Adding customer lifetime value analysis
Creating predictive models for repeat purchases
Automating dashboard refreshes
Deploying the analytics solution to a cloud platform
Adding data validation and pipeline monitoring
