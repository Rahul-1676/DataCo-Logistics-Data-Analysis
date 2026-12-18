# Week 6 – Integrated Logistics Data Science Project

## Reducing Late Deliveries Through Predictive Analytics and Logistics Optimization

## Project Overview

This project applies data science and machine learning techniques to the **DataCo Smart Supply Chain Dataset** to examine delivery-risk patterns and explore how predictive analytics can support logistics decision-making.

The project follows an end-to-end data science workflow, including data cleaning, exploratory data analysis, predictive modeling, model evaluation, feature importance analysis, threshold comparison, and risk-based delivery prioritization.

The project was developed using Python in Google Colab.

## Objectives

- Analyze historical supply chain and delivery-risk data.
- Identify delivery-risk patterns across shipping modes, regions, and order characteristics.
- Develop a machine learning model to predict delivery-risk labels.
- Evaluate model performance using classification metrics.
- Identify the most influential features affecting model predictions.
- Explore risk-based delivery prioritization.
- Provide actionable recommendations for logistics operations.

## Dataset

**Dataset:** DataCo Smart Supply Chain Dataset

- Original Records: 180,519
- Original Features: 53
- Selected Analytical Features: 12
- Target Variable: `Late_delivery_risk`

The analytical dataset includes order dates, scheduled shipment days, sales, discounts, product prices, shipping modes, regions, markets, product categories, and customer segments.

## Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

1. Data Loading and Inspection
2. Data Cleaning and Preprocessing
3. Exploratory Data Analysis (EDA)
4. Predictive Modeling using Random Forest Classifier
5. Model Evaluation
6. Feature Importance Analysis
7. Prediction Threshold Adjustment
8. Risk-Based Delivery Prioritization
9. Actionable Logistics Recommendations

## Key Results

### Model Performance

The Random Forest model achieved approximately **70.03% accuracy** at the default classification threshold of 0.50.

After adjusting the prediction threshold to 0.40, the results for the at-risk class were:

| Metric | Result |
|---|---:|
| Precision | 67.97% |
| Recall | 71.29% |
| F1-score | 69.59% |

### Important Features

The most influential features identified by the model were:

- Scheduled Shipment Days – 32.13%
- First Class Shipping – 26.57%
- Standard Class Shipping – 19.14%
- Second Class Shipping – 13.66%
- Same Day Shipping – 2.26%

### Risk-Based Prioritization

Using the adjusted prediction threshold of 0.40:

- High Priority Deliveries: 20,765
- Normal Priority Deliveries: 15,339
- At-risk label proportion in High Priority group: 67.97%
- At-risk label proportion in Normal Priority group: 37.05%

This demonstrates how predictive analytics can help identify groups of deliveries that may require additional monitoring.

## Business Recommendations

- Prioritize monitoring of deliveries with higher predicted risk.
- Review shipment schedules and identify possible logistics bottlenecks.
- Monitor delivery performance across different shipping modes and regions.
- Use predictive insights to support operational planning.
- Validate the proposed prioritization strategy using real-world delivery outcomes before implementation.

## Limitations and Future Scope

- The model predicts the dataset's existing `Late_delivery_risk` labels and does not independently establish future delivery delays.
- Observed relationships do not necessarily indicate causation.
- The model still misses some records labelled as at risk.
- Further validation using independently verified delivery outcomes is required.
- Future improvements may include time-based model validation, probability calibration, and real-world operational testing.

## Project Deliverables

- **Jupyter Notebook:** Complete data analysis, predictive modeling, evaluation, and visualizations.
- **Final Project Report:** Documentation of methodology, findings, results, recommendations, and limitations.

## Conclusion

This project demonstrates how data science and machine learning can be applied to supply chain analytics. By combining exploratory data analysis, predictive modeling, threshold adjustment, and risk-based prioritization, the project provides a foundation for better logistics monitoring and data-driven decision-making.

---

**Project Domain:** Data Science | Supply Chain Analytics | Logistics Optimization | Machine Learning
