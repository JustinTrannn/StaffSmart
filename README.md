
<div align="center">

# ☕ StaffSmart

### Restaurant Demand Forecasting & Staffing Optimization System

*Transforming historical transaction data into actionable staffing decisions through machine learning and predictive analytics.*

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-In_Development-orange?style=for-the-badge)

</div>

---

## 📌 Project Overview

StaffSmart is an end-to-end data science project designed to help restaurants and coffee shops make smarter staffing decisions through demand forecasting and workforce optimization.

The system aims to leverage historical transaction data, external API data, and machine learning to predict hourly demand and recommend staffing levels based on expected transaction volume, labor costs, and employee service capacity.

### The Problem

Restaurants face two costly operational challenges:

- **Overstaffing:** Excess employees during slow periods increase unnecessary labor expenses.
- **Understaffing:** Insufficient employees during peak periods increase wait times, reduce service quality, and potentially result in lost revenue.

### The Solution

StaffSmart aims to provide a data-driven alternative to traditional staffing methods by:

- Forecasting hourly transaction demand.
- Identifying peak and low-demand operating periods.
- Incorporating external factors such as weather and holidays.
- Generating location-specific staffing recommendations.
- Balancing labor expenses with customer service capacity.

---

## 📊 Dataset

The project utilizes the Coffee Shop Sales dataset from Maven Analytics, containing historical transaction records from three coffee shop locations in New York City.

| Attribute | Description |
| :--- | :--- |
| Total Records | 149,116 |
| Original Features | 11 |
| Store Locations | 3 |
| Date Range | January – June 2023 |
| Original Granularity | Individual transactions |
| Forecasting Granularity | Hourly demand per store |
| Target Variable | Hourly transaction count |

### Data Sources

| Source | Purpose | Status |
| :--- | :--- | :--- |
| Coffee Shop Sales Dataset | Historical transaction demand | Integrated |
| Weather API | Historical and forecasted weather conditions | Planned |
| Holiday Calendar | Public holidays and special dates | Planned |
| Staffing Parameters | Labor costs and employee service capacity | Planned |

---

## ⚙️ System Architecture

```mermaid
flowchart TD
    A[Historical Transaction Data] --> C[Data Cleaning and Validation]
    B[External API Data - Planned] --> C
    C --> D[Hourly Demand Aggregation]
    D --> E[Exploratory Data Analysis]
    E --> F[Feature Engineering]
    F --> G[Machine Learning Models]
    G --> H[Model Evaluation]
    H --> I[Hourly Demand Forecast]
    I --> J[Staffing Optimization Engine]
    K[Labor Costs and Service Capacity] --> J
    J --> L[Interactive Staffing Dashboard]
```

The pipeline transforms raw transaction records into actionable workforce recommendations. Feature engineering, predictive modeling, optimization, and dashboard development are upcoming stages.

---

## 🔍 Exploratory Data Analysis

Initial exploratory analysis focuses on understanding customer demand patterns across time and store locations.

### Daily Transaction Volume and Demand Trend

![Daily Demand Trend](reports/readme_figures/daily_transaction_volume_and_demand_trend.png)

Transaction volume demonstrates a strong upward trend from
January through June 2023, highlighting the importance of
adapting staffing levels to changing customer demand.

### Average Hourly Demand by Store

![Hourly Demand by Store](reports/readme_figures/hourly_demand_by_store.png)

All three locations experience a pronounced morning rush,
but afternoon and evening demand patterns vary by store.
These findings support location-specific staffing recommendations.

### Key Findings

| Metric | Observation |
| :--- | :--- |
| Busiest Hour | 10:00 AM |
| Slowest Observed Hour | 8:00 PM |
| Morning Rush | 7:00 AM – 10:00 AM |
| Peak Hourly Demand | Approximately 36–37 transactions per store |
| Lowest Observed Hourly Demand | Approximately 10 transactions per store |
| Peak-to-Low Demand Reduction | Approximately 73% |
| Monthly Transaction Growth | Roughly doubled from January to June |
| Weekday vs. Weekend | Relatively consistent average hourly demand |

