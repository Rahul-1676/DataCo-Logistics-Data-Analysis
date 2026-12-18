# Logistics Data Analytics Internship

## About the Project

This repository contains my work, practical assignments, and project implementations completed during the **Logistics Data Analytics Internship**.

The internship focuses on analyzing logistics and supply chain data using Python and its data analysis, visualization, machine learning, optimization, and simulation libraries.

The project uses the **DataCo Smart Supply Chain Dataset** to explore different aspects of supply chain operations, including data cleaning, exploratory data analysis, demand forecasting, predictive modeling, supply chain network optimization, logistics simulation, and integrated data science applications.

Across six weeks, different analytical techniques were applied to understand supply chain operations, identify patterns, develop predictive models, optimize shipment allocation, simulate different logistics operating conditions, and explore risk-based delivery prioritization.

---

# Week 1: Data Collection and Cleaning Strategies

## Project Overview

The first week's task focused on exploring, cleaning, transforming, and preparing the DataCo Smart Supply Chain Dataset for analysis.

## Objectives

- Understand the structure of logistics data.
- Identify and handle missing values.
- Check for duplicate records.
- Perform data type conversion.
- Calculate and validate shipping duration.
- Analyze delivery performance.
- Create visualizations to understand logistics data.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook / Google Colab

## Key Findings

- Original dataset: 180,519 rows and 53 columns.
- Final cleaned dataset: 180,519 rows and 55 columns.
- Remaining missing values: 0.
- Duplicate rows: 0.
- Late deliveries: 57.28%.
- Early deliveries: 24.02%.
- On-time deliveries: 18.70%.

## Repository Structure

```text
Week-1/
├── notebook/
├── visualizations/
├── report/
└── README.md
```

## Project Files

- **Notebook:** Contains the Python code and complete analysis.
- **Visualizations:** Contains charts generated during the analysis.
- **Report:** Contains the detailed Week 1 project report.

## Learning Outcomes

Through this project, I gained practical experience in data cleaning, preprocessing, feature engineering, data validation, exploratory data analysis, and data visualization.

---

# Week 2: Exploratory Data Analysis (EDA)

## Project Overview

The second week's task focused on performing Exploratory Data Analysis (EDA) on the DataCo Smart Supply Chain Dataset.

The objective was to understand the dataset, identify patterns and relationships between variables, and extract meaningful insights using Python.

## Tasks Completed

- Explored the cleaned dataset using Pandas.
- Generated descriptive statistics.
- Performed correlation analysis.
- Created a correlation heatmap.
- Created a histogram to understand shipping duration.
- Used a box plot to examine the distribution of shipping duration.
- Created scatter plots to study relationships between variables.
- Interpreted visualizations and documented the findings.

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
- The visualizations helped identify patterns in shipping performance and sales-related data.

## Project Files

