# Employee Attrition & Workforce Analytics — Project Plan

## 1. Project Goal

Build an end-to-end workforce analytics project that identifies employee attrition patterns, evaluates key workforce risks, and presents insights through a dashboard.

## 2. Data Preparation

- Load the IBM HR Employee Attrition dataset.
- Remove identifier and constant columns.
- Create attrition flags.
- Create age bands and employee tenure bands.
- Export the enriched employee dataset for dashboard use.

## 3. Exploratory and Statistical Analysis

- Measure the overall attrition rate.
- Compare attrition across departments, roles, overtime, travel, age, and tenure.
- Run Chi-Square tests for categorical factors.
- Run the Mann-Whitney U test for monthly income differences.
- Generate department-level attrition visualizations.

## 4. Predictive Modeling

- Select relevant employee and workplace features.
- Convert categorical variables into model-ready values.
- Use an 80/20 stratified train-test split.
- Scale numeric features.
- Train a balanced logistic regression model.
- Measure model performance using ROC-AUC and the classification report.
- Calculate odds ratios to identify the strongest attrition drivers.
- Generate an employee-level attrition risk score.

## 5. Reporting and Visualization

- Create a confusion matrix and ROC curve report.
- Save all generated charts in `png/`.
- Provide a dashboard with workforce KPIs, risk categories, and employee watchlists.
- Use local dashboard assets in `dashboard/`.

## 6. Project Structure

- `README.md` — Project overview and usage instructions
- `plan.md` — Project implementation plan
- `scripts/` — Python analysis and model scripts
- `data/` — Original and enriched CSV datasets
- `png/` — Generated PNG reports
- `dashboard/` — HTML dashboard and chart library

## 7. Execution Plan

1. Run the statistical analysis script.
2. Run the predictive modeling script.
3. Review generated reports and enriched data.
4. Start the local dashboard server.
5. Open the dashboard and validate all visuals and filters.

## 8. Validation Checklist

- [ ] Dataset loads successfully
- [ ] Statistical tests complete successfully
- [ ] Logistic regression model trains successfully
- [ ] Risk scores and categories are generated
- [ ] PNG reports are saved in `png/`
- [ ] Enriched CSV is refreshed in `data/`
- [ ] Dashboard loads without missing assets
