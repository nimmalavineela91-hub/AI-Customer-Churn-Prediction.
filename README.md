# AI Customer Churn Prediction

## Project Overview
An end-to-end machine learning project to predict
customer churn, explain key risk factors, and
evaluate retention strategies.

## Technologies
Python, Pandas, Scikit-learn, Matplotlib,
SHAP, Google Colab

## Model Performance
- Accuracy: 81%
- ROC-AUC: 0.8421
- PR-AUC: 0.6343
- Churn recall (default threshold): 55.9%
- Churn recall (0.25 threshold): 81.0%

## Key Insights
Important churn-related features include:
- Customer tenure
- Monthly charges
- Total charges
- Internet service type
- Contract type

## Business Recommendations
- Improve customer onboarding.
- Offer suitable longer-term plans.
- Evaluate targeted retention incentives.
- Provide proactive customer support.

## Retention Offer Analysis
Compared simulated 5%, 10%, and 15%
discount offers.

The 5% discount had the highest estimated ROI.
The 15% discount had the highest estimated
net benefit.

Financial estimates depend on simulation
assumptions.

## Limitations
Further validation is required before production
deployment. Increasing churn recall also
increases false-positive alerts.

## Project Notebook
See Copy_of_AI_Customer_Churn_Prediction.ipynb
for the complete implementation.