### Business Insights

**1. Morning staffing is critical.**

All three stores experience elevated transaction demand during morning hours, followed by a substantial decline at approximately 11:00 AM.

**2. Staffing requirements vary by location.**

Although morning rushes are relatively consistent, individual stores exhibit different afternoon and evening demand patterns.

**3. Customer demand is increasing over time.**

Daily and monthly transaction volumes demonstrate a strong upward trend throughout the observed six-month period.

**4. Constant staffing levels may be inefficient.**

Substantial fluctuations in hourly demand suggest that adjusting staffing levels throughout the day could improve labor utilization.

These findings support the development of dynamic, location-specific staffing recommendations.

---

## 🧹 Data Processing

The data preparation pipeline includes:

- Inspection of dataset structure and data types.
- Data quality assessment.
- Date and time standardization.
- Transaction timestamp construction.
- Hourly transaction aggregation by store.
- Revenue and quantity calculations.
- Investigation of missing hourly observations.
- Temporal feature extraction.

### Hourly Aggregation

Individual transactions are transformed into hourly demand records.

Illustrative example:

| Timestamp | Store ID | Transactions | Items Sold | Revenue |
| :--- | :---: | ---: | ---: | ---: |
| 2023-01-01 07:00 | 5 | 32 | 45 | $145 |
| 2023-01-01 08:00 | 5 | 67 | 89 | $312 |
| 2023-01-01 09:00 | 5 | 54 | 72 | $247 |

This transformation establishes the forecasting granularity required for hourly staffing recommendations.

---

## 🧠 Feature Engineering

The planned feature engineering pipeline will incorporate temporal, historical, and external variables.

| Feature Category | Features |
| :--- | :--- |
| Temporal | Hour, day of week, month, weekend indicator |
| Cyclical | Sine and cosine transformations of time |
| Historical Demand | Lagged transaction counts |
| Rolling Statistics | Rolling means and standard deviations |
| Weather | Temperature, precipitation, weather conditions |
| Calendar | Public holidays and special dates |
| Location | Store identifier |

Historical features will be constructed using only information available before the forecast period to prevent data leakage.

---

## 🤖 Machine Learning

The forecasting component will evaluate multiple regression models to identify the most effective approach for predicting hourly transaction demand.

### Planned Models

| Model | Purpose |
| :--- | :--- |
| Seasonal Naive Forecast | Historical baseline |
| Linear Regression | Interpretable regression baseline |
| Random Forest | Capture nonlinear demand relationships |
| XGBoost | Gradient-boosted demand forecasting |

### Model Evaluation

Models will be evaluated using chronological training, validation, and testing splits to preserve the temporal structure of the dataset.

Planned evaluation metrics:

- **MAE:** Mean Absolute Error
- **RMSE:** Root Mean Squared Error
- **WAPE:** Weighted Absolute Percentage Error
- **R²:** Coefficient of Determination

Model performance will be compared against historical forecasting baselines before integration into the staffing optimization engine.

---

## 👥 Staffing Optimization

The staffing optimization engine will convert predicted hourly demand into recommended employee staffing levels.

The initial staffing baseline will be calculated as:

$$
\text{Required Employees} =
\left\lceil
\frac{\text{Predicted Hourly Demand}}
{\text{Hourly Service Capacity per Employee}}
\right\rceil
$$

The optimization component will aim to minimize labor costs while maintaining sufficient service capacity and satisfying operational constraints.

### Illustrative Staffing Recommendations

| Hour | Predicted Demand | Recommended Employees |
| :--- | ---: | ---: |
| 7:00 AM | 30 | 3 |
| 8:00 AM | 40 | 4 |
| 10:00 AM | 50 | 5 |
| 2:00 PM | 20 | 2 |
| 7:00 PM | 10 | 1 |

