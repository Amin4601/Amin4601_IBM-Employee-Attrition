# IBM HR Analytics – Employee Attrition Analysis

An end-to-end data analysis and machine learning project focused on understanding employee attrition using Python, Exploratory Data Analysis (EDA), and Machine Learning Model.

The project covers data exploration, data cleaning, feature engineering, exploratory analysis, machine learning model development, model evaluation, feature importance analysis, and business recommendations.

## 📌 Overview

Employee attrition is a major challenge for organizations because employee turnover can increase recruitment costs, training costs, and workload for existing employees.

The project analyzes employee data to understand the factors associated with employee attrition.

The main objective is to understand:

- Overall employee attrition patterns
- Attrition by job role
- Impact of overtime on attrition
- Relationship between income and attrition
- Job satisfaction and employee turnover
- Employee work experience
- Years at the company
- Other important factors related to employee attrition

The analysis helps identify meaningful employee patterns and generate actionable business recommendations.

## 📊 Dataset

The project uses the **IBM HR Analytics Employee Attrition Dataset**.

The dataset contains:

- **1,470 employee records**
- **35 columns**

### Key Features

**Employee Information**

- Age
- Gender
- Marital Status
- Education
- Department
- Job Role

**Job and Compensation Information**

- Monthly Income
- Job Level
- Daily Rate
- Hourly Rate
- Percent Salary Hike
- Stock Option Level

**Employee Experience**

- Total Working Years
- Years at Company
- Years in Current Role
- Years Since Last Promotion
- Years With Current Manager

**Employee Satisfaction and Work Environment**

- Job Satisfaction
- Environment Satisfaction
- Relationship Satisfaction
- Work-Life Balance
- Job Involvement
- OverTime

The target variable used for machine learning is:

| Attrition | Meaning |
|---|---|
| 0 | Employee Stayed |
| 1 | Employee Left |

## 🛠️ Tools & Technologies

- **Python** – Data cleaning, analysis, visualization, and machine learning
- **Pandas** – Data manipulation and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Scikit-learn** – Machine learning and model evaluation
- **Jupyter Notebook** – Data analysis and model development
- **Random Forest Classifier** – Employee attrition classification
- **GitHub** – Project documentation and version control

## 🔄 Project Workflow

### 1. Data Loading

The dataset was loaded into Python using Pandas.

Initial data exploration was performed using:

- `df.head()`
- `df.info()`
- `df.describe()`
- Missing value checks
- Duplicate value checks
- Summary statistics

### 2. Exploratory Data Analysis

EDA was performed to understand employee attrition patterns.

The analysis focused on:

- Overall attrition rate
- Attrition by overtime
- Attrition by job role
- Attrition by income
- Attrition by job satisfaction
- Attrition by work experience
- Attrition by years at the company
- Attrition by employee demographics

### 3. Data Cleaning

The dataset was prepared for analysis by:

- Checking for missing values
- Checking for duplicate records
- Reviewing data types
- Checking data consistency
- Preparing variables for analysis

### 4. Feature Engineering

New features were created to support Exploratory Data Analysis.

These included:

- `tenure_band`
- `experience_band`

Employees were grouped based on:

- Years at the company
- Total working experience

These features helped analyze attrition patterns across different employee experience and tenure groups.

### 5. Data Preparation for Machine Learning

Before training the machine learning model:

- Binary categorical variables were encoded
- Categorical variables were converted using dummy encoding
- Boolean values were converted into numerical values
- EDA-specific features such as `tenure_band` and `experience_band` were removed before model training
- Attrition was used as the target variable

The final dataset was prepared for machine learning.

## 📊 Key Insights

### 1. New Employees Show Higher Attrition

Employees with **0–2 years at the company had an attrition rate of approximately 29.8%**.

This suggests that employees in their early years at the organization are more likely to leave.

### 2. Less-Experienced Employees Have Higher Attrition

Employees with **0–5 years of total working experience had an attrition rate of approximately 28.8%**.

Attrition generally decreased as employees gained more work experience.

### 3. Overtime Is Associated With Higher Attrition

Employees working overtime showed higher attrition compared to employees who did not work overtime.

This suggests that workload and work-life balance may be important factors in employee retention.

### 4. Attrition Varies Across Job Roles

Employee attrition was not the same across all job roles.

Some job roles showed higher attrition rates, with **Sales Representatives** being one of the roles requiring special attention.

### 5. Income and Compensation Are Important Factors

Employees in lower income groups showed higher attrition patterns.

This suggests that compensation may play an important role in employee retention.

### 6. Employee Satisfaction Is Related to Attrition

Factors related to employee satisfaction showed relationships with attrition.

Improving employee satisfaction and engagement may help reduce employee turnover.

## 🤖 Machine Learning Model

A **Random Forest Classifier** was used to analyze employee attrition.

The machine learning model was trained as a binary classification model.

The two prediction classes were:

Prediction :
 0 - Employee Will Stay 
 1 - Employee Will Leave 

The dataset was divided into:

- **80% Training Data**
- **20% Testing Data**

## 🚀 Conclusion

This project demonstrates a complete data analysis and machine learning workflow for understanding employee attrition.

The analysis helped identify important patterns related to employee turnover, including overtime, job role, income, job satisfaction, work experience, and employee tenure.

The Random Forest model achieved an overall accuracy of approximately 85%. However, because of the imbalanced dataset and low recall for employees who left, the model is more useful for understanding attrition patterns and important factors than for making reliable individual employee predictions.

Overall, the project demonstrates practical skills in data cleaning, exploratory data analysis, data visualization, machine learning, model evaluation, feature importance analysis, and business storytelling.

---

## Source and attribution

This repository is a mirror of the project originally published by
[Aman-rauniyar](https://github.com/Aman-rauniyar/IBM-HR-Analytics-Employee-Attrition-Analysis).
The upstream MIT license and its original copyright notice are retained.
Please refer to the original repository for upstream history and authorship.
