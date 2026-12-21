# MLB Player Salary Prediction

A comparative machine learning analysis of Major League Baseball player salaries using Lasso Regression, Ridge Regression, and Principal Components Regression (PCR) in R.

**[View Full Interactive Report](https://aiden-badalamenti3.github.io/mlb-salary-prediction/mlb_salary_prediction_portfolio.html)**

## Project Overview

This project investigates how player performance statistics can be used to predict MLB salaries while evaluating the trade-off between predictive accuracy, model complexity, and interpretability.

Originally developed as an academic project at the University of Colorado Boulder, this analysis was expanded into a reproducible data science portfolio project.

## Dataset

The analysis uses the Hitters dataset from the ISLR2 package.

- 263 complete player observations
- 19 predictor variables after encoding
- Historical batting, fielding, and career statistics
- Salary measured in thousands of dollars
- 1986 performance statistics and 1987 salaries

## Methodology

- Data cleaning and preprocessing
- Lasso regression (L1 regularization)
- Ridge regression (L2 regularization)
- Principal Components Regression
- Consistent 10-fold cross-validation across all models
- Hyperparameter optimization
- Feature selection using the one-standard-error rule

## Model Performance

| Model | CV MSE | CV RMSE |
|---|---:|---:|
| PCR | 113,575.5 | 337.01 |
| Lasso | 113,581.6 | 337.02 |
| Ridge | 113,880.2 | 337.46 |
| Lasso (1SE) | 129,171.3 | 359.40 |

![Model Performance Comparison](figures/model_comparison.png)

## Key Findings

- PCR and minimum-error Lasso achieved nearly identical cross-validation performance.
- The one-standard-error Lasso model reduced the number of predictors from 19 to 6, a 68.4% reduction.
- The simpler Lasso model increased MSE by 13.73% relative to the minimum-error Lasso model.
- Feature selection demonstrated the trade-off between predictive accuracy and model interpretability.

## Feature Selection

The simplified Lasso model retained six predictors: division, walks, hits, career RBIs, career runs, and putouts.

![Lasso Feature Selection](figures/lasso_coefficients.png)

## Technologies Used

- R
- tidyverse
- ggplot2
- glmnet
- pls
- ISLR2
- Quarto
- RStudio

## Reproducing the Analysis

Install the required R packages:

```r
install.packages(c("ISLR2", "tidyverse", "glmnet", "pls"))
```

Open `mlb_salary_prediction.qmd` in RStudio with Quarto installed and render the report.

## Limitations

The dataset contains historical MLB statistics and does not represent current salary markets. Cross-validation was used for both model selection and performance comparison, rather than an independent test set. Regression coefficients represent associations, not causal relationships.

## Author

**Aiden Badalamenti**

Statistics and Data Science | University of Colorado Boulder

[LinkedIn](https://www.linkedin.com/in/aiden-badalamenti-345ab3365) | [GitHub](https://github.com/Aiden-Badalamenti3)
