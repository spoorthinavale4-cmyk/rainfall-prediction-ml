# Rainfall Prediction Classifier

A machine learning classification project that predicts whether it will rain today based on historical weather data from Australian weather stations.

This project compares the performance of:

- Random Forest Classifier
- Logistic Regression



# Dataset

The dataset used is a cleaned subset of the Australian Weather dataset provided by IBM Skills Network.

Locations filtered:
- Melbourne
- Melbourne Airport
- Watsonia

Target Variable:
- `RainToday` (Yes / No)



# Project Workflow

1. Data Cleaning
   - Dropped missing values
   - Renamed columns
   - Filtered selected locations

2. Feature Engineering
   - Converted `Date` to datetime
   - Created new feature: `Season`
   - Applied one-hot encoding for categorical variables
   - Standard scaled numerical features

3. Model Building
   - Created sklearn Pipeline
   - Used ColumnTransformer for preprocessing
   - Applied GridSearchCV with StratifiedKFold

4. Model Evaluation
   - Accuracy
   - Precision
   - Recall
   - F1-score
   - Confusion Matrix
   - Feature Importance (Random Forest)



# Models & Results

# Random Forest

- Test Accuracy: **84.46%**
- Recall (Rain = Yes): **0.51**

# Logistic Regression

- Test Accuracy: **83.00%**
- Recall (Rain = Yes): **0.51**



# Key Observations

- Random Forest achieved higher overall accuracy.
- Both models had identical true positive rates for rainfall prediction.
- Dataset imbalance affected recall for rainy days.
- Random Forest captured nonlinear relationships more effectively.



# Technologies Used

- Python
- pandas
- scikit-learn
- matplotlib
- seaborn (optional)
- VS Code
- Git

---

#  How to Run

1. Clone repository: https://github.com/spoorthinavale4-cmyk/rainfall-prediction-ml.git

2. Install dependencies:


3. Run the notebook in VS Code or Jupyter.


#  Future Improvements

- Use SMOTE for class imbalance
- Optimize recall using different scoring metric
- Try Gradient Boosting / XGBoost
- Deploy model using Flask or FastAPI



# Author

Built as part of a Machine Learning final project.
