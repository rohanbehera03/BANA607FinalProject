# PantryPilot Customer Analytics | BANA 607 Final Project

**TeamViceCity | BANA 607: Introduction to Business Analytics | Fall 2026**

## Project Overview

This Python-based business analytics case study evaluates customer spending, retention, delivery performance, and checkout design for **PantryPilot**, a grocery-delivery business described in the course case serving four Southern California regions. TeamViceCity analyzed a messy customer dataset and translated statistical findings into **four executive recommendations**.

The project emphasizes not only statistical testing, but also how data quality, confounding factors, and missing observations can change a business decision.

## Business Questions & Recommendations

| Decision | Key evidence from the final report | Recommendation |
| --- | --- | --- |
| **Launch Checkout B?** | Unadjusted 30-day spending was **$15.48 higher** per Checkout B customer, but the adjusted association was **$16.49 lower** per customer after accounting for customer differences. | **Do not roll out yet.** Rerun the experiment with properly balanced, randomly assigned groups. |
| **Reduce customer support spending by 20%?** | Support tickets and monthly spending were positively correlated overall, yet the adjusted regression estimated **$8.78 less monthly spending per additional ticket**, holding other factors constant. | **Do not cut based on the simple correlation.** Examine ticket causes and satisfaction before a budget change. |
| **Where should a new delivery hub go?** | Average delivery time was approximately **50 minutes in Inland Empire** versus **40 minutes in Orange County**; regional differences were statistically significant. | **Investigate Inland Empire first**, alongside demand, route, rent, and construction feasibility. |
| **Where should the growth budget go?** | Premium renewal was **60.39%**, compared with **42.22% for non-Premium**; the initial regression estimated **$27.05 higher monthly spending** for Premium versus Basic members, controlling for other variables. | **Prioritize testing Premium retention initiatives**, rather than funding all three proposed growth ideas without further evidence. |

> **Interpretation note:** These are findings and recommendations reported in the team's academic case analysis, not causal effects proven in a real business. The adjusted checkout estimate varies with the model and available records.

## Tools & Analytical Techniques

- **Python** for cleaning, analysis, and reproducible statistical workflows
- **pandas / NumPy** for data transformation and descriptive statistics
- **Matplotlib / Seaborn** for distributions, boxplots, heatmaps, scatterplots, and diagnostic charts
- **SciPy** for statistical hypothesis tests
- **statsmodels** for regression and model diagnostics
- **Methods:** IQR and z-score detection, missingness analysis, Pearson correlation, t-tests, Welch ANOVA, chi-square tests, simple and multiple linear regression, model diagnostics, and A/B-test adjustment

## Dataset

The original case file was designed to contain **one row per customer and 19 fields**. The submitted cleaned CSV contains **2,400 unique customer records and 20 columns**, including the added `satisfaction_imputed` flag.

**Available dataset:** `TeamViceCity_PantryPilot_Cleaned.csv`

Selected fields include:

| Category | Fields |
| --- | --- |
| Customer profile | `customer_id`, `region`, `age`, `household_size`, `household_income`, `tenure_months` |
| Account/channel | `device`, `membership_tier`, `payment_method`, `renewed` |
| Purchasing & support | `orders_per_month`, `avg_monthly_spend`, `promo_emails_opened`, `support_tickets` |
| Fulfillment & feedback | `distance_to_hub_miles`, `delivery_time_min`, `satisfaction_score`, `satisfaction_imputed` |
| Checkout experiment | `ab_group`, `test_spend` |

`ab_group` identifies Checkout A or B; `test_spend` is spending over the 30-day experiment, not historical average monthly spending. Some unknown values remain missing intentionally.

## Data Preparation

The report documents the following decisions:

