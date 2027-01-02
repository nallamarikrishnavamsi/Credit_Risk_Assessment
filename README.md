# Multiclass Credit Approval Prediction

Classification of customers into four credit approval categories (P1–P4), with a study of how strongly the predictions depend on credit score.

## Key findings

- `Credit_Score` alone reaches **0.991 test Macro F1**, the same as a model given all selected features.
- Without `Credit_Score`, test Macro F1 falls to **0.725**.
- The approval labels depend heavily on credit score. The label generation process is not documented, so target leakage is **not confirmed**.

## Results

| Experiment | Selected model | Input features | CV Macro F1 | Test accuracy | Test Macro F1 |
|---|---|---:|---:|---:|---:|
| 1. With credit score | Weighted Decision Tree | 76 | 0.991243 | 99.54% | 0.990959 |
| 2. Without credit score | Weighted Logistic Regression | 75 | 0.718636 | 75.19% | 0.724798 |
| 3. Credit score only | Unweighted Decision Tree | 1 | 0.991339 | 99.54% | 0.990959 |

Experiments 1 and 3 are effectively tied. The selected model families differ between experiments, so this is not a strictly controlled ablation.

### Class-wise test F1

| Class | With score | Without score | Score only |
|---|---:|---:|---:|
| P1 | 0.980 | 0.815 | 0.980 |
| P2 | 1.000 | 0.827 | 1.000 |
| P3 | 0.984 | 0.473 | 0.984 |
| P4 | 1.000 | 0.785 | 1.000 |

Without the score, P3 is the hardest class (precision 0.378, recall 0.630). P4 recall is 0.798.

## Dataset

51,336 customer records, obtained by merging two Excel files on `PROSPECTID`, with an 80:20 stratified split (41,068 training, 10,268 test, random state 42).

Source: [Credit Risk Modelling using Machine Learning](https://github.com/chatterjeesaurabh/Credit-Risk-Modelling-using-Machine-Learning). The notebooks download the data, so an internet connection is needed.

## Method

- Replace the `-99999` placeholder with missing values.
- Remove redundant and highly incomplete features, and construct credit history, delinquency and enquiry features (experiments 1 and 2).
- Fit imputation, encoding and scaling inside each training fold.
- Compare Logistic Regression, Decision Tree, Random Forest and XGBoost, weighted and unweighted (experiments 1 and 2).
- Tune shortlisted models with stratified 5-fold cross-validation, selecting by Macro F1.
- Interpret models with coefficients, tree rules and SHAP.

## Repository structure

```text
├── notebooks/
│   ├── 01_Credit_Risk_With_Credit_Score.ipynb
│   ├── 02_Credit_Risk_Without_Credit_Score.ipynb
│   └── 03_Credit_Risk_Credit_Score_Only.ipynb
├── results/
│   ├── final_experiment_comparison.csv
│   ├── final_classwise_comparison.csv
│   └── credit_score_decision_ranges.csv
├── requirements.txt
└── README.md
```

## How to run

Open the notebooks in Google Colab and run them in order. Notebook 1 uses `wget` to download the data.

For local Jupyter:

```bash
git clone https://github.com/nallamarikrishnavamsi/Credit_Risk_Assessment.git
cd Credit_Risk_Assessment
pip install -r requirements.txt
```

Some results from notebooks 1 and 2 are entered by hand in the later comparison cells. Update them if a rerun produces different numbers.

## Limitations

- The target is an approval category, not an observed loan default.
- The test set was used in earlier project versions, so it is not a fully untouched holdout.
- A single dataset was used, with no external or time-based validation.
- Hyperparameter searches were limited.
- Demographic features need a fairness assessment.
- Performance for customers without a credit score has not been validated separately.
