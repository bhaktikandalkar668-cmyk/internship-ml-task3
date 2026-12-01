# Task 3 - Model Improvement
# Project Overview 
This project focuses on improving the Titanic Survival Prediction model using feature engineering and hyperparameter tuning.
The objective was to improve the performance of the Logistic Regression model developed in Task 2.
# Techniques Used:
> Feature Engineering
> Data Preprocessing
> Logistic Regression
> GridSearchCV
> 5-Fold Cross-Validation
> Hyperparameter Tuning
> Model Evaluation
# Feature Engineering
The following features were created:
> FamilySize
> IsAlone
> Title
> FarePerPerson
# Model Improvement
GridSearchCV was used to identify suitable Logistic Regression hyperparameters using 5-fold cross-validation and F1-score.
# Evaluation Metrics
The model was evaluated using:
> Accuracy
> Precision
> Recall
> F1 Score
> Confusion Matrix
# Project Files
1. Task_3_Model_Improvement.ipynb – Complete implementation
2. task3_model_comparison.csv – Model performance comparison
3. task3_cross_validation_results.csv – Hyperparameter tuning results
4. task3_improved_predictions.csv – Actual and predicted values
5. improved_logistic_regression.pkl – Saved trained model

# Tools & Technologies
Python, Google Colab, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Joblib.

# Conclusion
This task demonstrates how feature engineering and hyperparameter tuning can be used to evaluate and improve a machine learning model. The final performance is compared with the original Logistic Regression model from Task 2.
