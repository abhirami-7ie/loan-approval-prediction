# loan-approval-prediction
🏦 Loan Approval Prediction

A machine learning project that predicts loan approval status by comparing eight classification models.

📌 Short Description

Loan decisions depend on many applicant, financial and credit factors. This project learns patterns from historical loan records to predict whether an application is likely to be approved (1) or not approved (0).

* 🛠️ Tech Stack
* 🐍 Python: Core programming language
* 🐼 pandas: Data loading and inspection
* 🤖 scikit-learn: Encoding, scaling, model training and evaluation
* ⚖️ SMOTE (imbalanced-learn): Class balancing
* 🚀 XGBoost: Gradient-boosted decision trees
* 📂 Data Source

Source: Loan Approval Classification dataset from Kaggle (by Taweilo), file loan_data.csv

Target variable: loan_status

* Group         	Features
* Applicant     	Age, gender, education, employment experience
* Financial     	Annual income, loan amount, interest rate
* Loan details  	Home ownership, loan intent, loan-to-income percentage
* Credit profile 	Credit history length, credit score, previous loan defaults

🔄 Project Workflow
* Load: Read the dataset using pandas
* Inspect: Checked for missing values (none found)
* Encode: Label encoding for categorical columns
* Separate: Split into features (X) and target (y)
* Balance: Applied SMOTE, giving 34,711 records per class
* Scale: Applied StandardScaler
* Model: Trained and compared eight classifiers


📊 Model Comparison

* Model	Accuracy
* AdaBoost (Random Forest estimator)	94.00%
* XGBoost	93.00%
* Support Vector Classifier	91.00%
* K-Nearest Neighbours	90.25%
* Decision Tree	90.00%
* Random Forest	90.00%
* Gradient Boosting	90.00%
* Logistic Regression	89.00%

🏆 Best Model: AdaBoost
Accuracy: 94%
Precision (weighted average): 0.94
Recall (weighted average): 0.94

Confusion matrix (13,885 test records)

Actual\Predicted......0..........1

0..........................6,441......584

1............................4.........6,556


✨ Features and Highlights
Compares linear, tree-based, distance-based and boosting models
Handles class imbalance with SMOTE
Predicts the status of a new applicant record using the fitted scaler and trained model
