# 🚖 Uber Demand-Supply Analysis

## 📌 Project Overview

The Uber Demand-Supply Analysis project focuses on identifying demand-supply gaps in Uber ride requests by analyzing booking patterns, cancellations, and driver availability. The objective is to understand when and where supply shortages occur and provide actionable business recommendations to improve customer satisfaction and operational efficiency.

This project helps uncover key issues such as high cancellation rates, “No Cars Available” scenarios, peak demand hours, and differences between airport and city pickup requests.

---

## 🎯 Business Objective

The primary goal of this project is to analyze Uber ride request data and identify the major causes of unmet customer demand.

### Key Questions Answered:

* At what time of day do most ride requests occur?
* During which hours are cancellations highest?
* When do users face “No Cars Available” most frequently?
* Which pickup point (Airport or City) has higher demand gaps?
* How can Uber improve driver allocation and reduce failed bookings?

---

## 🛠 Tools & Technologies Used

### Programming & Analysis

* Python
* Jupyter Notebook
* Pandas
* NumPy
* Matplotlib
* Seaborn

### Database & Querying

* MySQL

### Supporting Tools

* Microsoft Excel
* GitHub

---

## 📂 Dataset Information

The dataset contains Uber ride request details including:

* Request ID
* Pickup Point
* Driver ID
* Status
* Request Timestamp
* Drop Timestamp

### Ride Status Categories:

* Trip Completed
* Cancelled
* No Cars Available

---

## 🔄 Data Preprocessing

The following preprocessing steps were performed:

* Removed duplicate records
* Converted timestamp columns into datetime format
* Extracted request hour from timestamps
* Created custom time slots:

  * Late Night
  * Early Morning
  * Day
  * Evening
  * Night
* Checked and handled missing values

---

## 📊 Exploratory Data Analysis (EDA)

### Univariate Analysis

* Ride Status Distribution
* Requests by Hour
* Requests by Time Slot

### Bivariate Analysis

* Status vs Time Slot
* Pickup Point vs Status
* Hour vs Status

### Multivariate Analysis

* Time Slot vs Status (Stacked Bar Analysis)

### Heatmap Analysis

* Hour vs Ride Status Heatmap

---

## 🗄 SQL Analysis

SQL was used to perform structured analysis such as:

* Total ride requests by hour
* Cancellation trends by hour
* “No Cars Available” trends
* Pickup point demand comparison
* Time slot-wise demand and supply gaps
* Airport vs City performance analysis

---

## 📈 Key Insights

### 1. Peak Demand Hours

Ride requests were highest during early morning and evening hours, indicating office commute rush.

### 2. High Cancellation Periods

Cancellation rates were significantly higher during peak office hours due to driver unavailability.

### 3. No Cars Available

Airport pickup requests showed a high number of “No Cars Available” cases, especially during late-night and early morning hours.

### 4. Supply-Demand Gap

The major gap occurred when customer demand increased faster than driver availability.

---

## 💡 Business Recommendations

* Improve driver allocation during peak hours
* Increase driver availability near airport locations
* Introduce incentive-based driver scheduling
* Predict demand using historical ride patterns
* Reduce cancellations through better driver assignment strategies

---

## 🚀 Project Outcome

This project demonstrates practical skills in:

* Data Cleaning
* Feature Engineering
* Exploratory Data Analysis
* SQL Query Writing
* Data Visualization
* Business Insight Generation
* End-to-End Data Analytics Workflow

It reflects a strong understanding of solving real-world business problems using data analytics.

---

## 🔗 GitHub Repository

This repository contains:

* Jupyter Notebook (.ipynb)
* SQL Query File (.sql)
* Dataset (.csv / Excel)
* README Documentation

---

## 👩‍💻 Author

**Akshitha Elukapalli**

