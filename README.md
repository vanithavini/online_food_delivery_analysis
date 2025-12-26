# 🍔 Online Food Delivery Analysis: Data-Driven Business Insights #

## 📌 Project Overview
Online food delivery platforms generate massive volumes of transactional and behavioral data related to customers, restaurants, orders, payments, and deliveries.

This project focuses on analyzing **real-world noisy online food delivery data**, performing **data cleaning, exploratory data analysis (EDA), feature engineering**, storing cleaned data in **MySQL**, executing **analytical queries using Python**, and finally creating an **interactive Power BI dashboard** for business insights.The workflow covers the complete analytics pipeline — from raw data ingestion to interactive dashboard creation.

## 🎯 Project Objectives
- Understand customer ordering behavior
- Analyze revenue and profitability
- Identify delivery performance inefficiencies
- Evaluate restaurant and cuisine performance
- Track cancellations and operational issues
- Enable data-driven decision-making using analytics and visualization

## 🧰 Tech Stack
- Python: Pandas, NumPy, Matplotlib, Seaborn
- Database: MySQL (via PyMySQL)
- Visualization: Power BI
- Environment: Jupyter Notebook
- Version Control: Git & GitHub

## 🗂️ Project Structure
online_food_delivery_analysis/
│
├── data/
│ ├── cleaned/
│ │ └── onlinefood_delivery_cleaned.csv
| | └── onlinefood_delivery_feature_engineered.csv
│ ├── raw/
│ │ └── onlinefood_delivery_analysis_backup.csv
│
├── notebooks/
│ ├── data_understanding.ipynb
│ ├── data_cleaning_preprocessing.ipynb
│ ├── Exploratory_data_analysis.ipynb
│ ├── feature_engineering.ipynb
│ ├── mysql_data_storage.ipynb
│ ├── sql_queries_python.ipynb
│
├── powerbi/
│ └── dashboard_screenshot.png
│ └── online_food_delivery_dashboard.pbix
|
├── README.md
└── requirements.txt

## 📊 Dataset Description
- **Rows:** 100,000 (after cleaning)
- **Columns:** 25 features
- Covers:
  - Customer details
  - Order information
  - Restaurant attributes
  - Delivery performance
  - Financial metrics
The dataset contains real-world inconsistencies such as missing values, invalid ratings, outliers, and logical errors — making it suitable for practical data analytics training

## 🔄 Project Workflow

### 1️⃣ Data Loading & Understanding
- Loaded CSV dataset
- Checked shape, data types, missing values, duplicates
- Memory usage and basic statistics

### 2️⃣ Data Cleaning & Preprocessing
- Handled missing values (mean / median / mode)
- Treated outliers (IQR capping)
- Fixed invalid values (ratings > 5, negative margins)
- Ensured logical consistency (Cancelled orders & ratings)
- Standardized categorical values
- Removing duplicates
- Type conversions and normalization

### 3️⃣ Exploratory Data Analysis (EDA)
EDA was performed to uncover patterns and trends such as:
- Distribution analysis
- City-wise & cuisine-wise patterns
- Weekend vs weekday demand
- Distance vs delivery delay
- Correlation analysis
- Outlier detection

Multiple visualizations were used:
- Histograms
- Box plots
- Count plots
- Scatter plots
- Heatmaps

### 4️⃣ Feature Engineering
Derived features created to improve analysis:
- Order Day Type (Weekday / Weekend)
- Peak Hour indicator
- Profit Margin %
- Delivery performance categories
- Customer age groups

### 5️⃣ Data Storage (MySQL)
- Cleaned dataset stored in MySQL
- Table created with appropriate data types
- Data inserted using PyMySQL
- Enabled scalable querying and integration with Power BI

### 6️⃣ Python-Based Analytical Queries (15 Queries)
For each query:
- Python-based data analysis
- Output displayed
- Best visualization selected
- Business insights derived

Examples:
- Top spending customers
- Monthly revenue trends
- City-wise delivery performance
- Cancellation analysis
- Payment mode preferences
- Discount vs profit impact

### 7️⃣ Power BI Dashboard
- Connected MySQL to Power BI
- An interactive Power BI dashboard connected to MySQL showcasing:

## 🔑 KPIs
- Total Orders
- Total Revenue
- Average Order Value
- Average Delivery Time
- Cancellation Rate 
- Average Delivery Rating 
- Profit Margin %

## 🎛️ Filters
- Cuisine Type
- City
- Order Status
- Order Day

## 📈 Key Insights
- Revenue trends by month
- City-wise performance
- Cuisine profitability
- Payment mode distribution
- Cancellation rate% by order_value
- Distance distribution using delivery time & order_value

## 📷 Dashboard Preview
Screenshots of the dashboard are available in:
powerbi/dashboard_screenshot.png

## 🚀 Results & Outcomes
- Cleaned and normalized dataset suitable for real-world analytics
- Actionable insights into customer behavior and operations
- Scalable data storage using MySQL
- Interactive business dashboard using Power BI
- End-to-end analytics workflow demonstrated

## 🚀 How to Run the Project 
1. Clone the repository
2. Install dependencies
         pip install -r requirements.txt
3. Run notebooks in sequence:
         The order present in the Project Structure(notebooks folder)
4. Update MySQL credentials before running database notebook
5. Open Power BI dashboard using Power BI Desktop

