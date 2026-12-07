# Week 3: Predictive Modeling for Demand Forecasting in Logistics

## 1. Project Overview

This project focuses on applying predictive analytics and machine learning techniques to historical supply chain data to forecast product demand.

The objective is to analyze historical order patterns, identify demand trends, develop forecasting models, and evaluate their performance to understand how predictive modeling can support logistics and inventory planning.

**Dataset:** DataCo Smart Supply Chain Dataset

**Tools and Technologies:**
- Python
- Google Colab / Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn

## 2. Project Objectives

- Analyze historical daily demand patterns.
- Identify trends and variations in demand over time.
- Perform feature engineering using date-based and lag-based variables.
- Develop models for overall daily demand forecasting.
- Develop forecasting models for selected product categories.
- Evaluate model performance using MAE and RMSE.
- Compare actual demand with predicted demand.

## 3. Folder Structure

```text
Week-3/
│
├── notebook/
│   └── Logistics_Data_Analytics_Week3.ipynb
│
├── visualizations/
│   ├── overall_daily_demand.png
│   ├── monthly_demand_trend.png
│   ├── weekly_demand_pattern.png
│   ├── monthly_seasonality.png
│   ├── yearwise_monthly_demand.png
│   ├── overall_actual_vs_predicted.png
│   ├── category_demand_trends.png
│   └── category_actual_vs_predicted.png
│
├── report/
│   └── Week3_Demand_Forecasting_Report.docx
│
└── README.md
```

## 4. Methodology

### A. Data Preparation
- Selected relevant order date, product category, and order quantity fields.
- Aggregated order quantities into daily demand.
- Checked date continuity and missing values.
- Prepared chronological training and testing datasets.

### B. Exploratory Data Analysis
- Analyzed daily, weekly, and monthly demand patterns.
- Examined demand trends across different years.
- Identified a significant structural change in the dataset around October 2017.

### C. Feature Engineering
Created features including:
- Day of Week
- Day of Month
- Month
- Lag 1
- Lag 7
- Rolling Mean (7 days)
- Time Index (for overall demand modeling)

Lag and rolling features were constructed to avoid using future information during model training.

### D. Predictive Modeling

Three approaches were evaluated:

1. Previous-Day Baseline
2. Linear Regression
3. Decision Tree Regression

A chronological train-test split was used to preserve the time order of observations.

### E. Model Evaluation

Models were evaluated using:

- **Mean Absolute Error (MAE):** Measures the average absolute difference between actual and predicted demand.
- **Root Mean Squared Error (RMSE):** Measures prediction error while giving greater weight to larger errors.

## 5. Overall Demand Forecasting Results

| Model | MAE | RMSE |
|---|---:|---:|
| Previous-Day Baseline | 18.05 | 34.16 |
| Seasonal Naive | 27.99 | 58.66 |
| Linear Regression | 170.28 | 214.16 |
| Decision Tree | 195.30 | 241.39 |

The Previous-Day Baseline achieved the lowest overall error across the complete test period.

However, performance varied considerably before and after the observed structural change in demand. Linear Regression performed better before the change, while the Previous-Day Baseline performed better afterward.

## 6. Category-Level Demand Forecasting

Forecasting was performed for the five highest-demand product categories:

- Cleats
- Women's Apparel
- Indoor/Outdoor Games
- Cardio Equipment
- Shop By Sport

Category-level forecasting was restricted to the period from January 2015 to September 2017 because the selected categories showed a sharp drop to zero in the subsequent dataset period.

Linear Regression achieved the lowest RMSE across all five selected categories.

The results indicate that category-level models performed better than the Previous-Day Baseline for the selected evaluation period.

## 7. Key Findings

- Daily demand showed considerable variation during the historical period.
- A major structural change was observed around October 2017.
- The cause of this change could not be established from the available dataset.
- The Previous-Day Baseline performed best for overall demand forecasting across the complete test period.
- Linear Regression performed best for category-level forecasting.
- Shop By Sport had the lowest prediction errors among the selected categories.
- Actual-versus-predicted visualizations showed that models captured general demand patterns but did not consistently capture sudden daily fluctuations.

## 8. Limitations

- The analysis is based on the historical DataCo dataset.
- The cause of the observed structural change remains unknown.
- Category-level forecasting covers only the five highest-demand categories.
- Category-level forecasting excludes the period after September 2017 due to the observed zero-demand pattern.
- The evaluation uses rolling one-step-ahead predictions, where the latest actual demand is available for lag-based features. This does not represent a fixed long-term forecast.
- Additional external variables and more advanced forecasting techniques may improve future results.

## 9. Conclusion

This project demonstrates how historical supply chain data can be used to analyze demand patterns and develop predictive models for logistics planning.

Both overall and category-level demand forecasting were successfully implemented and evaluated using baseline and machine learning approaches.

The results showed that the Previous-Day Baseline was the most effective model for overall demand forecasting across the complete test period, while Linear Regression provided the best category-level forecasting performance.

An important finding was the structural change in the dataset around October 2017, which significantly influenced overall model performance and required a separate evaluation approach for category-level forecasting.

The project highlights the importance of data quality, feature engineering, chronological model evaluation, and careful interpretation of forecasting results. It also demonstrates that a simpler baseline model can outperform more complex machine learning models when the underlying data contains abrupt changes.

Overall, this work provides a practical foundation for using predictive analytics to support demand estimation, inventory planning, and data-driven decision-making in logistics and supply chain management.

## 10. Deliverables

- Annotated Python notebook containing data preparation, analysis, feature engineering, model development, and evaluation.
- Eight visualizations illustrating demand patterns and forecasting performance.
- Detailed project report documenting methodology, results, findings, and limitations.
- README file summarizing the project and its conclusions.
