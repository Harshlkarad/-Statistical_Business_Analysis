# 📊 Customer Churn Statistical Analysis

## 📌 Project Overview

This project focuses on analyzing customer churn data using statistical methods and data visualization techniques. The goal is to understand customer behavior, identify patterns, and provide actionable business insights.
The analysis includes descriptive statistics, hypothesis testing, correlation analysis, confidence intervals, and regression modeling.

## 🎯 Objectives
* Analyze customer churn patterns
* Identify factors affecting customer retention
* Perform statistical analysis on customer data
* Generate meaningful business insights
* Visualize trends using graphs and charts

## 🛠️ Technologies Used
* Python 🐍
* Pandas (Data Analysis)
* NumPy (Numerical Operations)
* Matplotlib (Visualization)
* Seaborn (Statistical Visualization)
* SciPy (Statistical Testing)

## 📊 Dataset Description
The dataset contains customer information such as:
* Customer ID
* Tenure
* Monthly Charges
* Total Charges
* Contract Type
* Payment Method
* Paperless Billing
* Senior Citizen Status
* Churn (0 = No, 1 = Yes)

## 🔍 Key Analysis Performed

### 1. Descriptive Statistics
* Mean, Standard Deviation
* Average Monthly & Total Charges

### 2. Correlation Analysis
* Relationship between Monthly Charges and Total Charges
* Heatmap visualization

### 3. Hypothesis Testing
* T-Test to compare churn vs non-churn customers
* Determines statistical significance

### 4. Confidence Interval
* 95% confidence interval for monthly charges

### 5. Regression Analysis
* Linear regression between Monthly & Total Charges
* R-squared value calculation

### 6. Data Visualization

* Histogram (Distribution)
* Heatmap (Correlation)
* Regression Plot

## 📈 Sample Output
📊 DESCRIPTIVE STATISTICS
Average Monthly Charges: ₹120.45
Average Total Charges: ₹4500.78

🧪 T-TEST RESULT
P-Value: 0.0021
✅ Significant difference found

📏 CONFIDENCE INTERVAL
₹115.20 to ₹125.70

📉 REGRESSION ANALYSIS
R-squared: 0.78

## 💡 Key Insights
* Customers with higher monthly charges show different churn behavior
* Strong correlation exists between monthly and total charges
* Statistical tests confirm pricing impacts churn
* Regression shows predictable revenue patterns

## ▶️ How to Run the Project
### Step 1: Install Dependencies
pip install -r requirements.txt

### Step 2: Run the Script
python customer_churn_analysis.py

## 📦 Requirements
pandas
numpy
matplotlib
seaborn
scipy

## 🚀 Future Improvements
* Add machine learning models for churn prediction
* Build an interactive dashboard using Plotly
* Deploy project as a web app
* Add more datasets for deeper analysis

## 📜 License
This project is for educational and internship purposes only.

## 🙌 Acknowledgment
This project was developed as part of an internship program to practice data analysis and statistical techniques using Python.
