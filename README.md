# Diabetes Screening Classification: Random Forest vs XGBoost

Code for the 7PAM2002 Machine Learning and Neural Networks individual assignment: a Random Forest and an XGBoost classifier are trained, tuned and compared on a diabetes screening dataset (776 patient records, 8 input features, 1 binary outcome) in two Jupyter notebooks, one co-written with ChatGPT and one with Claude.

## What's in the repo

| File | Purpose |
|------|---------|
| `25041603_chatgpt.ipynb` | ChatGPT-built classifier pipeline |
| `25041603_claude.ipynb` | Claude-built classifier pipeline |
| `MLNN_assignment_data_2026A.xlsx` | The dataset |
| `requirements.txt` | Python dependencies |

## What the code does

1. **Loads** the Excel file and renames the columns.
2. **Cleans** the data by parsing unit tags (mg/dL, mmHg, kg/m2), comma decimals, quoted numerics and sentinel codes (-999, "zero"), and normalises twelve outcome-label variants into a binary target, so all 776 rows are retained.
3. **Explores** the data with plots of class balance, feature distributions, the correlation matrix and a cell repair audit.
4. **Trains** Random Forest and XGBoost at two stratified train/test fractions (75/25 and 65/35); the Claude notebook places the imputer and model in a `sklearn.Pipeline` so imputation is fitted on training folds only, while the ChatGPT notebook imputes before splitting and then measures the effect of that choice.
5. **Tunes** both models with RandomizedSearchCV (80 iterations) and 5-fold stratified cross-validation on each split, scored on balanced accuracy.
6. **Evaluates** with confusion matrices, ROC and precision-recall curves, learning curves, split sensitivity, feature importance (permutation in the Claude notebook, impurity in the ChatGPT notebook), a decision-threshold analysis, bootstrap 95% CI and an error analysis by feature.

## How to run

### Google Colab

Open a notebook in Colab, upload `MLNN_assignment_data_2026A.xlsx` to the session when asked, then choose Runtime > Run all. The ChatGPT notebook takes about 10 to 15 minutes and the Claude notebook 40 to 60 minutes, because its imputer is refitted inside every cross-validation fold.

### Local

```
pip install -r requirements.txt
jupyter notebook
```

Place `MLNN_assignment_data_2026A.xlsx` next to the notebooks and run each one top to bottom. Figures are written to `figures/` and result tables to `results/`.

## Reproducibility

Random seeds are fixed in both notebooks (seed 19) and both splits are stratified on the outcome label. Running either notebook top to bottom produces the numbers reported in the accompanying write up; values can differ in the third decimal place on other library versions.
