# Logistics Data Analytics Internship

## About the Project
This repository contains my work and practical assignments completed during the Logistics Data Analytics Internship. The project focuses on analyzing logistics and supply chain data using Python and its data analysis libraries.

## Week 1: Data Collection and Cleaning Strategies

The first week's task focused on exploring, cleaning, transforming, and preparing the DataCo Smart Supply Chain Dataset for analysis.

### Objectives
- Understand the structure of logistics data.
- Identify and handle missing values.
- Check for duplicate records.
- Perform data type conversion.
- Calculate and validate shipping duration.
- Analyze delivery performance.
- Create visualizations to understand logistics data.

### Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab

### Key Findings
- Original dataset: 180,519 rows and 53 columns.
- Final cleaned dataset: 180,519 rows and 55 columns.
- Remaining missing values: 0.
- Duplicate rows: 0.
- Late deliveries: 57.28%.
- Early deliveries: 24.02%.
- On-time deliveries: 18.70%.

### Repository Structure
```text
Logistics-Data-Analytics-Internship/
│
├── Week-1/
│   ├── notebook/
│   ├── visualizations/
│   ├── report/
│   └── README.md
│
└── README.md
```

### Project Files
- **Notebook:** Contains the Python code and complete analysis.
- **Visualizations:** Contains charts generated during the analysis.
- **Report:** Contains the detailed Week 1 project report.

## Learning Outcomes
Through this project, I gained practical experience in data cleaning, preprocessing, feature engineering, data validation, exploratory data analysis, and data visualization.

---

# Week 2 – Exploratory Data Analysis (EDA)

## Project Overview
This week focuses on performing Exploratory Data Analysis (EDA) on the DataCo Smart Supply Chain Dataset. The objective is to understand the dataset, identify patterns and relationships between variables, and extract meaningful insights using Python.

## Tasks Completed
- Explored the cleaned dataset using Pandas.
- Generated descriptive statistics.
- Performed correlation analysis.
- Created a correlation heatmap.
- Created a histogram to understand shipping duration.
- Used a box plot to examine the distribution of shipping duration.
- Created scatter plots to study relationships between variables.
- Interpreted each visualization and documented the findings.

## Tools and Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Key Findings
- Shipping duration has a very strong positive correlation with actual shipping days (approximately 0.997).
- Shipping duration and scheduled difference show a positive relationship.
- Sales and shipping duration have almost no linear correlation (approximately 0.002).
- The visualizations help identify patterns in shipping performance and sales-related data.

## Project Files
- `notebook/` – Jupyter Notebook containing the analysis.
- `visualizations/` – Generated graphs and charts.
- `report/` – Detailed Week 2 project report.

## Conclusion
The analysis provided a better understanding of the supply chain dataset through statistical exploration and data visualization. It also helped develop practical skills in data analysis, interpretation, and presenting insights.

---

# Week 3 – Predictive Modeling for Demand Forecasting

## Project Overview
The third week's task focused on applying predictive analytics and machine learning techniques to historical supply chain data to forecast demand.

The objective was to analyze historical demand patterns, develop forecasting models, and evaluate their performance for both overall daily demand and selected product categories.

## Objectives
- Analyze historical daily demand.
- Identify weekly, monthly, and yearly demand patterns.
- Perform feature engineering for demand forecasting.
- Develop models for overall daily demand prediction.
- Perform category-level demand forecasting.
- Compare actual and predicted demand.
- Evaluate model performance using appropriate metrics.

## Tasks Completed

### 1. Overall Demand Analysis
- Aggregated order quantities into daily demand.
- Analyzed daily, weekly, and monthly demand patterns.
- Examined year-wise monthly demand trends.
- Identified a significant structural change in demand around October 2017.

### 2. Category-Level Demand Analysis
Selected the five highest-demand product categories:
- Cleats
- Women's Apparel
- Indoor/Outdoor Games
- Cardio Equipment
- Shop By Sport

Daily demand was calculated and analyzed separately for each selected category.

### 3. Feature Engineering
Created relevant features for predictive modeling:
- Day of Week
- Day of Month
- Month
- Lag 1
- Lag 7
- Rolling Mean (7 days)
- Time Index

### 4. Predictive Model Development
Implemented and compared the following approaches:
- Previous-Day Baseline
- Seasonal Naive Baseline
- Linear Regression
- Decision Tree Regression

A chronological train-test split was used to maintain the time order of observations.

### 5. Model Evaluation
Evaluated forecasting performance using:
- **Mean Absolute Error (MAE)**
- **Root Mean Squared Error (RMSE)**

Actual-versus-predicted visualizations were also created to understand model performance.

## Tools and Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Overall Demand Forecasting Results

| Model | MAE | RMSE |
|---|---:|---:|
| Previous-Day Baseline | 18.05 | 34.16 |
| Seasonal Naive | 27.99 | 58.66 |
| Linear Regression | 170.28 | 214.16 |
| Decision Tree | 195.30 | 241.39 |

The Previous-Day Baseline achieved the lowest overall prediction error across the complete test period.

## Category-Level Forecasting Findings
- Linear Regression achieved the lowest RMSE across all five selected categories.
- Shop By Sport recorded the lowest prediction errors among the selected categories.
- The models captured general demand patterns but did not consistently capture sudden daily fluctuations.

## Important Observation
A significant structural change was observed around October 2017, when overall daily demand dropped sharply. The selected category demand series also became zero during the subsequent period.

The reason for this change could not be established from the available dataset. Therefore, category-level forecasting was restricted to the period from January 2015 to September 2017.

## Project Files
- `notebook/` – Notebook containing data preparation, feature engineering, forecasting models, and evaluation.
- `visualizations/` – Graphs showing demand patterns and actual-versus-predicted results.
- `report/` – Detailed Week 3 report containing methodology, results, interpretations, and conclusions.
- `README.md` – Week 3 project documentation.

## Conclusion
This week's work demonstrated the application of predictive analytics to overall and category-level demand forecasting. The comparison showed that a simple Previous-Day Baseline performed better for overall demand across the complete test period, while Linear Regression provided the best category-level forecasting performance.

The analysis also highlighted the importance of identifying structural changes in historical data before developing and interpreting forecasting models.

---

# Overall Project Conclusion

Across the three weeks, this internship project covered the major stages of a practical data analytics workflow using the DataCo Smart Supply Chain Dataset.

- **Week 1:** Cleaned and prepared raw logistics data for analysis.
- **Week 2:** Explored the dataset through statistical analysis, correlation studies, and visualizations.
- **Week 3:** Applied feature engineering and predictive modeling techniques to forecast overall and category-level demand.

The project provided practical experience in Python-based data analysis, data preprocessing, exploratory data analysis, visualization, feature engineering, machine learning, model evaluation, and technical documentation.

One of the key learnings was that more complex models do not always outperform simpler baseline approaches. Understanding the data and evaluating models in the correct chronological context are essential for reliable forecasting.

**Overall, this project strengthened my understanding of how data analytics and predictive modeling can support logistics operations, demand estimation, inventory planning, and data-driven decision-making.**

---

**Internship Project:** Logistics Data Analytics  
**Dataset:** DataCo Smart Supply Chain Dataset  
**Project Duration:** 3 Weeks  
**Primary Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn

This repository will be updated with further internship tasks and projects.
