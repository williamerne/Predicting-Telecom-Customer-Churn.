# Telecom Customer Churn Analysis

**Team:** Will Erne, Kaitlyn Khrenovsky, Sam Bianco · Miami University, Farmer School of Business
**Tools:** Python, scikit-learn, Google Colab

## Business Problem
A subscription telecom company was losing customers, and keeping a customer costs
less than finding a new one. We set out to find which customer traits signal churn
so the company could spend its retention budget on the customers most likely to leave.

## Data
- 7,043 customers, 17 columns; 26.5% churned (moderate class imbalance)
- Account, service, and behavioral fields: contract type, tenure, satisfaction score,
  average payment delay, income, call minutes, and more

## Approach
- **Cleaning:** imputed missing values in 877 customers (median for skewed variables,
  mean for symmetric ones, a "Missing" category for payment method); log-transformed
  skewed income and payment delay; one-hot encoded categoricals; dropped one perfectly
  collinear variable
- **Exploration:** compared churn rates across contract types, satisfaction levels,
  and payment-delay bands
- **Model:** logistic regression on standardized predictors with a stratified 80/20
  train/test split, so the coefficients could be compared directly as drivers of churn

## Key Findings
- **84.1% test accuracy**; caught 64% of actual churners
- **Contract type:** month-to-month customers churned at 42.7%, vs. 11.3% (1-year)
  and 2.8% (2-year)
- **Satisfaction was the strongest predictor:** each 1-SD increase cut the odds of
  churning by about two-thirds
- **Payment delay was the strongest risk factor:** 0% churn among on-time payers,
  rising to 35.9% at 2–5 days late and 58.5% at 10+ days late

## Recommendations
1. Offer month-to-month customers incentives to move to longer contracts
2. Monitor satisfaction scores and reach out when they drop
3. Treat payment delays over two days as an early warning that triggers outreach,
   such as autopay or payment plans

## Limitations & Next Steps
There was no revenue data, so we couldn't rank at-risk customers by value. The data
is a single snapshot, and the model shows correlation, not causation. Next steps:
add billing data to calculate the revenue expected to be lost, build a combined risk
score, and test retention offers with controlled experiments.

## Files
- `ChurnProjectFinal.ipynb`: full analysis notebook
- `TechnicalReport.pdf`: written report
- `Telecom_Customer_Churn.pptx`: presentation slides
