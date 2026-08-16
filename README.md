
# Customer Churn & Retention Analytics

## 📌 Project Overview

Customer Churn & Retention Analytics is a data analytics project focused on understanding customer churn patterns using customer, subscription, and support data.

The project follows an end-to-end data analytics workflow, starting from raw data cleaning and transformation to data analysis, calculations, and visualization.

## 🎯 Objectives

- Analyze customer churn and retention patterns
- Identify high-churn customer segments
- Understand the relationship between customer support issues and churn
- Calculate important churn-related business metrics
- Create meaningful visualizations and insights

## 🛠️ Technologies & Libraries

- Python
- SQL
- SQLite
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## 📂 Dataset

The project uses three main datasets:

- Customer Data
- Subscription Data
- Support Data

These datasets were combined using `Customer ID` for analysis.

## 🔄 Project Workflow

### 1. Data Extraction
- Connected Python with SQLite
- Retrieved data using SQL
- Worked with Customer, Subscription, and Support tables

### 2. Data Cleaning
- Checked data types
- Renamed columns
- Removed unnecessary columns
- Handled missing values
- Standardized inconsistent data
- Converted columns into appropriate formats

### 3. Data Transformation & Feature Engineering

Created new features including:

- `churn_flag`
- `complaint_count`
- `tenure_days`

### 4. Data Analysis

Performed analysis using:

- GroupBy
- Aggregation functions
- Pivot Tables
- Value Counts
- Correlation Analysis

Calculated important metrics such as:

- Churn Rate
- Retention Rate
- Plan-wise Churn
- Escalation Rate
- Average Complaints per Customer

### 5. Data Visualization

Created visualizations using **Matplotlib and Seaborn**, including:

- Monthly Churn Trend
- Churn by Plan Type
- Churn by State
- Correlation Heatmap
- Customer/Churn comparisons

## 📊 Key Results

- **Churn Rate:** 28.57%
- **Retention Rate:** 71.43%
- **Basic Plan Churn:** 60%
- **Premium Plan Churn:** 14.29%
- **Standard Plan Churn:** 22.22%
- **Escalation vs Churn Correlation:** 0.77

## 💡 Key Insights

- The analysis helped identify differences in churn across subscription plans.
- Customer escalations showed a strong relationship with churn.
- Data analysis helped identify customer segments that may require better retention strategies.
- Visualizations made it easier to understand churn patterns and communicate findings.

## 📈 What I Learned

This project helped me understand that **every small concept matters**.

Python basics, SQL queries, Pandas operations, data cleaning, feature engineering, calculations, GroupBy, Pivot Tables, correlation analysis, and visualization all came together to build one complete analytics project.

The project also helped me understand the complete journey from:

**Raw Data → Data Cleaning → Transformation → Analysis → Visualization → Insights**

Aspiring Data Analyst

Skills: Python | SQL | Excel | Power BI | Tableau | Pandas | NumPy | Data Analysis | 
