# Nairobi Moving Operations Analysis

An end-to-end exploratory data analysis of 22,000 moving jobs from a Nairobi-based moving operation. The project asks one central question:

> **Why do some moves take longer than planned, and what does that mean for crew allocation, vehicle use and cost?**

![Python](https://img.shields.io/badge/Python-3.12-1B998B) ![pandas](https://img.shields.io/badge/pandas-data%20analysis-12355B) ![Plotly](https://img.shields.io/badge/Plotly-visualisation-F4A259) ![Status](https://img.shields.io/badge/status-complete-1B998B)

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Key Findings](#key-findings)
3. [Dataset](#dataset)
4. [Project Workflow](#project-workflow)
5. [Visualisations](#visualisations)
6. [Recommendations](#recommendations)
7. [Repository Structure](#repository-structure)
8. [How to Run](#how-to-run)
9. [Limitations](#limitations)
10. [Tools and Skills](#tools-and-skills)
11. [Author](#author)

---

## Project Overview

Moving companies make three decisions before a truck leaves: how long the job will take, how many people to send, and which vehicle to use. When these estimates are wrong, crews run late, schedules slip and costs rise.

This project uses operational data to:

- Measure the gap between **planned and actual move duration**
- Identify which **job characteristics** (service type, property size, items, access conditions) are linked to longer moves
- Compare **planned and actual crew sizes and vehicle types**
- Quantify the relationship between **time, crew, vehicle and cost**, and compare quoted amounts with recorded costs
- Turn the results into practical changes to estimating, scheduling and pricing

## Key Findings

| # | Finding | Evidence |
|---|---------|----------|
| 1 | Duration plans are optimistic but rank jobs well | Mean overrun **+0.46 h** (about 27 min); **65.9%** of moves overrun; plan vs actual r = 0.92 |
| 2 | Job scope explains most of the duration | Full-Service **9.20 h**, Packing & Moving 7.41 h, Transport Only 5.68 h; 4+ bedroom 10.31 h vs bedsitter 4.56 h |
| 3 | Difficult access adds time and is under-estimated | Restricted/unavailable lifts and long carries add about 1 h; overrun roughly **double** (0.7-0.85 h vs 0.37 h) |
| 4 | Item count is a useful workload signal; item-line volume is not | Item count r = 0.60; summed item-line volume r = 0.00 |
| 5 | Crew plans change often | Crew matched plan in **64.6%** of jobs; 23.1% needed more people, 12.4% fewer |
| 6 | Cost follows time and labour | Cost vs duration r = 0.87; cost vs crew size r = 0.76; labour is 66.8% of job cost |
| 7 | Quotes exceed recorded cost in 98.1% of jobs | Mean quote KES 18,247 vs mean cost KES 10,224 (not a margin: see [Limitations](#limitations)) |

## Dataset

The source is a **synthetic** operational dataset (stated in the workbook's documentation) covering Nairobi and nearby satellite towns, January 2024 to December 2026. It contains deliberate data-quality issues for practice: missing values, duplicates and inconsistent labels.

| Worksheet | Records | Description |
|-----------|---------|-------------|
| `Jobs` | 22,022 (22,000 unique) | Dates, service type, property type, areas, distance, item count, volume, packing complexity, status |
| `Property_Details` | 22,000 | Floors, lift access, parking/carry distance, estate access rules |
| `Household_Items` | 77,102 | Item lines: category, size, quantity, fragile flag, volume |
| `Job_Timing` | 22,000 | Planned and actual start, duration, crew size and vehicle type |
| `Job_Costs` | 22,000 | Quoted amount; labour, fuel, packing and total actual cost |
| `READ_ME_FIRST`, `Data_Dictionary` | - | Documentation |

All job tables join on `job_id`.

## Project Workflow

The analysis is split across three notebooks.

### 1. Data Inspection and Understanding
`01_Data_Inspection_and_Understanding.ipynb`

Workbook structure, data types, dimensions, missing values, duplicates and categorical checks.

### 2. Data Cleaning and Preparation
`02_Data_Cleaning_and_Preparations.ipynb`

Cleaning is done on **copies**, so the raw data stays untouched.

| Issue | Records | Action |
|-------|---------|--------|
| Duplicate rows in `Jobs` | 22 | Removed |
| Inconsistent service-type label | 90 | Standardised |
| Quoted amount stored as text (e.g. "TBC") | 100 | Converted to numeric; invalid values set to missing |
| Negative estimated distance | 100 | Set to missing |
| Estimated item count of zero | 80 | Set to missing |
| Negative actual duration | 60 | Set to missing |
| Destination parking "unknown" | 100 | Standardised and kept as a category |

Values with no reliable replacement were left missing rather than imputed. Missing actual-outcome fields (1,517 jobs) are expected, because they belong to cancelled, rescheduled or no-show jobs.

### 3. Exploratory Data Analysis
`03_Exploratory_Data_Analysis_Nairobi_Moving_Operations.ipynb`

The five tables are merged into one analytical table (22,000 rows, 37 columns) and analysed on the **20,483 completed jobs**. The analysis covers duration accuracy, job characteristics, access conditions, household items, crew size, vehicle type, operating cost, and quote vs cost.

## Visualisations

| Chart | File |
|-------|------|
| Job outcomes and quarterly volume | `charts/01_job_outcomes_and_quarterly_volume.png` |
| Missing values by field | `charts/02_missing_values_by_field.png` |
| Planned vs actual duration | `charts/03_planned_vs_actual_duration.png` |
| Duration by service and property type | `charts/04_duration_by_service_and_property_type.png` |
| Duration by lift and parking access | `charts/05_duration_by_lift_and_parking_access.png` |
| Duration drivers and item count | `charts/06_duration_drivers_and_item_count.png` |
| Planned vs actual crew size | `charts/07_planned_vs_actual_crew_size.png` |
| Duration and cost by vehicle | `charts/08_duration_and_cost_by_vehicle.png` |
| Duration, crew and cost | `charts/09_duration_crew_and_cost.png` |
| Quote vs actual cost | `charts/10_quote_vs_actual_cost.png` |
| Cost composition and estate rules | `charts/11_cost_composition_and_estate_rules.png` |

![Planned vs actual duration](charts/03_planned_vs_actual_duration.png)

![Duration by lift and parking access](charts/05_duration_by_lift_and_parking_access.png)

![Quote vs actual cost](charts/10_quote_vs_actual_cost.png)

## Recommendations

1. **Recalibrate duration estimates** using service type, property size, item count and access factors, with an uplift for difficult access.
2. **Capture access details at booking** (lift status, parking/carry distance, estate rules).
3. **Use item count and bedrooms as core workload inputs**, and audit how item-line volume is calculated.
4. **Review crew-planning rules** and record the reason whenever a crew changes.
5. **Align vehicle categories**: all planned "5-Tonne" jobs are recorded as "7-Tonne".
6. **Run a pricing and margin review** that includes overheads and profit.
7. **Add data-entry controls** to prevent duplicates, negative values, text in numeric fields and label variants.

The full report with supporting evidence is in `reports/Nairobi_Moving_Operations_Analysis_Report.pdf`.

## Repository Structure

```
nairobi-moving-operations-analysis/
├── data/
│   ├── raw/
│   │   └── nairobi_moving_operations_dataset.xlsx
│   └── processed/
│       └── nairobi_moving_operations_cleaned.xlsx
├── notebooks/
│   ├── 01_Data_Inspection_and_Understanding.ipynb
│   ├── 02_Data_Cleaning_and_Preparations.ipynb
│   └── 03_Exploratory_Data_Analysis_Nairobi_Moving_Operations.ipynb
├── charts/                 # 11 exported visualisations (PNG)
├── reports/
│   └── Nairobi_Moving_Operations_Analysis_Report.pdf
└── README.md
```

## How to Run

```bash
# 1. Clone the repository
git clone <your-repository-url>
cd nairobi-moving-operations-analysis

# 2. Install dependencies
pip install pandas numpy openpyxl plotly matplotlib seaborn jupyter

# 3. Launch Jupyter and run the notebooks in order (01, 02, 03)
jupyter notebook
```

The notebooks read from `../data/raw/` and `../data/processed/`, so keep the folder layout above.

## Limitations

- **Synthetic data.** Patterns describe this dataset and should be validated on real records before driving decisions.
- **Association, not causation.** Larger crews, bigger vehicles and longer jobs all rise with job complexity; no multivariate model was fitted.
- **Cost scope.** Recorded cost covers labour, fuel and packing materials only. The gap between quote and cost is **not** a profit margin.
- **Date anomaly.** 86 completed jobs have move dates after 18 December 2026.
- **No fleet or customer data.** Vehicle availability, satisfaction and cancellation reasons are not recorded.

## Tools and Skills

Python, pandas, NumPy, Plotly, Matplotlib, Jupyter, Excel (`openpyxl`) | Data cleaning, exploratory analysis, correlation analysis, data storytelling, operational and cost analytics

## Author

**Anthony Maraka** - Data Analyst and Full Stack Web Developer, Kakuma, Turkana County, Kenya

Feel free to open an issue or reach out with feedback.
