# Heart Disease Data Analysis

A Data Analyst project that cleans a clinical dataset and uses exploratory data analysis (EDA) to find which factors are most strongly linked to the `target` outcome.

## Dataset
- 1,025 rows, 13 clinical features + `target` (`heart.csv`)
- 0 missing values, but **723 rows (71%) are exact duplicates**, leaving **302 unique patients**

## Questions answered
1. How clean is the data?
2. How is the outcome distributed?
3. Do age and sex change the outcome rate?
4. Which symptoms and test results separate the groups most?
5. Which variables matter most?

## Key findings
- Removing duplicates cut the data from 1,025 to 302 records, so unclean data would have inflated every result.
- **Chest pain type:** typical angina has a 27% target = 1 rate vs 70-82% for other types.
- **Exercise-induced angina:** 23% (yes) vs 69% (no).
- **Vessel count (`ca`):** 74% at 0 vessels falling to 15% at 3 vessels.
- **Age:** 70% under 50 vs 42% at 60+.
- **Sex:** 75% women vs 45% men (only 96 women in the sample).
- **Cholesterol, blood pressure and fasting sugar** show little difference between groups.
- Strongest correlations with `target`: exercise angina (-0.44), chest pain (+0.43), ST depression (-0.43), max heart rate (+0.42), vessels (-0.41).

> **Caveat:** several relationships run opposite to medical expectations, so the `target` label in this public dataset may be inverted. Results are reported for the `target` column as given.

## Charts
![Target](images/01_target_distribution.png)
![Age and sex](images/02_age_sex.png)
![Symptoms](images/03_symptoms.png)
![Measurements](images/04_measurements.png)
![Vessels, cholesterol, sugar](images/05_vessels_chol_fbs.png)
![Correlation](images/06_correlation.png)

## Project structure
| File | Description |
|---|---|
| `heart_disease_analysis.ipynb` | Full analysis with charts and written insights |
| `heart.csv` | Dataset |
| `images/` | Exported charts |

## How to run
```bash
pip install pandas numpy matplotlib seaborn jupyter
jupyter notebook heart_disease_analysis.ipynb
```

## Tech stack
Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

## Next steps
Power BI dashboard, statistical significance tests, supporting classification model.
