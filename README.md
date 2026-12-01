# Customer Behavior Statistical Analysis

Exploratory and inferential statistical analysis of `customer_behavior.csv` (3,835 cleaned customer records) using Python (`NumPy`, `Pandas`, `SciPy`, `Statsmodels`, `Matplotlib`, and `Seaborn`).

## Dataset & Preprocessing
- **Source:** `customer_behavior.csv` (`CustomerID`, `Gender`, `Region`, `PurchaseAmount`, `ProductCategory`, `Churn`, `CampaignGroup`)
- **Cleaning:** Imputed missing `PurchaseAmount` values with the column mean (rounded to 2 decimals), dropped remaining null rows, and verified 0 duplicate records (`3,835` rows retained).

## Summary of Analyses & Findings

1. **Central Tendency (`PurchaseAmount`):** Mean = `1001.24`, Median = `1003.95`, Mode = `1003.95`.
2. **Outlier Detection (IQR Method):** Lower bound = `-267.83`, Upper bound = `2267.77`; high-value outliers above `2267.77` identified and visualized via boxplot.
3. **Distribution Shape:** Skewness = `0.09` (nearly symmetric) and Kurtosis = `-0.20` (mesokurtic with a slight platykurtic lean).
4. **Gender Spending Comparison (Two-Sample t-test):** p = 0.10 (alpha = 0.05) — failed to reject H_0; no statistically significant difference in average spending between Male and Female customers.
5. **Product Category vs. Churn (Chi-Square Test):** p = 0.77 (alpha = 0.05) — failed to reject H_0; customer churn is independent of product category.
6. **Regional Spending Comparison (One-Way ANOVA):** p = 0.58 (alpha = 0.05) — failed to reject H_0; average `PurchaseAmount` does not vary significantly across North, South, East, and West regions.
7. **Campaign A/B Effectiveness (Two-Sample t-test):** p = 0.25 (alpha = 0.05) — failed to reject H_0; no statistically significant difference in average `PurchaseAmount` between Campaign Group A and Group B.
8. **Normality & Empirical Rule Check (Z-Scores & KDE): closely approximates a normal distribution with slightly lighter tails.
9. **Central Limit Theorem Simulation:** Drawing 50 random samples (n = 40) produced an approximately normal distribution of sample means centered at `1006.55`, closely converging to the true population mean of `1001.24`.
10. **95% Confidence Interval (`PurchaseAmount`):** Point estimate = `1001.24`; 95% confidence interval = `(986.17, 1016.31)`.

## Tech Stack
- `numpy`, `pandas`, `scipy`, `statsmodels`, `matplotlib`, `seaborn`
