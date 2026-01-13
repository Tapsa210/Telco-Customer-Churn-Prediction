# Telco-Customer-Churn-Prediction

Project Overview
This project aims to predict customer churn for a telecommunications company using Logistic Regression. By identifying customers at high risk of leaving, the business can take proactive retention measures. The model analyzes various factors such as tenure, contract type, and payment methods to determine their impact on customer loyalty.

🛠️ Tech Stack
Language: Python 3.12

Libraries: * Pandas & NumPy for Data Manipulation.

Statsmodels for Statistical Modeling (Logit).

Scikit-learn for Model Evaluation.

🧹 Data Preprocessing
Data Cleaning: Handled missing values in TotalCharges by converting them to numeric and filling with 0.

Feature Engineering: * Unified categorical strings (lowercasing and stripping spaces).

Transformed categorical variables using One-Hot Encoding (get_dummies) while avoiding the dummy variable trap.

Calculated Odds Ratios to interpret the impact of each feature.

📈 Model Results
The model was trained using Logistic Regression (MLE).

Key Performance Metrics:
Accuracy: 80%

Precision (Churn): 0.66

Recall (Churn): 0.55

Pseudo R-squared: 0.275

Confusion Matrix:
True Negatives (Stayed): 4639

True Positives (Left): 1029

False Positives: 535

False Negatives: 840

💡 Key Insights (Odds Ratio Analysis)
The model revealed significant drivers for churn:

Contract Type: Customers with a Two-year contract are ~80% less likely to churn (Odds Ratio: 0.20) compared to month-to-month users.

Internet Service: Using Fiber Optic increases the likelihood of churn by 2.5 times, suggesting potential service dissatisfaction in that segment.

Tenure: For every additional month a customer stays, their odds of churning decrease by ~6% (Odds Ratio: 0.94).

Payment Method: Electronic checks are a strong indicator of churn risk (Odds Ratio: 1.46).

🚀 Future Work
Implement Train-Test Split to validate model generalization.

Experiment with non-linear models like Random Forest or XGBoost to improve recall for the churn class.

Perform feature scaling on MonthlyCharges and TotalCharges.
