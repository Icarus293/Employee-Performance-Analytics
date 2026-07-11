# Employee Performance & Attrition Analytics

## 1. Project Overview

This project analyzes a large-scale simulated **Employee Performance Analytics** dataset that covers the full employee lifecycle from hiring to exit, combined with monthly performance records and business outcomes from 150 retail stores.

The main goal is to understand workforce patterns, evaluate employee performance, identify attrition risks, and connect HR metrics with store-level business performance.

The project includes:

- Data cleaning and preprocessing using Python
- Exploratory Data Analysis (EDA)
- HR performance and attrition analysis
- Store and business outcome analysis
- Logistic Regression model for employee attrition prediction
- Power BI dashboard design for Department and Store Business Performance reporting

---

## 2. Business Problem

Employee turnover is one of the most important challenges in workforce management. High attrition can increase recruitment costs, reduce team productivity, and affect store performance.

This project aims to answer the following business questions:

1. How many employees have left the company?
2. Which departments have the highest attrition rate?
3. How do salary, performance, satisfaction, training, and overtime relate to attrition?
4. Which departments have better employee performance?
5. Which employees are at higher risk of leaving?
6. Which stores generate the highest sales?
7. Which store types perform best?
8. How do business metrics such as NPS, waste percentage, and on-time delivery relate to sales performance?

---

## 3. Dataset Description

The dataset contains around **500,000 records** across multiple related tables.

### Main Tables

| Table | Description |
|---|---|
| `employees` | Employee demographic and job information |
| `stores` | Store information such as city and store type |
| `monthly_performance` | Monthly employee performance records |
| `role_kpis` | Role-based KPI and productivity data |
| `business_outcomes` | Store-level sales and operational performance |
| `Data_Dictionary` | Description of dataset fields |

---

## 4. Key Data Fields

### Employee Information

| Column | Description |
|---|---|
| `Employee_Id` | Unique employee identifier |
| `Full_Name` | Employee name |
| `Age` | Employee age |
| `Education_Level` | Highest education level |
| `Department` | Department where the employee works |
| `Job_Role` | Employee job role |
| `Job_Level` | Employee seniority level |
| `Employment_Type` | Full-time, part-time, or other employment type |
| `Base_Salary_Annual` | Annual base salary |
| `Hire_Date` | Employee hire date |
| `Exit_Date` | Employee exit date, if available |
| `Store_Id` | Store assigned to the employee |
| `Manager_Id` | Direct manager identifier |

### Monthly Performance

| Column | Description |
|---|---|
| `Year_Month` | Reporting month |
| `Performance_Rating` | Monthly performance score |
| `Training_Hours` | Number of training hours |
| `Overtime_Hours` | Number of overtime hours |
| `Absenteeism_Days` | Number of absent days |
| `Employee_Satisfaction` | Employee satisfaction score |
| `Engagement_Index` | Employee engagement score |
| `Manager_Evaluation` | Manager evaluation score |
| `Promotion_Flag` | Whether employee was promoted |
| `Salary_Increase_Flag` | Whether employee received salary increase |

### Business Outcomes

| Column | Description |
|---|---|
| `Sales_Target` | Target sales amount |
| `Sales_Actual` | Actual sales amount |
| `Customer_Satisfaction` | Customer satisfaction score |
| `Nps_Score` | Net Promoter Score |
| `Waste_Percentage` | Percentage of wasted goods |
| `On_Time_Delivery` | On-time delivery rate |

---

## 5. Data Preprocessing

The preprocessing steps include:

- Converted date columns into proper datetime format
- Created employee attrition target variable
- Handled missing manager information
- Created employee tenure features
- Created age group and salary band features
- Aggregated monthly performance records into employee-level features
- Aggregated business outcomes by store and department
- Merged employee, performance, KPI, store, and business data into one modeling dataset

### Created Features

| Feature | Description |
|---|---|
| `Attrition_Flag` | 1 if employee has exited, otherwise 0 |
| `Employee_Status` | Active or Exited |
| `Tenure_Years` | Number of years the employee worked |
| `Age_Group` | Age category |
| `Salary_Band` | Salary group |
| `Avg_Performance` | Average employee performance |
| `Avg_Satisfaction` | Average employee satisfaction |
| `Avg_Training_Hours` | Average training hours |
| `Avg_Overtime_Hours` | Average overtime hours |
| `Avg_Productivity` | Average productivity index |
| `Sales_Achievement` | Actual sales divided by target sales |

