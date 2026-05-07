# Predicting Health Insurance Policy Lapse

## Project Overview
[cite_start]This analysis examines a health insurance portfolio of 228,711 policy records to identify the structural drivers of customer lapse[cite: 565, 567]. [cite_start]The goal is to predict which policyholders are at risk of churning to protect recurring premium revenue and reduce high acquisition costs[cite: 563, 1004].

## Analytical Approach
[cite_start]The study evaluates three distinct modeling methodologies to move beyond baseline logistic regression[cite: 566]:
* [cite_start]**LASSO Regularized Regression**: Used for automatic variable selection and stabilizing estimates under correlated predictors[cite: 618, 650].
* [cite_start]**Random Forest**: Captures non-linear relationships and handles autocorrelated residuals natively[cite: 617, 621].
* [cite_start]**K-Nearest Neighbors (KNN)**: Provides a distribution-free check on whether proximity in predictor space alone identifies lapse risk[cite: 619, 683].

## Key Findings
* [cite_start]**Top Predictors**: Annual net premium, customer tenure (years continuously insured), and contract duration (policy exposure period) are the most consistent drivers of lapse[cite: 583, 723].
* [cite_start]**Risk Profiles**: Lapse risk is highest at policy inception, rises with premium increases, and spikes among the oldest policyholders[cite: 646, 647, 648].
* [cite_start]**Model Performance**: LASSO regression achieved the strongest discriminatory performance with an **AUC of 0.797**[cite: 717, 722].
* [cite_start]**Operational Threshold**: While the default classification threshold is 0.50, a **0.20 threshold** is recommended to double the detection of at-risk policyholders while maintaining ~90% specificity[cite: 561, 677, 716].

## Strategic Recommendations
1. [cite_start]**Targeted Outreach**: Prioritize first-year policyholders on short-duration International-tier contracts for immediate retention efforts[cite: 562, 724].
2. [cite_start]**Engagement Programs**: Implement an early-tenure engagement strategy for new customers within their first 24 months[cite: 679, 897].
3. [cite_start]**Pricing Reviews**: Conduct dedicated pricing and coverage value reviews for high-risk segments, specifically International tier accounts[cite: 562, 679].
4. [cite_start]**Scoring Workflow**: Use LASSO to score the full book monthly for outreach lists, supplemented by Random Forest partial dependence plots to guide specific retention conversations[cite: 562, 720].
