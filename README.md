# Regularization: Selection, Shrinkage and Valid Intervals

## Objective

I examined how LASSO affects variable selection, coefficient estimation, and confidence interval coverage in treatment effect estimation.

## Methodology

- I simulated a treatment effect of 1.0 among 100 candidate controls.
- I used LASSO to select controls and then fitted OLS using the selected variables.
- I implemented double selection (Belloni, Chernozhukov and Hansen, 2014), retaining controls that predict either the outcome or the treatment.
- I compared LASSO and post-LASSO OLS coefficients with the known true coefficients to assess shrinkage.
- I implemented cross-validation manually to select the penalty parameter, fitting the scaler within each fold to prevent data leakage.
- I compared my cross-validation results with GridSearchCV.

## Key Findings

- **Confidence interval coverage:** The standard LASSO followed by OLS procedure produced a nominal 95% confidence interval that covered the true treatment effect in 165 of 200 samples.
- **Double selection:** I improved coverage to 88.5%, retaining an average of 26.5 controls. However, coverage remained below the nominal level.
- **Coefficient shrinkage:** I observed mean shrinkage of 4.6% in the LASSO coefficients. Post-LASSO OLS brought the coefficient magnitudes closer to their true values.
- **Cross-validation:** My manual implementation matched GridSearchCV, selecting a lambda of 0.0501 with a CV MSE of 1.0173.

Overall, I found that variable selection through LASSO can affect the validity of confidence intervals, double selection can improve coverage, and post-LASSO OLS can reduce coefficient shrinkage.