- **notebook/** – Jupyter Notebook containing the analysis.
- **visualizations/** – Generated graphs and charts.
- **report/** – Detailed Week 2 project report.

## Conclusion

The analysis provided a better understanding of the supply chain dataset through statistical exploration and data visualization. It also helped develop practical skills in data analysis, interpretation, and presenting insights.

---

# Week 3: Predictive Modeling for Demand Forecasting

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

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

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

- **notebook/** – Notebook containing data preparation, feature engineering, forecasting models, and evaluation.
- **visualizations/** – Graphs showing demand patterns and actual-versus-predicted results.
- **report/** – Detailed Week 3 report containing methodology, results, interpretations, and conclusions.

## Conclusion

This week's work demonstrated the application of predictive analytics to overall and category-level demand forecasting.

The comparison showed that a simple Previous-Day Baseline performed better for overall demand across the complete test period, while Linear Regression provided the best category-level forecasting performance.

The analysis also highlighted the importance of identifying structural changes in historical data before developing and interpreting forecasting models.

---

# Week 4: Supply Chain Network Optimization Using Python

## Project Overview

The fourth week's task focused on optimizing supply chain shipment allocation using data analytics and mathematical optimization techniques.

Using the DataCo Smart Supply Chain Dataset, the project analyzes historical delivery performance across different geographical regions and shipping modes.

An Integer Linear Programming (ILP) model was developed to allocate completed customer orders while minimizing estimated late-delivery risk under shipping capacity and budget constraints.

## Objectives

- Analyze historical delivery performance across different regions and shipping modes.
- Calculate regional demand for completed orders.
- Identify shipping modes with different historical late-delivery rates.
- Develop an Integer Linear Programming optimization model.
- Optimize regional shipment allocation while satisfying demand.
- Consider shipping capacity and transportation cost constraints.
- Compare historical and optimized allocation strategies.
- Perform scenario analysis to evaluate changes in shipping capacity.

## Tasks Completed

### 1. Regional Demand Analysis

- Aggregated product-item records into unique customer orders.
- Excluded cancelled shipments from the optimization dataset.
- Calculated completed-order demand across 23 geographical regions.
- Analyzed historical shipping-mode allocation.

### 2. Shipping Mode Performance Analysis

- Calculated late-delivery rates for different shipping modes.
- Examined delivery performance across geographical regions.
- Created a regional late-delivery rate matrix.
- Compared historical delivery patterns across shipping modes.

### 3. Optimization Model Development

Developed an Integer Linear Programming model with the following components:

**Decision Variables:**

Number of orders assigned to each shipping mode in each region.

**Objective Function:**

Minimize estimated late-delivery exposure using historical regional late-delivery rates.

**Constraints:**

- Fulfill demand in every region.
- Respect shipping-mode capacity limits.
- Stay within the assumed transportation budget.
- Maintain non-negative integer shipment allocations.

### 4. Optimization Implementation

- Implemented the optimization model using `scipy.optimize.milp()`.
- Used the HiGHS optimization solver.
- Generated an optimized shipment allocation across 23 regions and four shipping modes.
- Verified the optimization result and constraint feasibility.

### 5. Scenario Analysis

Evaluated different shipping capacity scenarios:

- Base capacity scenario.
- Higher Same Day capacity scenario.
- Lower Same Day capacity scenario.

Compared their estimated late-delivery rates and hypothetical transportation costs.

### 6. Data Visualization

Created visualizations to understand the optimization results:

- Regional late-delivery rate heatmap.
- Historical versus optimized shipping allocation comparison.

## Tools and Libraries

- Python
- Pandas
- NumPy
- SciPy
- HiGHS Optimization Solver
- Matplotlib
- Seaborn
- Google Colab

## Optimization Results

The optimization model covered 62,897 completed orders across 23 regions and four shipping modes.

| Metric | Historical Allocation | Optimized Allocation |
|---|---:|---:|
| Estimated Late Orders | 36,048.15 | 30,885.88 |
| Estimated Late Rate | 57.31% | 49.11% |
| Hypothetical Cost Points | 669,900 | 641,548 |

## Key Findings

- Estimated late-delivery exposure decreased by approximately 14.32%.
- Estimated late-delivery rate decreased by 8.20 percentage points.
- Hypothetical transportation cost decreased by approximately 4.23%.
- The optimized allocation fulfilled regional demand while satisfying the model's assumed capacity and budget constraints.

## Scenario Analysis Results

| Scenario | Estimated Late Rate | Hypothetical Cost |
|---|---:|---:|
| Base Capacity | 49.11% | 641,548 |
| Higher Same Day Capacity | 51.33% | 669,900 |
| Lower Same Day Capacity | 49.13% | 603,816 |

The scenario analysis showed that increasing the capacity of a particular shipping mode does not necessarily reduce estimated late-delivery risk. The outcome depends on the combined capacity, cost, and historical risk assumptions.

## Important Assumptions and Limitations

- The dataset does not provide actual transportation costs or operational shipping capacities.
- Shipping costs and capacity limits were introduced as hypothetical assumptions for the optimization model.
- Historical regional late-delivery rates were used as estimated risk coefficients.
- Historical associations do not establish that changing a shipping mode will cause the same delivery outcome.
- The historical allocation was used as a comparison reference and does not satisfy all the hypothetical capacity constraints.

Therefore, the optimization results represent a planning scenario rather than guaranteed real-world improvements.

## Project Files

- **notebook/** – Notebook containing regional analysis, optimization model implementation, and scenario analysis.
- **visualizations/** – Heatmap and historical-versus-optimized allocation charts.
- **report/** – Detailed Week 4 project report.
- **README.md** – Week 4 project documentation.

## Conclusion

This week's project demonstrated how data analytics and Integer Linear Programming can be applied to supply chain network optimization.

The model explored how completed customer orders could be allocated across different shipping modes while considering regional demand, hypothetical shipping capacities, estimated delivery risk, and transportation costs.

The results showed a reduction in estimated late-delivery exposure and hypothetical cost compared with the historical allocation reference. The project also highlighted the importance of mathematical optimization, scenario analysis, and clearly defined assumptions when developing data-driven supply chain solutions.

---

# Week 5: Simulation and Scenario Analysis of Logistics Delivery Operations Using Python

## Project Overview

The fifth week's task focused on applying Python-based simulation and scenario analysis to understand how different operating conditions may affect logistics demand and delivery performance.

Using the DataCo Smart Supply Chain Dataset, three scenarios were developed:

1. Normal Operations
2. High-Demand Operations
3. Traffic Disruption

The project uses historical supply chain data along with hypothetical assumptions to simulate different operating conditions and compare their potential effects on logistics operations.

## Objectives

- Analyze historical logistics demand and delivery data.
- Establish a historical baseline for normal operating conditions.
- Simulate high-demand operating conditions.
- Examine the potential impact of traffic-related delivery delays.
- Compare scenario outcomes using statistical analysis.
- Create visualizations to communicate simulation results.
- Understand how simulation can support logistics planning and decision-making.

## Tasks Completed

### 1. Data Preparation

- Loaded the original DataCo Smart Supply Chain Dataset.
- Selected seven relevant columns for the simulation dataset.
- Converted the order date column into datetime format.
- Checked for missing values in the selected columns.
- Created a separate simulation DataFrame without modifying the original CSV file.

### 2. Historical Demand Analysis

- Aggregated order item quantities into daily demand.
- Analyzed historical demand across 1,127 days.
- Identified a significant change in average daily demand around October 2017.
- Selected January 2015 to September 2017 as the historical reference period for normal-demand simulation.

### 3. Normal Operations Simulation

- Randomly sampled 30 daily demand observations from the historical reference period.
- Used the sampled demand values to represent normal operating conditions.
- Calculated average, minimum, maximum, and standard deviation.

**Average Demand:** 381.57 units per day.

### 4. High-Demand Operations Simulation

- Applied a hypothetical 25% increase to the normal-scenario demand values.
- Generated 30 high-demand observations.
- Compared the simulated demand with normal operations.

**Average Demand:** 476.93 units per day.

### 5. Traffic Disruption Simulation

- Randomly sampled 30 historical delivery-duration observations.
- Assigned a hypothetical 30% probability of traffic disruption.
- Added a random delay of 1–3 days to disrupted deliveries.
- Compared normal and disrupted delivery durations.

**Results:**

- Simulated deliveries: 30.
- Disrupted deliveries: 7.
- Average normal delivery duration: 3.47 days.
- Average disrupted delivery duration: 3.90 days.

### 6. Statistical Analysis and Visualization

- Generated descriptive statistical summaries.
- Compared average demand across scenarios.
- Compared delivery duration under normal and traffic-disruption conditions.
- Calculated percentage increase in demand.
- Calculated additional average delivery time.
- Created comparative charts to visualize scenario outcomes.

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Google Colab

## Results and Scenario Comparison

| Scenario | Average Demand | Average Delivery Time |
|---|---:|---:|
| Normal Operations | 381.57 | 3.47 days |
| High-Demand Operations | 476.93 | 3.47 days* |
| Traffic Disruption | 381.57 | 3.90 days |

*Delivery duration in the high-demand scenario is held at the normal baseline. Additional delivery delays caused by increased demand were not modelled.*

## Key Findings

- Average demand increased by approximately 24.99% under the high-demand scenario.
- Traffic disruption increased average delivery duration by 0.43 days, approximately 10.3 hours.
- Seven out of 30 simulated deliveries were affected by the randomly assigned disruption condition.
- The maximum simulated delivery duration increased from 6 days to 9 days.
- Scenario analysis helps explore how hypothetical operational disruptions may affect logistics performance.

## Assumptions and Limitations

**Assumptions:**

- January 2015 to September 2017 is used as the historical reference period.
- High-demand operations are represented by a hypothetical 25% increase in demand.
- Traffic disruption is assigned a hypothetical probability of 30%.
- Each disrupted delivery receives an additional delay of 1–3 days.
- Each scenario uses 30 simulated observations.

**Limitations:**

- The simulation combines historical observations with hypothetical assumptions.
- Only 30 observations are used per scenario.
- Warehouse capacity, vehicle availability, workforce constraints, and real-time traffic conditions are not modelled.
- The reason for the historical demand change around October 2017 is unknown.
- The high-demand scenario does not model additional delivery delays caused by increased demand.
- Results represent simulated scenarios, not actual future predictions or operational guarantees.

## Project Files

- **notebook/** – Notebook containing data preparation, historical demand analysis, scenario simulation, statistical analysis, and visualizations.
- **visualizations/** – Charts comparing demand and delivery performance across scenarios.
- **report/** – Detailed Week 5 project report.
- **README.md** – Project documentation.

## Conclusion

This week's project demonstrated how Python can be used to perform simulation and scenario analysis for logistics operations.

By examining normal operations, increased demand, and traffic disruption, the project provided an understanding of how different operating conditions can influence demand and delivery performance.

The results showed an approximately 24.99% increase in average demand under the high-demand scenario and an additional 0.43 days in average delivery duration under traffic disruption.

The project highlighted the importance of simulation, statistical analysis, and clearly defined assumptions in understanding operational uncertainty and supporting logistics planning.

---

# Week 6: Integrated Logistics Data Science Project

## Project Title

**Reducing Late Deliveries Through Predictive Analytics and Logistics Optimization**

## Project Overview

The sixth week's task focused on integrating the concepts and techniques learned throughout the internship into a comprehensive data science project.

The project uses the DataCo Smart Supply Chain Dataset to analyze delivery-risk patterns, develop a predictive model, evaluate its performance, and explore risk-based delivery prioritization.

The objective was to demonstrate how data cleaning, exploratory data analysis, machine learning, and analytical decision-making can be combined to support logistics operations.

## Objectives

- Integrate data cleaning and preprocessing techniques.
- Perform exploratory analysis of delivery-risk patterns.
- Identify important factors associated with delivery risk.
- Develop a machine learning model for delivery-risk classification.
- Evaluate model performance using classification metrics.
- Analyze feature importance.
- Adjust prediction thresholds to improve at-risk detection.
- Develop a risk-based delivery prioritization strategy.
- Provide actionable recommendations for logistics monitoring.

## Tasks Completed

### 1. Data Loading and Preparation

- Loaded the original DataCo Smart Supply Chain Dataset.
- Inspected dataset structure, missing values, and duplicate records.
- Selected 12 relevant analytical columns.
- Converted the order date into datetime format.
- Prepared a separate analytical DataFrame.
- Created additional date-based features for predictive modeling.

**Dataset Details:**

- Original dataset: 180,519 rows and 53 columns.
- Analytical dataset: 180,519 rows and 12 columns.
- Missing values in analytical dataset: 0.
- Duplicate records in analytical dataset: 0.

### 2. Exploratory Data Analysis (EDA)

Analyzed delivery-risk patterns across different dimensions:

- Delivery-risk label distribution.
- Shipping mode.
- Geographical regions.
- Monthly trends.
- Order item quantity.

**Key Findings:**

- Records labelled at risk: 98,977 (54.83%).
- Records not labelled at risk: 81,542 (45.17%).
- First Class shipping showed a 95.32% risk-label proportion.
- Second Class shipping showed a 76.63% risk-label proportion.
- Same Day shipping showed a 45.74% risk-label proportion.
- Standard Class shipping showed a 38.07% risk-label proportion.
- Order quantity showed nearly identical average values across the two risk-label groups.

### 3. Predictive Modeling

Developed a Random Forest Classification model using Scikit-learn.

**Model Configuration:**

- Algorithm: Random Forest Classifier.
- Number of estimators: 30.
- Maximum depth: 12.
- Minimum samples per leaf: 5.
- Class weighting: Balanced.
- Training-test split: 80:20.
- Random state: 42.
- Stratified sampling was used to maintain the target-class distribution.

### 4. Model Evaluation

Evaluated the model using:

- Accuracy.
- Precision.
- Recall.
- F1-score.
- Confusion Matrix.

**Model Accuracy at Default Threshold: 70.03%.**

The classification report showed:

| Metric | Class 0 | Class 1 |
|---|---:|---:|
| Precision | 0.62 | 0.83 |
| Recall | 0.85 | 0.57 |
| F1-score | 0.72 | 0.68 |

The model performed better at identifying records not labelled at risk than records labelled at risk.

### 5. Feature Importance Analysis

Analyzed the contribution of different input variables to the Random Forest model's predictions.

**Top Five Features:**

| Feature | Importance |
|---|---:|
| Scheduled Shipment Days | 32.13% |
| First Class Shipping | 26.57% |
| Standard Class Shipping | 19.14% |
| Second Class Shipping | 13.66% |
| Same Day Shipping | 2.26% |

The results showed that scheduled shipment days and shipping mode were the most influential features in the model.

### 6. Prediction Threshold Analysis

Compared the default prediction threshold of 0.50 with an adjusted threshold of 0.40.

The objective was to identify a larger proportion of records labelled at risk.

**Results:**

| Metric | Threshold 0.50 | Threshold 0.40 |
|---|---:|---:|
| Precision (Class 1) | 83.00% | 67.97% |
| Recall (Class 1) | 57.00% | 71.29% |
| F1-score (Class 1) | 68.00% | 69.59% |

Lowering the threshold improved recall by approximately 14.29 percentage points, allowing the model to identify more records labelled at risk.

The adjusted threshold was selected for further prioritization analysis.

### 7. Risk-Based Delivery Prioritization

Used the adjusted model predictions to classify test records into two categories:

- High Priority.
- Normal Priority.

**Priority Distribution:**

| Priority Group | Number of Records |
|---|---:|
| High Priority | 20,765 |
| Normal Priority | 15,339 |

**Actual Dataset Risk-Label Proportion:**

| Priority Group | At-Risk Proportion |
|---|---:|
| High Priority | 67.97% |
| Normal Priority | 37.05% |

The high-priority group contained a larger proportion of records labelled at risk, indicating that model predictions can help distinguish groups requiring different levels of monitoring attention.

### 8. Data Visualization and Recommendations

Created visualizations to communicate:

- Delivery-risk distribution.
- Shipping-mode risk patterns.
- Regional delivery-risk patterns.
- Monthly risk trends.
- Feature importance.
- Model performance.
- At-risk proportions across priority groups.

Developed recommendations for shipment monitoring, scheduling, regional performance analysis, and operational planning.

## Tools and Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Key Findings

- The Random Forest model achieved 70.03% accuracy at the default threshold.
- Adjusting the threshold to 0.40 increased recall for the at-risk class to 71.29%.
- Scheduled shipment days and shipping mode were the most influential model features.
- The high-priority group had a 67.97% at-risk label proportion compared with 37.05% in the normal-priority group.
- Predictive analytics can support the identification and monitoring of potentially risky deliveries.

## Important Assumptions and Limitations

- The model predicts the dataset's existing `Late_delivery_risk` labels.
- It does not independently establish actual future delivery delays.
- Feature importance indicates how the model uses its inputs and does not establish causation.
- The threshold comparison is exploratory and requires further validation.
- The prioritization strategy is a proposed analytical approach, not a tested real-world intervention.
- Independent delivery outcomes and operational testing are necessary before claiming actual reductions in late deliveries.

## Project Files

- **notebook/** – Notebook containing data preparation, exploratory analysis, predictive modeling, model evaluation, feature importance, threshold adjustment, prioritization, and visualizations.
- **visualizations/** – Charts generated during the integrated analysis.
- **report/** – Final Week 6 project report documenting methodology, findings, results, limitations, and recommendations.
- **README.md** – Project documentation.

## Conclusion

This week's project demonstrated how multiple data science techniques can be integrated to analyze delivery-risk patterns and support logistics decision-making.

The Random Forest model achieved 70.03% accuracy, while threshold adjustment improved recall for the at-risk class to 71.29%. The resulting risk-based prioritization approach separated test records into groups with different proportions of the existing risk label.

The project provided practical experience in integrating exploratory data analysis, predictive modeling, model evaluation, feature importance, and risk-based prioritization into a single analytical workflow.

---

# Overall Project Conclusion

Across six weeks, this internship project covered different stages of a practical logistics and supply chain analytics workflow using the DataCo Smart Supply Chain Dataset.

**Week 1:** Cleaned and prepared raw logistics data for analysis.

**Week 2:** Explored the dataset through statistical analysis, correlation studies, and visualizations.

**Week 3:** Applied feature engineering and predictive modeling techniques to forecast overall and category-level demand.

**Week 4:** Developed an Integer Linear Programming model to optimize regional shipment allocation while considering delivery risk, shipping capacity, and hypothetical transportation costs.

**Week 5:** Applied Python-based simulation and scenario analysis to examine the potential impact of increased demand and traffic disruption on logistics operations.

**Week 6:** Integrated data science techniques to analyze delivery-risk patterns, develop a Random Forest classification model, evaluate model performance, and explore risk-based delivery prioritization.

## Key Learning Outcomes

The internship provided practical experience in:

- Python-based data analysis.
- Data cleaning and preprocessing.
- Exploratory Data Analysis (EDA).
- Data visualization.
- Feature engineering.
- Predictive modeling and demand forecasting.
- Machine learning model evaluation.
- Mathematical optimization.
- Integer Linear Programming.
- Simulation and scenario analysis.
- Risk-based prioritization.
- Statistical interpretation.
- Technical documentation.

One of the key learnings was that more complex models do not always outperform simpler baseline approaches. Understanding the data, evaluating models in the correct chronological context, and defining realistic constraints are essential for reliable analytical results.

Another important learning was that historical data, mathematical models, and simulations must be interpreted carefully. Hypothetical assumptions and limitations should be clearly documented before using analytical results for operational decisions.

Overall, this internship strengthened my understanding of how data analytics, predictive modeling, mathematical optimization, and simulation can support logistics operations, demand forecasting, shipment allocation, and data-driven decision-making.

---

# Internship Information

| Detail | Description |
|---|---|
| Internship | Logistics Data Analytics Internship |
| Project Duration | 6 Weeks |
| Dataset | DataCo Smart Supply Chain Dataset |
| Primary Language | Python |
| Development Environment | Google Colab |
| Data Analysis | Pandas, NumPy |
| Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Optimization | SciPy, HiGHS Optimization Solver |
| Simulation | NumPy, Pandas |

---

**This repository documents my learning journey, technical development, and practical project work throughout the Logistics Data Analytics Internship.**

It demonstrates the application of Python, data analytics, machine learning, optimization, and simulation techniques to supply chain and logistics-related problems.
