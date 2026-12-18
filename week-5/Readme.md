
# Simulation and Scenario Analysis of Logistics Delivery Operations Using Python

## Project Overview

This project focuses on applying Python-based simulation and scenario analysis to understand how different operating conditions can affect logistics demand and delivery performance.

Using the **DataCo Smart Supply Chain Dataset**, three logistics scenarios are simulated:

1. Normal Operations
2. High-Demand Operations
3. Traffic Disruption

The project uses historical supply-chain data along with hypothetical assumptions to examine possible changes in demand and delivery duration.

## Objectives

- Analyze historical logistics demand and delivery data.
- Establish a historical baseline for normal operations.
- Simulate high-demand conditions.
- Examine the potential impact of traffic-related delivery delays.
- Compare scenario outcomes using statistical analysis and visualizations.
- Understand how simulation can support logistics planning and decision-making.

## Dataset

**Dataset:** DataCo Smart Supply Chain Dataset

The original dataset contains:
- 180,519 records
- 53 columns

Seven relevant columns were selected for preparing the simulation dataset, including order date, item quantity, actual shipping duration, scheduled shipping duration, shipping mode, order region, and delivery status.

A separate DataFrame was created for analysis. The original CSV file was not modified.

### Historical Demand Analysis

The dataset contains 1,127 days of demand records.

A significant change in average daily demand was observed around October 2017:

| Period | Average Daily Demand |
|---|---:|
| January 2015 – September 2017 | 373.79 |
| October 2017 onward | 71.48 |

The reason for this change was not established. Therefore, January 2015 to September 2017 was selected as the historical reference period for the normal-demand simulation.

## Scenarios Implemented

### 1. Normal Operations

- Historical demand values from the reference period were randomly sampled.
- 30 observations were generated.
- This scenario represents the baseline operating condition.

**Average demand:** 381.57 units per day.

### 2. High-Demand Operations

- A hypothetical 25% increase was applied to normal-scenario demand.
- The scenario examines the effect of increased demand on demand volume.
- Delivery duration was held at the normal baseline; additional delays due to higher demand were not modelled.

**Average demand:** 476.93 units per day.

### 3. Traffic Disruption

- Historical delivery durations were randomly sampled.
- A hypothetical 30% probability of traffic disruption was assigned.
- Each disrupted delivery received an additional delay of 1–3 days.
- 30 delivery observations were simulated.

**Results:**
- Disrupted deliveries: 7 out of 30.
- Average normal delivery duration: 3.47 days.
- Average disrupted delivery duration: 3.90 days.

## Technologies Used

- **Python** – Programming and simulation
- **Pandas** – Data manipulation and analysis
- **NumPy** – Random sampling and numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization
- **Google Colab** – Development environment

## Results and Scenario Comparison

| Scenario | Average Demand | Average Delivery Time |
|---|---:|---:|
| Normal Operations | 381.57 | 3.47 days |
| High-Demand Operations | 476.93 | 3.47 days* |
| Traffic Disruption | 381.57 | 3.90 days |

*Delivery duration in the high-demand scenario is held at the normal baseline and is not independently simulated.*

### Key Findings

- Average demand increased by approximately **24.99%** under the high-demand scenario.
- Traffic disruption increased average delivery duration by **0.43 days**, approximately 10.3 hours.
- The maximum simulated delivery duration increased from 6 days to 9 days.
- Random simulation helps explore how hypothetical disruptions may affect logistics performance.

## Assumptions

1. January 2015 to September 2017 is used as the historical reference period.
2. High-demand operations are represented by a hypothetical 25% demand increase.
3. Traffic disruption is assigned a hypothetical probability of 30%.
4. Each disrupted delivery receives an additional delay of 1–3 days.
5. Each scenario contains 30 simulated observations.

## Limitations

- The simulation uses historical data and hypothetical assumptions.
- Only 30 observations are used per scenario.
- Warehouse capacity, vehicle availability, workforce constraints, and real-time traffic conditions are not modelled.
- The reason for the historical demand change around October 2017 is unknown.
- The high-demand scenario does not model additional delivery delays caused by increased demand.
- Results represent simulated scenarios, not actual future predictions.

## How to Run the Project

1. Open the notebook in Google Colab.
2. Upload or place the DataCo CSV dataset in your Google Drive.
3. Update the dataset path in the notebook if required.
4. Run the notebook cells sequentially.
5. Review the simulation results, statistical summaries, and visualizations.

## Project Structure

```text
Week-5-Logistics-Simulation/
│
├── Week_5_Logistics_Simulation.ipynb
├── README.md
└── Week_5_Logistics_Simulation_Report.docx
```

The dataset is not included in this project structure; it should be obtained separately and its path configured in the notebook.

## Conclusion

This project demonstrates the use of Python for logistics simulation and scenario analysis. By examining normal operations, increased demand, and traffic disruption, the project provides an understanding of how different operating conditions can influence demand and delivery performance.

The exercise highlights the importance of data analysis, statistical methods, and simulation in exploring operational uncertainty and supporting logistics planning.

---

**Project:** Week 5 – Logistics Data Analytics Internship  
**Project Title:** Simulation and Scenario Analysis of Logistics Delivery Operations Using Python

