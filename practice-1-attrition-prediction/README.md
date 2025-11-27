# Machine Learning Report: Employee Attrition Prediction  
### Alejandro Ladrón de Guevara Jiménez

---

## 1. Introduction
This project analyzes an employee attrition dataset and builds several machine learning models to predict whether an employee will leave the company ("Attrition"). The target variable is categorical (Yes/No), making this a binary classification problem. The dataset is imbalanced, with most employees labeled as "No".

---

## 2. Dataset Overview
The dataset is loaded from `attrition_availabledata_08.csv` and contains demographic, job-related, and satisfaction-related attributes.

### Key feature categories:
- **Numerical features:** Age, TotalWorkingYears, YearsSinceLastPromotion, MonthlyIncome, YearsWithCurrManager, hrs, etc.
- **Categorical features:** JobRole, MaritalStatus, BusinessTravel, EducationalField, Gender, Department, OverTime, etc.

### Data quality checks:
- Missing values were quantified and columns with more than 15% missing data were removed.
- Columns with fewer than 15% missing values were imputed using the mean.
- Constant columns and ID-like columns (e.g., EmployeeID) were removed.
- The dataset was explored through histograms, boxplots, correlation heatmaps, and category distributions.

---

## 3. Exploratory Data Analysis (EDA)
Key findings:
- Some numerical variables show strong correlations (e.g., Age and TotalWorkingYears).
- Categorical variables such as JobRole and EducationalField have high cardinality.
- Attrition is imbalanced, with a much larger proportion of "No".
- Variables such as JobSatisfaction, WorkLifeBalance, and YearsSinceLastPromotion show meaningful relationships with Attrition.
- Hours worked (hrs) is one of the strongest predictors of Attrition.

---

## 4. Data Preprocessing
The preprocessing pipeline includes:
1. **Dropping irrelevant or problematic columns**
2. **Handling missing values**
3. **One-Hot Encoding** for categorical variables
4. **Scaling numerical variables** (StandardScaler for advanced models)
5. **Train-test split** with stratification to preserve class balance

---

## 5. Baseline Model: Random Forest
A pipeline combining OneHotEncoder and RandomForestClassifier was trained.

### Results:
- Balanced Accuracy (Cross-Validation): ~0.82  
- Test Accuracy: ~0.88  
- Test Balanced Accuracy: ~0.86  

A GridSearchCV was performed to optimize hyperparameters such as:
- n_estimators  
- max_depth  
- min_samples_split  
- min_samples_leaf  
- max_features  

The optimized model improved performance slightly.

---

## 6. Basic Models: KNN and Decision Trees
A systematic evaluation was performed combining:
- Three scalers: MinMax, Standard, Robust  
- Two imputers: mean, median  
- Two models: KNN, DecisionTreeClassifier  

### Findings:
- Decision Trees performed best with RobustScaler + median imputation.
- KNN achieved the highest balanced accuracy overall (~0.92).
- Decision Trees tend to be computationally cheaper, especially for deeper trees, while KNN becomes more expensive as the number of neighbors increases.

---

## 7. Hyperparameter Optimization for KNN and Decision Trees
GridSearchCV was applied to both models.

### Best results:
- **KNN:**  
  - n_neighbors = 9–11  
  - weights = distance  
  - metric = manhattan  
  Balanced Accuracy ≈ 0.92  

- **Decision Tree:**  
  - max_depth ≈ 30  
  - min_samples_split = 2–3  
  Balanced Accuracy ≈ 0.89  

KNN outperformed Decision Trees but required more computation.

---

## 8. Advanced Models: Linear Models and SVMs
After encoding and scaling:

### Default hyperparameter performance:
- Logistic Regression (no regularization): Balanced Accuracy ≈ 0.62  
- Logistic Regression (L1): ≈ 0.62  
- SVM Linear: ≈ 0.50  
- SVM RBF: ≈ 0.66  

### After hyperparameter tuning:
- SVM RBF improved significantly (C = 15, gamma = scale)
- Logistic Regression and Linear SVM showed limited improvement

---

## 9. Feature Importance
### Logistic Regression:
Most important features:
- BusinessTravel (Rarely, Frequently)
- YearsSinceLastPromotion
- TotalWorkingYears
- MaritalStatus (Single)

### Linear SVM:
Most important features:
- TotalWorkingYears
- hrs
- YearsWithCurrManager

### SVM RBF (Permutation Importance):
Most important features:
- hrs
- TotalWorkingYears
- MaritalStatus

---

## 10. Conclusions
- The dataset is imbalanced but manageable with balanced accuracy.  
- KNN achieved the best performance (~0.92 balanced accuracy).
- Although Random Forest also performed strongly, KNN was selected as the final model due to its superior balanced accuracy and its ability to capture local patterns in the feature space.
- Decision Trees are computationally cheaper and still competitive.  
- Random Forests perform well and are robust without heavy tuning.  
- SVM RBF improves with tuning but is slower.  
- Several features strongly influence attrition, especially working hours, total working years, and job satisfaction metrics.

Overall, the project demonstrates a complete ML workflow: EDA, preprocessing, model comparison, hyperparameter tuning, and interpretability.

---

## 11. Final Model and Predictions

After evaluating all models, the **final chosen model** for prediction was:

### ✅ **K-Nearest Neighbors (KNN)**  
- n_neighbors = 10  
- weights = distance  
- metric = manhattan  
- Preprocessing:  
  - StandardScaler for numerical features  
  - OneHotEncoder for categorical features  
  - Mean/most-frequent imputation  

This model was trained on the **entire cleaned dataset** and then used to predict attrition on the competition dataset `attrition_competition_08.csv`.

### ✅ **Prediction Results**
The model predicted the first 100 employees as follows:

- **Yes (will leave): 23**  
- **No (will stay): 77**

### ✅ Interpretation of the Prediction Distribution
The distribution of predictions (23% Yes, 77% No) is consistent with:

- The **original imbalance** in the dataset  
- The model’s learned patterns  
- The fact that attrition events are relatively rare in real companies  

This suggests that:

- The model is **not overpredicting the minority class**, which is a common issue in imbalanced datasets.  
- The model is **capturing realistic attrition behavior**, identifying a smaller subset of employees as high-risk.  
- The 23 predicted “Yes” cases likely correspond to employees with:  
  - high working hours  
  - low job satisfaction  
  - poor work-life balance  
  - fewer years since last promotion  
  - or other risk factors identified in the feature importance analysis  

These predictions can be used for targeted retention strategies.

---

## Author

Alejandro Ladrón de Guevara Jiménez
