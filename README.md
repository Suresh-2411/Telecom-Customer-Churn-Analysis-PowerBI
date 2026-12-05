**📱 Telecom Customer Churn Analysis Dashboard | Power BI**

**📌 Project Overview**

The Telecom Customer Churn Analysis Dashboard is an interactive business intelligence project developed using Microsoft Power BI. This project focuses on analyzing customer churn behavior, customer retention, geographical distribution, calling patterns, service usage, and customer service interactions.

The dashboard provides insights into customer attrition patterns and helps identify customer characteristics and service-related factors associated with churn.

The objective is to transform telecommunications data into meaningful business insights and support data-driven customer retention strategies.

**Project Objectives**

- Analyze overall customer churn and retention.
- Identify customer groups with higher churn rates.
- Understand churn patterns across different states.
- Analyze the relationship between customer service calls and churn.
- Evaluate international and voicemail plan usage.
- Analyze day, evening, night, and international calling behavior.
- Explore relationships between calling minutes and charges.
- Understand customer account length and churn patterns.
- Support customer retention decisions through data-driven insights.

**Tools & Technologies**

- Microsoft Power BI
- Power Query
- DAX (Data Analysis Expressions)
- Microsoft Excel / CSV
- Data Modeling
- Data Visualization

**📈 Dashboard Features**

**1. Telecom Customer Churn Analysis**
- Total Customer Analysis
- Retained Customer Analysis
- Churned Customer Analysis
- Customer Churn Rate
- State-wise Churn Rate
- Retained vs. Churned Customer Distribution
- Area Code-wise Churn Analysis
- Churn Rate by Customer Service Calls
- Interactive State Slicer

**2. Correlated Attributes Analysis**
- Total Day Minutes vs. Total Day Charges
- Total Evening Minutes vs. Total Evening Charges
- Total Night Minutes vs. Total Night Charges
- Total International Minutes vs. International Charges

**3. Customer Behaviour Analysis**
- Churn Rate by Customer Service Calls
- Churn Rate by Total Evening Calls
- Churn Rate by Voicemail Messages
- Churn Rate by International Calls

**4. Customer Plan & Usage Analysis**
- Average Customer Service Calls by State
- Churn Rate by International Plan
- Churn Rate and Churned Customers by Voicemail Messages
- Customer Plan and Usage Comparison

**5. Geographical & Account Analysis**
- Geographical Churn Analysis by State
- State-wise Customer Distribution Map
- Churn Rate by Account Length
- Account Length-based Churn Analysis

**📊 Key Performance Indicators**

- Total Customers: 2,666
- Retained Customers: 2,278
- Churned Customers: 388
- Customer Churn Rate: 14.55% (approximately 0.15)

## **📁 Dataset Overview**

The project uses two CSV datasets: `train.csv` and `test.csv`.

**Dataset Details:**

| Dataset | Records | Columns | Description |
|---|---:|---:|---|
| train.csv | 2,666 | 20 | Customer information, usage patterns, service details, and churn status |
| test.csv | 667 | 20 | Additional customer information, usage patterns, service details, and churn status |
| **Total** | **3,333** | **20** | Combined customer records |

**Key Dataset Fields:**

- State
- Account Length
- Area Code
- International Plan
- Voice Mail Plan
- Number Vmail Messages
- Total Day Minutes
- Total Day Calls
- Total Day Charge
- Total Eve Minutes
- Total Eve Calls
- Total Eve Charge
- Total Night Minutes
- Total Night Calls
- Total Night Charge
- Total Intl Minutes
- Total Intl Calls
- Total Intl Charge
- Customer Service Calls
- Churn

**📌 Key Analytical Insights**

- Customer churn can be examined across different geographical states.
- Customer service call frequency provides an important dimension for understanding churn behavior.
- International plan subscribers can be compared with customers without international plans.
- Calling minutes and charges show strong positive relationships.
- Voicemail usage and international calling behavior can be explored against customer churn.
- Customer account length provides another dimension for examining churn patterns.

**🚀 How to Run the Project**

1. Download or clone the GitHub repository.
2. Open the `.pbix` file using Microsoft Power BI Desktop.
3. Update the CSV source file paths if required.
4. Refresh the dataset.
5. Navigate through the dashboard pages using the navigation arrows.
6. Use the state slicer and available interactive visuals to explore customer churn patterns.

**Key Learnings**

- Data cleaning and transformation using Power Query.
- Working with multiple CSV datasets.
- Data modeling and relationship management.
- Creating calculated measures using DAX.
- Analyzing customer churn and retention patterns.
- Evaluating customer calling behavior and service usage.
- Understanding customer service interactions.
- Performing geographical customer analysis.
- Exploring relationships between numerical attributes.
- Designing interactive Power BI dashboards.
- Converting telecommunications data into meaningful business insights.

**Dashboard Preview**

**1. Telecom Customer Churn Analysis**

![Telecom Customer Churn Analysis](Images/telecom-churn-overview.png)

**2. Correlated Attributes Analysis**

![Correlated Attributes Analysis](Images/correlated-attributes.png)

**3. Customer Behaviour Analysis**

![Customer Behaviour Analysis](Images/customer-behaviour-analysis.png)

**4. Customer Plan and Usage Analysis**

![Customer Plan and Usage Analysis](Images/customer-plan-usage.png)

**5. Geographical and Account Analysis**

![Geographical and Account Analysis](Images/geographical-account-analysis.png)

**👨‍💻 Author**

**Suresh Kumar A**