---

## 6. Exploratory Data Analysis

The EDA focuses on both HR and business performance.

### HR Analysis

- Employee distribution by department and job level
- Attrition rate by department
- Average salary by job level and department
- Performance trend over time
- Satisfaction level by department
- Relationship between training hours and performance
- Relationship between age and performance
- Top managers based on team performance
- Potential promotion candidates

### Business Analysis

- Top stores by sales
- Sales actual vs sales target
- Sales performance by store type
- NPS and customer satisfaction analysis
- Waste percentage and sales achievement relationship
- Store performance by city and department

---

## 7. Attrition Prediction Model

A **Logistic Regression** model was used to predict employee attrition.

### Why Logistic Regression?

The target variable is `Attrition_Flag`, which has two values:

- `0` = Active employee
- `1` = Exited employee

Since the goal is to predict whether an employee will leave or not, this is a **binary classification problem**. Logistic Regression is suitable because it predicts the probability of an employee belonging to the attrition group.

### Model Input Features

The model uses features such as:

- Age
- Department
- Job role
- Job level
- Employment type
- Salary
- Tenure
- Average performance
- Training hours
- Overtime hours
- Absenteeism
- Employee satisfaction
- Engagement index
- Manager evaluation
- Productivity index
- Store type
- Store-level business metrics

### Model Pipeline

The model pipeline includes:

1. Feature selection
2. Train-test split
3. Missing value handling
4. One-hot encoding for categorical variables
5. Standard scaling for numerical variables
6. Logistic Regression training
7. Model evaluation
8. Employee risk score generation

### Evaluation Metrics

The model was evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Confusion Matrix

Since attrition prediction focuses on identifying employees who may leave, **Recall** is especially important because the business wants to detect as many high-risk employees as possible.

---

## 8. Power BI Dashboard

The Power BI report focuses on two main pages:

### Page 1: Department Performance & Attrition

This page analyzes HR performance by department.

Main visuals:

- Total employees
- Attrition rate
- Average salary
- Average performance
- Attrition rate by department
- Performance by department
- Salary vs attrition rate
- Satisfaction vs attrition rate
- Active vs exited employees by department

### Page 2: Store & Business Performance

This page connects workforce and store-level business outcomes.

Main visuals:

- Total sales actual
- Total sales target
- Sales achievement rate
- Average NPS
- Average waste percentage
- Average on-time delivery
- Sales actual vs target by month
- Top stores by sales
- Sales by store type
- Waste percentage vs sales achievement
- Store performance table

---

## 9. Key Insights

Some major insights from the analysis include:

- Attrition is not evenly distributed across departments.
- Some departments show higher attrition risk and require closer HR attention.
- Employee satisfaction and engagement are important indicators for workforce stability.
- Training hours show a positive relationship with employee performance.
- Age has a weak relationship with employee performance, suggesting that performance depends more on work-related factors such as training, satisfaction, engagement, and management evaluation.
- Store performance varies by store type, city, and operational quality.
- Waste percentage, NPS, and on-time delivery help explain differences in store performance.
- Logistic Regression can provide an interpretable baseline model for identifying employees with high attrition risk.

---

## 10. Tools and Technologies

| Tool | Purpose |
|---|---|
| Python | Data cleaning, EDA, feature engineering, model building |
| Pandas | Data manipulation |
| NumPy | Numerical processing |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Machine learning pipeline and Logistic Regression |
| Power BI | Interactive dashboard and business reporting |
| Jupyter Notebook / Google Colab | Analysis and documentation |

---

## 11. Project Structure

```text
employee-performance-analytics/
│
├── data/
│   └── Employee Performance Dataset.xlsx
│
├── notebooks/
│   └── Project_HR_DA_DL.ipynb
│
├── outputs/
│   ├── cleaned_employees.csv
│   ├── cleaned_stores.csv
│   ├── cleaned_monthly_performance.csv
│   ├── cleaned_role_kpis.csv
│   ├── cleaned_business_outcomes.csv
│   ├── employee_model_dataset.csv
│   ├── attrition_risk_predictions.csv
│   ├── high_risk_employees.csv
│   ├── logistic_regression_model_metrics.csv
│   └── logistic_regression_feature_coefficients.csv
│
├── powerbi/
│   └── DASHBOARD_Employee_Performance_Report
│
└── README.md