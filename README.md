# Employee Attrition & Workforce Analytics

An end-to-end workforce analytics project that identifies employee attrition patterns, predicts flight risk, and presents actionable HR insights through an interactive dashboard.

## Overview

The project analyzes the IBM HR Analytics Employee Attrition dataset to:

- Measure workforce attrition and identify high-risk departments.
- Evaluate the statistical impact of overtime, business travel, compensation, and satisfaction factors.
- Predict employee attrition risk using balanced logistic regression.
- Provide an executive-ready HTML dashboard with risk watchlists and workforce metrics.

## Key Results

- **1,470** employees analyzed
- **237** employees identified as exited
- **16.12%** baseline attrition rate
- **0.809** logistic regression ROC-AUC
- Overtime employees are approximately **1.99 times** more likely to leave
- Employees with frequent business travel are approximately **1.95 times** more likely to leave
- Median monthly income: **$3,202** for leavers versus **$5,204** for stayers

## Repository Files

| File | Description |
|---|---|
| `WA_Fn-UseC_-HR-Employee-Attrition.csv` | Original IBM HR employee attrition dataset |
| `attrition_analysis.py` | Data cleaning, statistical tests, and department attrition analysis |
| `attrition_model.py` | Logistic regression training, evaluation, and employee risk scoring |
| `hr_attrition_enriched.csv` | Employee data enriched with age bands, tenure bands, risk scores, and risk categories |
| `dashboard.html` | Interactive workforce analytics dashboard |
| `echarts.min.js` | Local Apache ECharts library used by the dashboard |
| `01_dept_attrition.png` | Department-level attrition chart |
| `02_model_evaluation.png` | Confusion matrix and ROC curve |
| `Analysis.md` | Detailed project findings and methodology |

## Dashboard Preview

![Department Attrition](01_dept_attrition.png)

![Model Evaluation](02_model_evaluation.png)

## Installation

Python 3.9 or newer is recommended.

```powershell
python -m pip install pandas numpy matplotlib seaborn scipy scikit-learn
```

## Run the Analysis

From the project directory:

```powershell
python attrition_analysis.py
python attrition_model.py
```

The analysis script generates `01_dept_attrition.png`. The model script generates `02_model_evaluation.png` and refreshes `hr_attrition_enriched.csv`.

## Run the Dashboard Locally

```powershell
python -m http.server 8000
```

Open:

- http://localhost:8000/dashboard.html

You can also enable GitHub Pages for this repository and open the published `dashboard.html` page.

## Methodology

1. Cleaned the dataset and removed constants and identifiers.
2. Created employee age and company tenure bands.
3. Applied Chi-Square tests to categorical factors.
4. Applied the Mann-Whitney U test to compare monthly income distributions.
5. Split the data with an 80/20 stratified train-test split.
6. Trained a balanced logistic regression model.
7. Calculated employee-level attrition probability scores.
8. Categorized employees as low, moderate, or high risk.

## Dashboard Features

- Executive KPIs and workforce overview
- Attrition by department, role, gender, and age band
- Overtime, satisfaction, income, and tenure analysis
- Logistic regression odds ratio and ROC-AUC results
- Employee risk distribution and high-risk watchlist
- Interactive filters and charts

## Dataset

This project uses the IBM HR Analytics Employee Attrition & Performance dataset, containing 1,470 employee records and 35 features.

## License

This project is available for educational and analytical use.
