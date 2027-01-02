# Multiclass Credit Risk Assessment

A comparative machine learning study of historical credit approval categories (P1--P4), investigating how strongly predictions depend on credit score and whether additional customer features improve classification.

## Experiments and results

  -----------------------------------------------------------------------------------------------------------
  Experiment             Selected model                       CV Macro F1     Test accuracy     Test Macro F1
  ---------------------- ------------------------------ ----------------- ----------------- -----------------
  With credit score      Weighted Decision Tree                  0.991243            99.54%          0.990959

  Without credit score   Weighted Logistic Regression            0.718636            75.19%          0.724798

  Credit score only      Tuned Decision Tree              See results CSV   See results CSV   See results CSV
  -----------------------------------------------------------------------------------------------------------

The complete comparison is available in [final experiment results](results/final_experiment_comparison.csv). Removing credit score reduced test Macro F1 by approximately 26.62 percentage points. The score-only experiment investigates whether the remaining features add predictive value beyond credit score.

## Dataset

The dataset contains 51,336 customer records after merging two credit-related tables on `PROSPECTID`. The target is `Approved_Flag`, with four categories: P1, P2, P3 and P4.

Data source: [Credit Risk Modelling using Machine Learning](https://github.com/chatterjeesaurabh/Credit-Risk-Modelling-using-Machine-Learning). The notebooks load the source Excel files directly.

## Methodology

-   Replace missing-value placeholders (-99999) with NaN and exclude customer identifiers from model inputs.
-   Use a stratified 80:20 train-test split (random state 42), with 41,068 training and 10,268 test records.
-   Compare original and engineered features, including credit history, delinquency and enquiry information, in the first two experiments.
-   Apply fold-specific imputation, categorical encoding and scaling where appropriate.
-   Compare weighted and unweighted Logistic Regression, Decision Tree, Random Forest and XGBoost classifiers in the first two experiments.
-   Tune shortlisted models using stratified five-fold cross-validation and Macro F1 as the primary selection metric.
-   Evaluate accuracy, class-wise precision, recall, F1 and confusion matrices; examine model interpretability and credit score decision boundaries.

## Repository structure

``` text
Credit_Risk_Assessment/
├── notebooks/
│   ├── 01_Credit_Risk_With_Credit_Score.ipynb
│   ├── 02_Credit_Risk_Without_Credit_Score.ipynb
│   └── 03_Credit_Risk_Credit_Score_Only.ipynb
├── results/
│   ├── final_experiment_comparison.csv
│   ├── final_classwise_comparison.csv
│   └── credit_score_decision_ranges.csv
└── README.md
```

## Reproduce the experiments

Clone the repository:

``` bash
git clone https://github.com/nallamarikrishnavamsi/Credit_Risk_Assessment.git
cd Credit_Risk_Assessment
```

Open the notebooks in Google Colab or Jupyter and execute cells in order. For local execution, install the dependencies:

``` bash
pip install numpy pandas openpyxl matplotlib seaborn scikit-learn xgboost shap joblib jupyter
```

Internet access is required to retrieve the source dataset. The notebooks generate the evaluation tables and visualizations; pretrained model files are not required.

## Key observations and limitations

-   Credit score is strongly associated with the historical approval labels. This alone does not establish target leakage; the original label generation process and feature availability must be verified.
-   Without credit score, feature engineering improved six of eight baseline configurations in cross-validation. P3 remained the most challenging category for the selected model.
-   The labels represent approval categories, not observed repayment or default outcomes. The models should not be interpreted as validated default-risk estimators.
-   The test partition was evaluated in earlier project iterations, so it is not a completely untouched holdout. External validation, fairness assessment and validation on customers with genuinely unavailable credit scores remain necessary.
-   Comparisons between different selected model families are not strictly controlled feature ablations.