1. **Removed 36 exact duplicate rows**, reducing the dataset from **2,436 to 2,400** customer records.
2. **Converted spending values to numeric format**, removing dollar signs and comma formatting.
3. **Standardized category labels**, including region spelling/capitalization and Basic/Plus/Premium membership tiers.
4. **Screened unusual values** with both the IQR rule and z-scores, distinguishing likely data errors from plausible high-frequency customers.
5. **Addressed invalid entries** by setting some impossible ages, household sizes, spending amounts, and delivery times to missing. The report also describes six large amounts corrected as potential cents-versus-dollars recording errors.
6. **Evaluated missingness** using observed customer characteristics and the business context. Household income and unavailable delivery times were left missing; absent satisfaction scores were filled with a median of **7**, with an imputation flag recorded.

The guiding principle was to avoid discarding legitimate, high-value customers simply because their behavior was unusual.

## Analysis Workflow

1. **Data audit:** data types, variable classifications, duplicates, and inconsistent categories.
2. **Cleaning and quality control:** conversions, label validation, outlier review, missing-data decisions, and change log.
3. **Exploratory analysis:** summary statistics, histograms, categorical charts, and normality checks.
4. **Correlation analysis:** explore spending relationships and challenge the support-ticket claim using controls.
5. **Hypothesis testing:** compare App versus Web spending, delivery times across regions, and membership versus renewal.
6. **Regression modeling:** model customer spending with order frequency, support tickets, income, device, and membership tier; test sensitivity to missing income.
7. **Checkout A/B evaluation:** compare group means, inspect baseline imbalances, and estimate an adjusted Checkout B difference.
8. **Executive recommendations:** deliver caveated actions for product, support, operations, and growth leaders.

## Selected Results

- **Orders and spending:** cleaned-data Pearson correlation was approximately **0.87**; the simple linear model explained about **74.9%** of variation in monthly spending.
- **Delivery distance and time:** Pearson correlation was approximately **0.89**.
- **Monthly spending model:** the reported multiple regression had **R² ≈ 0.834** on complete cases. The analysis also checked residuals and multicollinearity.
- **Device comparison:** App customers averaged about **$290.55/month** versus **$220.53/month** for Web customers before adjustment; this observational comparison should not be treated as causal.
- **Checkout group imbalance:** **73.2%** of Checkout B users were App users versus **24.3%** of Checkout A users. This imbalance strongly affected interpretation of the initially positive difference.

## Repository Files

```text
BANA607-PantryPilot/
├── README.md
├── TeamViceCity_Report.pdf
├── TeamViceCity_PantryPilot_Cleaned.csv
└── BANA 607 Final Group Project The PantryPilot Case.pdf
```

**Not provided:** The original raw `PantryPilot_Customers.csv` and the team's Python analysis script. Those are needed to independently rerun the complete data-cleaning and modeling pipeline. The files listed above can be reviewed without them.

## How to Explore

1. Read `TeamViceCity_Report.pdf` for the detailed hypotheses, statistical outputs, visualizations, data-quality decision log, and executive recommendations.
2. Load `TeamViceCity_PantryPilot_Cleaned.csv` into Python with pandas to examine the prepared customer-level data.
3. If the raw CSV and complete Python script are added later, use those to reproduce preprocessing and statistical results end to end.

For example, to inspect the *existing cleaned dataset*:

```python
import pandas as pd

df = pd.read_csv("TeamViceCity_PantryPilot_Cleaned.csv")
print(df.shape)
print(df.head())
print(df.isna().sum())
```

The snippet only inspects the cleaned CSV; it does **not** reproduce the complete analysis in the report.

## Limitations

- The checkout groups were not comparable on important baseline characteristics, limiting causal interpretation of the apparent lift.
- Missing household income and other incomplete fields can affect regression estimates; the report compares alternative treatments.
- Observational correlations and regression coefficients do not establish causation.
- Recommendations about a physical hub require additional cost, route, and demand information.
- The raw source dataset and full analysis script are not included in the supplied materials.

## Contributors

**TeamViceCity**

- Brenton Miller
- Joseph Aguayo
- Geghart Matousian Khoygaani
- Juan Saavedra
- Rohan Behera

## Academic Context

Prepared for **BANA 607: Introduction to Business Analytics (Fall 2026)**. The business scenario and records are from a course case. Figures above summarize the team's final report and should be understood in that context.
