# Shipment Delay & Delivery Cost Analysis

## Project Overview
Shipment Delay & Delivery Cost Analysis is a Data Analytics project developed using Python and its data analysis libraries. The project analyzes 12,000 shipment records to identify delivery delays, evaluate shipping costs, compare carrier performance, and understand hub-wise and seasonal delivery patterns.

The main objective is to identify operational problems and generate data-driven recommendations to improve delivery efficiency and optimize transportation costs.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset Information
The dataset contains shipment-related information, including:

| Column | Description |
|---|---|
| Shipment_ID | Unique shipment identification |
| Shipment_Date | Date of shipment |
| Distance_KM | Total delivery distance |
| Carrier | Delivery service provider |
| Hub | Shipment processing location |
| Season | Shipment season |
| Delivery_Days | Actual delivery time |
| Expected_Days | Expected delivery time |
| Shipping_Cost | Total shipping cost |
| Shipment_Status | On Time or Delayed |

**Dataset Size:** 12,000 original shipment records.

*Note: The dataset is synthetically generated for educational and portfolio purposes.*

## Project Objectives
1. Analyze shipment delays and identify delay patterns.
2. Compare delivery performance across different carriers.
3. Identify hubs with higher shipping costs.
4. Analyze the relationship between distance and delivery time.
5. Evaluate seasonal shipment delays.
6. Identify opportunities to reduce delivery costs and improve efficiency.

## Project Workflow

### 1. Data Collection
- Imported shipment dataset using Pandas.
- Explored dataset structure and statistical information.

### 2. Data Cleaning
- Removed duplicate records.
- Handled missing values.
- Corrected inconsistent entries.
- Standardized categorical columns.
- Converted columns into appropriate data types.

### 3. Exploratory Data Analysis (EDA)
- Analyzed shipment delay patterns.
- Calculated average shipping costs.
- Compared carrier-wise performance.
- Evaluated hub-wise delivery efficiency.
- Analyzed seasonal trends.

### 4. Data Visualization
Created visualizations using Matplotlib and Seaborn:
- Carrier-wise delay analysis.
- Hub-wise shipping cost analysis.
- Distance vs. delivery time.
- Seasonal delay analysis.
- Correlation heatmap.

### 5. Business Insights
- Identified carriers with higher delay rates.
- Analyzed high-cost delivery hubs.
- Evaluated the impact of distance on delivery performance.
- Identified seasonal delivery challenges.
- Prepared recommendations for logistics optimization.

## Key Business Questions
1. What percentage of shipments are delayed?
2. Which carrier has the highest delay rate?
3. Which hub has the highest average shipping cost?
4. Does delivery distance affect delivery time?
5. Which season experiences the most shipment delays?
6. What is the average shipping cost for each carrier?

## Installation and Setup

**Step 1: Clone the repository**
```bash
git clone https://github.com/your-username/Shipment-Delay-Cost-Analysis.git
```

**Step 2: Navigate to the project folder**
```bash
cd Shipment-Delay-Cost-Analysis
```

**Step 3: Install required libraries**
```bash
pip install pandas numpy matplotlib seaborn jupyter
```

**Step 4: Launch Jupyter Notebook**
```bash
jupyter notebook
```

**Step 5:** Open `Shipment_Delay_Cost_Analysis.ipynb` and run all cells.

## Project Structure
```text
Shipment-Delay-Cost-Analysis/
│
├── shipment_data_raw.csv
├── Shipment_Delay_Cost_Analysis.ipynb
├── README.md
│
└── Output/
    ├── shipment_data_cleaned.csv
    ├── carrier_performance.csv
    ├── hub_performance.csv
    ├── seasonal_analysis.csv
    └── distance_analysis.csv
```

## Expected Outcomes
- Better understanding of shipment delay patterns.
- Improved carrier performance evaluation.
- Identification of high-cost delivery hubs.
- Data-driven recommendations for logistics efficiency.
- Insights to support delivery cost optimization.

**Domain:** Data Analytics

**Technologies:** Python | Pandas | NumPy | Matplotlib | Seaborn

---

