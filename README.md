# Employee Attrition Analysis

Exploratory analysis, a logistic regression baseline and a Power BI dashboard that look at who leaves a company, why, and where.

## Summary
- **Data:** 1,470 employee records, 35 columns. No missing values and no duplicate rows. A single snapshot with no dates.
- **Result:** 237 employees (16.1%) left.
- **Question set:** Who is leaving? Why? Which department has the biggest problem?

## Key findings (recalculated from the CSV)
| Pattern | Evidence |
|---|---|
| Overtime | 30.5% left with overtime vs 10.4% without (about 2.9x) |
| Early tenure | 29.8% left within 0–2 years; 51.5% of leavers had 3 years or less |
| Pay | Median monthly income 3,202 (left) vs 5,204 (stayed) |
| Roles | Sales Representatives 39.8% (n=83); Laboratory Technicians 23.9% |
| Departments | Sales 20.6%, HR 19.0%, R&D 13.8% (R&D has the most leavers: 133) |

These are associations in sample data, not proven causes.

## Model
Logistic regression (scikit-learn), 80/20 split with `random_state=42`, features one-hot encoded and standardised.

| Metric | Value |
|---|---|
| Accuracy | 87.8% |
| Baseline (always predict "stayed") | 86.7% |
| Leaver precision / recall | 0.55 / 0.44 |
| ROC-AUC | about 0.79 |

The model is a baseline. It beats the majority-class baseline by about one point and finds 17 of 39 leavers in the test set. Class imbalance has not yet been addressed.

## Tools
Python (Pandas, Matplotlib, Seaborn, Scikit-learn), Power BI.

## Repository contents
- `employee_attrition_.ipynb`: full analysis and model
- `Employee_attrition.csv`: dataset
- `Employee_Attrition_Dashboard.pbix`: Power BI dashboard (Overview, Demographics, Performance, Executive Action Plan)
- `Employee_Attrition_Report.pdf`, `Employee_Attrition_Presentation.pptx`: written report and slides

## Limitations
- Sample dataset, one snapshot, no dates.
- Single train-test split with 39 leavers in the test set; no cross-validation.
- No class-imbalance handling yet.

## Next steps
Stratified cross-validation, class weights or resampling, threshold tuning, and a comparison with tree-based models.

## Author
Gayathri Durairaj Yadav, B.Sc. Information Technology. [GitHub](https://github.com/gayathriyadav-06) | [LinkedIn](https://linkedin.com/in/gayathriyadav06)
