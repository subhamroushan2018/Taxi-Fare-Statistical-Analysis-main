# 🚖 Taxi Revenue Analysis using Payment Behavior

> Leveraging data analytics and statistical hypothesis testing to understand how customer payment behavior influences taxi revenue.

![Python](https://img.shields.io/badge/Python-3.10-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Scientific%20Computing-013243?logo=numpy)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange)
![SciPy](https://img.shields.io/badge/SciPy-Hypothesis%20Testing-8CAAE6?logo=scipy)
![License](https://img.shields.io/badge/License-MIT-green)

---

# 📌 Overview

This project analyzes more than **6.4 million NYC Yellow Taxi trips** to investigate whether customer payment methods influence taxi revenue.

Using **Exploratory Data Analysis (EDA)** and **Statistical Hypothesis Testing**, the analysis compares **Credit Card** and **Cash** transactions to uncover customer behavior patterns and identify revenue optimization opportunities.

---

# 🎯 Business Problem

Taxi companies process millions of trips every month, but customer payment behavior may significantly affect overall revenue.

This project answers questions such as:

- Do customers paying by card generate higher revenue?
- Does trip distance vary by payment method?
- Which payment method contributes more to overall earnings?
- How can taxi companies encourage higher-value transactions?

---

# 📊 Dataset

### NYC Yellow Taxi Trip Records (January 2020)

**Source**

https://www.kaggle.com/datasets/gauravpathak1789/yellow-tripdata-2020-01

---

# 📈 Project Highlights

- Analyzed **6,405,008** taxi trips.
- Cleaned and transformed the dataset into **2,780,283** high-quality records.
- Removed missing values, invalid trips, duplicates, and statistical outliers.
- Compared customer behavior across **Credit Card** and **Cash** transactions.
- Performed **EDA** and **Statistical Hypothesis Testing**.
- Generated business insights using multiple visualizations.

---

# ⚙️ Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- SciPy
- Jupyter Notebook

---

# 🔄 Workflow

## 1. Data Collection

- Imported NYC Yellow Taxi trip dataset.

## 2. Data Cleaning

- Removed missing values
- Removed duplicates
- Filtered invalid passenger counts
- Filtered payment methods
- Removed outliers using the IQR method
- Converted data types

## 3. Feature Engineering

Created analytical features including:

- Trip Duration
- Passenger Categories
- Payment Type Analysis

## 4. Exploratory Data Analysis

Performed analysis on:

- Fare Amount
- Trip Distance
- Passenger Count
- Payment Method
- Customer Distribution
- Revenue Trends

## 5. Statistical Analysis

Applied hypothesis testing using SciPy to evaluate whether payment methods significantly affect taxi revenue.

---

# 📊 Key Findings

- Dataset contained **6.4M+** taxi trips.
- Final analytical dataset contained **2.78M** clean trips.
- **67.8%** of customers preferred Credit Card payments.
- **30.8%** paid using Cash.
- **58.2%** of trips involved a single passenger.
- Credit Card users generated higher average fares and traveled longer distances than Cash users.
- Results suggest promoting digital payments could improve overall revenue.

---

# 📉 Visualizations

The notebook includes:

- Histograms
- Distribution Plots
- Pie Charts
- Stacked Bar Charts
- Boxplots
- Comparative Revenue Analysis

---

# 📂 Repository Structure

```
Taxi-Revenue-Analysis/

│── Taxi_Revenue_Analysis.ipynb
│── README.md
│── .gitignore
```

---

# 🚀 Future Improvements

- Build an interactive Power BI dashboard.
- Develop a Streamlit application.
- Predict taxi fare using Machine Learning.
- Add pickup and dropoff geospatial analysis.
- Perform seasonal trend analysis.


