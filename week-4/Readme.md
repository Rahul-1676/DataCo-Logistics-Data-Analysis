
# Supply Chain Network Optimization Using Python

## Project Overview

This project focuses on optimizing regional shipment allocation using data analytics and mathematical optimization.

Using the **DataCo Smart Supply Chain Dataset**, the project analyzes historical delivery performance across different geographical regions and shipping modes. An Integer Linear Programming (ILP) model is then developed to allocate customer orders while minimizing estimated late-delivery risk under hypothetical shipping capacity and budget constraints.

## Objectives

- Analyze historical supply chain and delivery data.
- Identify regional variations in late-delivery performance.
- Examine delivery risk across different shipping modes.
- Develop an optimization model for regional shipment allocation.
- Minimize estimated late-delivery exposure.
- Evaluate different capacity scenarios.
- Compare historical and optimized allocation strategies.

## Dataset

**Dataset:** DataCo Smart Supply Chain Dataset

The analysis uses historical order and delivery information, including:

- Order ID
- Order Region
- Shipping Mode
- Actual Shipping Days
- Scheduled Shipping Days
- Delivery Status
- Late Delivery Risk
- Order Quantity

**Data source:** DataCo Smart Supply Chain Dataset (publicly available dataset).

The original dataset contains 180,519 product-item records representing 65,752 unique orders.

For the optimization model, cancelled shipments are excluded, resulting in **62,897 completed orders** across **23 regions** and **4 shipping modes**.

> Note: The dataset is not included in this repository. Please obtain the dataset separately and configure its file path before running the notebook. The raw dataset contains sensitive customer-related fields and should not be uploaded publicly.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- HiGHS Optimization Solver
- Google Colab / Jupyter Notebook

## Project Workflow

### 1. Data Preparation
- Load and inspect the dataset.
- Check missing values and duplicate records.
- Prepare the data for analysis.

### 2. Exploratory Data Analysis
- Analyze delivery status distribution.
- Examine shipping-mode performance.
- Study regional delivery patterns.
- Explore relationships between delivery-related variables.

### 3. Regional Delivery Performance
- Calculate regional late-delivery rates.
- Compare delivery performance across shipping modes.
- Examine sample sizes for regional and shipping-mode combinations.

### 4. Optimization Model Development
An Integer Linear Programming model is developed using `scipy.optimize.milp()` with the HiGHS solver.

The model considers:
- Regional order demand.
- Shipping-mode capacity.
- Hypothetical transportation cost.
- Budget constraints.
- Historical late-delivery rates as estimated risk coefficients.

### 5. Scenario Analysis
Different shipping capacity scenarios are evaluated to understand their effects on estimated delivery risk and hypothetical transportation costs.

### 6. Visualization
The project includes analytical visualizations such as:
- Regional late-delivery rate heatmap.
- Historical versus optimized shipping allocation comparison.

## Optimization Results

The base optimization scenario produced the following results:

| Metric | Historical Allocation | Optimized Allocation |
|---|---:|---:|
| Estimated Late Orders | 36,048.15 | 30,885.88 |
| Estimated Late Rate | 57.31% | 49.11% |
| Hypothetical Cost Points | 669,900 | 641,548 |

### Key Outcomes

- Estimated late-delivery exposure decreased by approximately **14.32%**.
- Estimated late-delivery rate decreased by approximately **8.20 percentage points**.
- Hypothetical transportation cost decreased by approximately **4.23%**.
- All regional demand was allocated while satisfying the model's capacity and budget constraints.

These figures represent the model's estimated scenario outcomes, not guaranteed real-world improvements.

## Scenario Analysis

Three capacity scenarios were evaluated:

| Scenario | Estimated Late Rate | Hypothetical Cost |
|---|---:|---:|
| Base Capacity | 49.11% | 641,548 |
| Higher Same Day Capacity | 51.33% | 669,900 |
| Lower Same Day Capacity | 49.13% | 603,816 |

The results demonstrate how changes in shipping-mode capacity can affect estimated delivery risk and cost within the optimization model.

## Assumptions and Limitations

The dataset does not provide actual transportation costs, warehouse capacities, or alternative shipping-mode outcomes for individual orders.

Therefore:

- Transportation costs are hypothetical cost points.
- Shipping-mode capacities are scenario assumptions.
- Historical regional delivery rates are used as estimated risk coefficients.
- Historical associations do not establish that changing a shipping mode will cause the same delivery outcome.
- The historical allocation is used as a comparison reference; it does not satisfy every hypothetical capacity constraint.

The optimized allocation should be treated as a planning scenario rather than a ready-to-deploy operational solution.

## Future Scope

The project can be extended by incorporating:

- Actual transportation and fuel costs.
- Warehouse-level inventory and capacity.
- Route distances and delivery times.
- Carrier availability and operational constraints.
- Predictive delivery-time models.
- Real-time supply chain monitoring.

## Repository Structure

```text
supply-chain-network-optimization/
│
├── Supply_Chain_Network_Optimization.ipynb
├── README.md
├── requirements.txt
│
└── visualizations/
    ├── regional_late_rate_heatmap.png
    └── optimization_comparison.png
```

## How to Run

1. Clone or download this repository.
2. Install the required Python libraries.
3. Download the DataCo Smart Supply Chain Dataset separately.
4. Update the dataset file path in the notebook.
5. Run the notebook cells sequentially.
6. Review the analysis, optimization results, and visualizations.

## Conclusion

This project demonstrates how Python-based data analytics and Integer Linear Programming can be used to study supply chain delivery performance and explore optimized shipment allocation strategies.

It combines historical data analysis, mathematical optimization, and scenario evaluation to support data-driven supply chain planning.

---

**Project Focus:** Supply Chain Analytics | Operations Research | Integer Linear Programming | Python Optimization
