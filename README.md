# Level-Four-DECI-Semester-One-Graduation-Project
# 🚴 Ford GoBike Trip Data Analysis

## 📌 Overview

This project performs an Exploratory Data Analysis (EDA) on the **Ford GoBike** trip dataset to understand rider behavior, customer demographics, trip characteristics, and station distribution across San Francisco. The goal is to generate actionable business insights that can support marketing strategies and service improvements.

---

## 🎯 Objectives

* Identify the primary customer segments.
* Analyze rider demographics by age and gender.
* Explore trip duration and travel distance.
* Visualize bike station locations.
* Discover patterns that can improve bike-sharing services.

---

## 📂 Dataset

The dataset contains approximately **183,000 bike trips** with information including:

* Trip duration
* Start and end times
* Station locations
* Bike ID
* User type
* Gender
* Birth year
* Bike-sharing status

---

## 🧹 Data Preprocessing

* Removed duplicate records.
* Handled missing values.
* Corrected data types.
* Engineered new features:

  * **Age**
  * **Age Category**
  * **Trip Displacement (meters)**
* Removed outliers using the IQR method.

---

## 📊 Key Analyses

### 1. Customer Segmentation

* Male subscribers represent the largest customer group.
* Adult riders (30–45 years) are the primary users.

### 2. Rider Demographics

* Compared user type, gender, and age groups.
* Identified the most valuable customer segments.

### 3. Trip Distance Analysis

* Median distance: **1,554 m**
* Mean distance: **1,761 m**
* Most trips range between **700–1,600 meters**.

### 4. Station Distribution

* Bike stations are concentrated in four major areas.
* Findings suggest opportunities for expanding station coverage.

---

## 📈 Key Findings

* Subscribers account for the majority of rides.
* Adult males are the dominant customer segment.
* Most rides are relatively short, making the service ideal for urban commuting.
* Station locations are unevenly distributed across the city.

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

---

## 🚀 Future Improvements

* Build predictive models for demand forecasting.
* Analyze seasonal and hourly ride patterns.
* Optimize station placement using clustering techniques.
* Develop an interactive dashboard with Power BI or Tableau.

---

## 📄 License

This project was completed for educational and portfolio purposes.

