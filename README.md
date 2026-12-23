# Customer Churn Analysis | Python & Exploratory Data Analysis

**Understanding customer attrition patterns and identifying opportunities to improve customer retention.**

## 1. Project Overview

Customer churn is a significant business challenge for subscription-based companies. Customer attrition can impact recurring revenue, increase customer acquisition costs and affect long-term business growth.

This project explores customer-level telecommunications data to identify patterns associated with customer churn. Using Python and exploratory data analysis (EDA), the analysis examines how customer tenure, contract type, monthly charges and other customer attributes relate to churn behaviour.

The objective is to transform raw customer data into meaningful business observations that can support better customer retention decisions.

## 2. Business Objectives

The analysis focuses on answering the following business questions:

- What percentage of customers discontinue their services?
- Which contract categories demonstrate comparatively higher churn?
- How does customer tenure relate to churn behaviour?
- Is there an observable relationship between monthly charges and customer attrition?
- Which customer segments may require greater retention attention?
- What business actions could help improve customer retention?

## 3. Dataset Overview

The project uses the **Telco Customer Churn dataset**, containing 7,043 customer records and 21 variables.

The dataset includes information about customer demographics, subscribed services, account information and churn status.

| Data Category | Key Attributes |
|---|---|
| Customer Profile | Gender, Senior Citizen, Dependents |
| Subscription Details | Contract, Internet Service, Phone Service |
| Financial Information | Monthly Charges, Total Charges |
| Customer Lifecycle | Tenure |
| Target Variable | Churn |

The target variable, `Churn`, identifies whether a customer has discontinued the service.

## 4. Tools & Technologies

- **Programming Language:** Python
- **Data Manipulation:** Pandas, NumPy
- **Data Visualization:** Matplotlib, Seaborn
- **Development Environment:** Jupyter Notebook

## 5. Analytical Workflow

The project follows a structured data analysis process:

### 1. Data Understanding
- Examined dataset dimensions, columns and data types.
- Reviewed the distribution of numerical and categorical variables.
- Identified potential data quality issues.

### 2. Data Cleaning & Preprocessing
- Checked for missing values and duplicate customer records.
- Addressed data type inconsistencies.
- Converted relevant numerical fields into appropriate formats.
- Prepared the dataset for exploratory analysis.

### 3. Exploratory Data Analysis
- Analysed the overall distribution of customer churn.
- Compared churn patterns across contract categories.
- Explored the relationship between customer tenure and churn.
- Examined monthly charges in relation to customer attrition.
- Investigated churn across selected demographic and service-related attributes.

### 4. Business Interpretation
- Identified customer segments exhibiting comparatively higher churn.
- Examined patterns across subscription and customer lifecycle attributes.
- Translated analytical observations into potential customer retention opportunities.

## 6. Key Analytical Findings

The exploratory analysis highlights the following customer behaviour patterns:

**1. Contract Type and Customer Retention**

Month-to-month contract customers exhibit comparatively higher churn than customers with longer-term contracts. This indicates that customers without a longer-term commitment represent an important segment for retention monitoring.

**2. Customer Tenure and Churn**

Customers with shorter tenure demonstrate higher churn tendencies. This highlights the importance of the early customer lifecycle and the potential value of improving onboarding and initial customer engagement.

**3. Monthly Charges and Customer Attrition**

The analysis explores the relationship between monthly charges and churn, highlighting differences in customer attrition patterns across charging levels. Pricing and perceived service value are relevant areas for further investigation.

**4. Customer Demographics and Service Patterns**

Churn is also examined across demographic and service-related attributes. These comparisons provide additional context for understanding customer behaviour and identifying segments that may benefit from closer monitoring.

## 7. Business Recommendations

Based on the observed patterns, the following retention initiatives could be considered:

- **Early Customer Engagement:** Strengthen onboarding and engagement initiatives for customers during their initial subscription period.
- **Contract Retention Strategies:** Evaluate targeted incentives that encourage month-to-month customers to consider longer-term plans.
- **Pricing & Value Assessment:** Review plan suitability, pricing structures and perceived service value among customers with higher monthly charges.
- **Customer Segmentation:** Monitor churn across relevant customer groups to support more focused retention initiatives.
- **Continuous Monitoring:** Track churn-related indicators over time to identify changes in customer behaviour.

These recommendations represent potential business actions derived from exploratory observations and would require further validation before implementation.

## 8. Project Limitations & Future Scope

This project focuses on exploratory data analysis and identifying associations within the available customer dataset. It does not establish causal relationships or implement a predictive churn model.

Potential future enhancements include:

- Developing a machine learning model to predict customer churn.
- Performing customer segmentation to identify distinct behavioural groups.
- Conducting deeper cohort and retention analysis.
- Building an interactive dashboard to monitor customer churn KPIs.
- Evaluating retention strategies using additional customer and business data.

## 9. Repository Structure

```text
Customer-Churn-Analysis/
│
├── EDA.ipynb
├── WA_Fn-UseC_-Telco-Customer-Churn.csv
└── README.md
```

*The repository structure should reflect the actual filenames in the GitHub repository.*

## 10. Conclusion

This project demonstrates how Python-based exploratory data analysis can be used to investigate customer attrition, identify meaningful behavioural patterns and translate analytical observations into business-oriented retention recommendations.

It reflects a structured approach to data analytics: understanding the business problem, preparing the data, exploring customer behaviour and communicating insights that can support informed decision-making.

---

**Author:** Vanshita Das

**Areas of Interest:** Data Analytics | Business Analysis | Customer Analytics | Business Intelligence
