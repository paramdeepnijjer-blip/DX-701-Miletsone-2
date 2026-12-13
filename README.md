# Statistical Learning for Cancer Risk Modeling

**DX701 · Boston University | Applied machine learning research notebook**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)

[**Explore the analysis notebook**](Nijjer_Paramdeep_Week_1-11.ipynb) · [**Read the milestone report**](Nijjer_Paramdeep_MilestoneTwo.pdf)

## Research question

How effectively can statistical learning methods model cancer-related measurements and distinguish patients with positive cervical biopsy outcomes? This notebook develops the methodology over eleven weeks, progressing from regularized regression to supervised classification and unsupervised patient profiling.

## Results at a glance

| Experiment | Recorded result | Interpretation |
|---|---|---|
| Wisconsin tumor-area regression | OLS test R² = 0.995837; RMSE = 21.91 | Highly correlated tumor measurements explain the strong fit |
| Cervical biopsy classification | 55 positives among 858 observations (6.41%) | Severe imbalance makes accuracy alone unreliable |
| Tuned gradient boosting | Accuracy 93.6%; ROC-AUC 0.577; recall 0 | High accuracy concealed failure to detect positive cases |
| Hierarchical clustering | Ward linkage, 3 clusters; silhouette 0.6058 | Exploratory segmentation, not clinical validation |
| DBSCAN | 2 clusters; 1.52% noise; silhouette 0.6201 | Score excludes noise and is not directly comparable with Ward |

Values above are from saved notebook outputs, not a new training run.

## Analytical workflow

```mermaid
flowchart TD
    A[Wisconsin tumor measurements] --> B[Regression and regularization]
    B --> C[Feature selection and dimension reduction]
    D[Cervical cancer risk factors] --> E[Preprocessing and stratified split]
    E --> F[Supervised model comparisons]
    F --> G[ROC-AUC, recall and confusion matrices]
    E --> H[Unsupervised exploration]
    H --> I[PCA, K-means, DBSCAN and Ward clustering]
```

## Methods and technical skills

| Area | Methods implemented in the notebook |
|---|---|
| Regression | OLS, Ridge, Lasso, Elastic Net, polynomial and interaction terms |
| Feature engineering | VIF, forward and backward selection, PCA, PCR, PLS regression |
| Classification | Logistic regression, SVM, decision trees, random forests, KNN, gradient boosting |
| Model evaluation | Stratified cross-validation, grid search, RMSE, ROC-AUC, precision, recall and F1 |
| Clustering | K-means, DBSCAN, hierarchical clustering, silhouette analysis and dendrograms |
| Software | Python, pandas, NumPy, scikit-learn, statsmodels, mlxtend, SciPy and Matplotlib |

## Key finding: accuracy is not enough

On the cervical biopsy test set, tuned gradient boosting predicted all 172 observations as negative. It achieved 93.6% accuracy but detected none of the 11 positive cases. This illustrates why imbalanced classification requires evaluation of minority-class recall and discrimination, not just aggregate accuracy.

## Reproduce the analysis

1. Clone this repository and create a Python virtual environment.
2. Install the direct notebook dependencies with `python -m pip install -r requirements.txt`.
3. Obtain the Wisconsin Breast Cancer Diagnostic and UCI Cervical Cancer (Risk Factors) datasets. The notebook expects a cleaned Wisconsin CSV named `wisconsin_clean.csv` and `risk_factors_cervical_cancer.csv`.
4. Replace the original machine-specific Wisconsin file paths with local paths and open the notebook using Jupyter.

The original cleaned datasets and exact environment versions are not bundled, so full reproduction is not yet verified.

## Limitations and responsible use

- Median imputation for the cervical dataset occurs before splitting; moving it inside the training pipeline is necessary for a cleaner evaluation.
- Only 11 positive cases occur in the reported test set.
- The notebook revisits the same test observations across model experiments.
- Wisconsin regression uses closely related tumor measurements; this is not evidence of clinical diagnostic performance.
- Clustering associations are exploratory and not causal.

**Academic research only. Not a clinical decision tool.**

## Repository guide

| File | Contents |
|---|---|
| [Analysis notebook](Nijjer_Paramdeep_Week_1-11.ipynb) | Original code, saved outputs, plots and weekly methodological explanations |
| [Milestone report](Nijjer_Paramdeep_MilestoneTwo.pdf) | Submitted milestone document |
| requirements.txt | Direct Python dependencies (versions not locked) |

**Author:** Paramdeep Nijjer · [GitHub](https://github.com/paramdeepnijjer-blip)
