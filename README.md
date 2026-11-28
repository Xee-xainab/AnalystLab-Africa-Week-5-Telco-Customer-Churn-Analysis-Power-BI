# 📊 Telco Customer Churn Analysis

## 📌 Project Overview

This project analyzes customer churn in a telecommunications company using **Power BI**, **Power Query**, and **DAX**. The objective is to identify the key factors influencing customer churn, uncover actionable business insights, and provide data-driven recommendations to improve customer retention.

This project was completed as part of the **Week 5 Business Analytics Case Study** during the **AnalystLab Africa Data Analytics Internship Program**.

---

## 🎯 Business Problem

Customer churn is a major challenge for telecommunication companies because retaining existing customers is more cost-effective than acquiring new ones. Understanding why customers leave enables businesses to improve customer satisfaction, strengthen retention strategies, and increase long-term profitability.

This project answers the following business questions:

- Why are customers leaving the company?
- Which customer segments are most likely to churn?
- What factors contribute most to customer churn?
- What strategies can reduce customer churn?

---

## 📂 Dataset Information

- **Dataset:** Telco Customer Churn Dataset
- **Source:** IBM Sample Dataset (Kaggle)
- **Total Records:** 7,043 Customers
- **Total Features:** 21 Columns

The dataset includes customer demographics, subscription details, billing information, contract type, internet services, payment methods, tenure, monthly charges, and customer churn status.

---

## 🛠️ Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)
- Microsoft Excel
- Microsoft PowerPoint
- Microsoft Word

---
## Data Preparation

- Checked for duplicates and missing values (no duplicate customers)
- Found 11 blank `TotalCharges` entries, all new customers with a tenure of 0 months
- Converted `SeniorCitizen` from 0/1 to No/Yes
- Grouped `tenure` into 12-month ranges and `MonthlyCharges` into bands ($0-20 to $101+)
- Calculated churn rate as churned customers divided by total customers

---
## Dashboard Overview

| Page | Content |
|------|---------|
| Executive Overview | KPIs plus churn by contract type, tenure, internet service and monthly charges |
| EDA | Churn distribution, churn rate by contract type and internet service, and churn by payment method, gender and senior citizens |
| Insights and Recommendations | Key takeaway, insights and recommendations |

## Key Metrics

| Total Customers | Churned | Retained | Churn Rate |
|:---:|:---:|:---:|:---:|
| 7,043 | 1,869 | 5,174 | 26.54% |

## Key Insights

- **Contract type:** Month-to-month customers churn at 42.71%, versus 11.27% for one-year and 2.83% for two-year contracts
- **Internet service:** Fiber optic customers churn at 41.89%, versus 18.96% for DSL and 7.40% for no internet
- **Tenure:** Customers in their first year (0-12 months) churn at 47.4%, and churn drops as tenure grows
- **Payment method:** Electronic check users churn at 45.29%, versus 15-19% for other methods
- **Senior citizens:** Seniors churn at 41.68%, versus 23.61% for non-seniors
- **Gender:** Females churn at 26.92% and males at 26.16%, so gender is not a churn driver
- **Monthly charges:** Churn rises from 8.84% ($0-20) to 37.02% ($81-100), then dips to 28.05% at $101+

## Recommendations

- Offer discounts to move month-to-month customers onto longer contracts
- Create onboarding and retention offers for first-year customers
- Review the pricing and service quality of Fiber Optic plans
- Encourage electronic check users to switch to automatic payment
- Design support and retention plans for senior citizens
- Offer loyalty discounts or bundled plans to customers paying $61-100
- Run proactive retention campaigns for high-risk customers

---

## 🎯 Skills Demonstrated

- Business Analytics
- Data Cleaning
- Data Transformation
- Exploratory Data Analysis (EDA)
- Data Visualization
- Dashboard Design
- KPI Development
- Business Intelligence
- Power Query
- DAX
- Power BI

---
## Files

- `Telco-Customer-Churn-Dataset.csv`: source dataset
- `Telco_Customer_Churn.pbix`: Power BI dashboard
- `Telco_Customer_Churn_Report.pdf`: project report
--- 

## 👩🏽‍💻 Author

**Danjuma Zainab**

Data Analytics Intern, AnalystLab Africa