*Illustrative example assuming each employee can serve 10 transactions per hour. These are not actual model predictions.*

Future optimization constraints may include:

- Minimum staffing requirements.
- Employee availability.
- Hourly wages.
- Minimum shift lengths.
- Maximum working hours.
- Target service utilization.
- Demand forecast uncertainty.

---

## 🛠️ Technology Stack

| Category | Technologies |
| :--- | :--- |
| Programming | Python |
| Data Processing | Pandas, NumPy, OpenPyXL |
| Data Visualization | Matplotlib, Seaborn |
| Development Environment | VS Code, Jupyter Notebook |
| API Integration | Requests (planned integration) |
| Machine Learning | Scikit-learn, XGBoost (planned) |
| Optimization | SciPy or PuLP (planned) |
| Application Development | Streamlit (planned) |
| Version Control | Git, GitHub |

---

## 📁 Repository Structure

```text
StaffSmart/
│
├── notebooks/
│   ├── 01_data_collection.ipynb
│   ├── 02_data_cleaning.ipynb
│   └── 03_exploratory_analysis.ipynb
│
├── .gitignore
├── requirements.txt
└── README.md
```

Additional directories for processed data, trained models, reusable source code, and application development will be introduced as the project progresses.

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/JustinTrannn/StaffSmart.git
cd StaffSmart
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

### 3. Activate the virtual environment

**Windows (Git Bash)**

```bash
source .venv/Scripts/activate
```

**macOS / Linux**

```bash
source .venv/bin/activate
```

### 4. Install dependencies

```bash
python -m pip install -r requirements.txt
```

### 5. Prepare the dataset

Download the Coffee Shop Sales dataset from Maven Analytics and place the Excel file in the following local directory:

```text
data/raw/Coffee Shop Sales.xlsx
```

### 6. Run the notebooks

Open the project in VS Code, select the `.venv` Python kernel, and execute the notebooks in numerical order.

---

## 📈 Project Roadmap

| Phase | Status |
| :--- | :--- |
| Project Setup and Environment Configuration | 🟢 Completed |
| Data Collection and Auditing | 🟢 Completed |
| Data Cleaning and Preprocessing | 🟢 Initial Implementation |
| Hourly Demand Aggregation | 🟢 Completed |
| Exploratory Data Analysis | 🟢 Initial Implementation |
| External API Integration | ⚪ Planned |
| Feature Engineering | 🟡 In Progress |
| Baseline Forecasting | ⚪ Planned |
| Machine Learning Model Development | ⚪ Planned |
| Model Evaluation and Tuning | ⚪ Planned |
| Staffing Optimization | ⚪ Planned |
| Business Impact Simulation | ⚪ Planned |
| Interactive Dashboard | ⚪ Planned |
| Application Deployment | ⚪ Planned |

---

## ⚠️ Limitations

- The historical dataset covers six months, limiting the ability to establish annual seasonality.
- Transaction counts serve as a proxy for customer demand rather than actual customer foot traffic.
- Missing transaction hours may represent closures, zero demand, or incomplete records.
- Employee productivity, labor costs, and actual staffing schedules are not included in the original dataset.
- Estimated labor savings will require simulation and validation before real-world implementation.

---

## 🎯 Expected Business Impact

StaffSmart is designed to help restaurant managers:

- Reduce unnecessary labor expenses.
- Improve workforce utilization.
- Anticipate high-demand operating periods.
- Reduce the risk of understaffing.
- Make location-specific scheduling decisions.
- Transition from reactive scheduling to predictive workforce planning.

The project's ultimate goal is to demonstrate how data science can move beyond prediction and directly support operational business decisions.

---

## 👨‍💻 Author

**Justin Tran**

Data Science Student | Michigan State University

Interested in machine learning, predictive analytics, artificial intelligence, and data-driven business solutions.

[GitHub](https://github.com/JustinTrannn)

---

<div align="center">

**StaffSmart — Forecast Demand. Optimize Staffing. Improve Operations.**

</div>
