# 🎬 Netflix Dataset Machine Learning Project



## 📌 Project Overview
This project focuses on analyzing the **Netflix dataset** and building predictive machine learning models.  
It includes **EDA, feature engineering, visualization, and model training**, followed by evaluation and comparison of three different models.

- **Dataset**: Netflix titles dataset  
- **Techniques Used**: EDA, Feature Engineering, Feature Selection, Data Scaling, Dimensionality Reduction, ML Models  
- **Models Implemented**:  
  1. Linear Regression  
  2. Random Forest Regressor  
  3. Gradient Boosting Regressor  





## 🔎 Problem Statement

The goal of this project is to analyze the **Netflix dataset** and build models that can predict outcomes such as **content type classification and other derived targets**, while extracting meaningful insights that can guide business decisions.



## 🛠 Steps Followed in the Project

### 1. Know Your Data
- Imported required libraries  
- Loaded dataset  
- Checked dataset shape (rows & columns)  
- Verified duplicates and missing values  
- Explored dataset information  

### 2. Understanding Variables
- Created variable descriptions  
- Checked unique values for each column  
- Applied wrangling steps  

### 3. Data Visualization (15 Charts)
- Created univariate, bivariate, and multivariate plots  
- Used count plots, bar charts, heatmaps, and pairplots  
- Correlation heatmap and pairplot for deeper relationships  

### 4. Hypothesis Testing
- Defined 3 hypotheses based on dataset observations  
- Performed appropriate statistical tests  
- Reported p-values and test outcomes  

### 5. Feature Engineering & Data Preprocessing
- Handled missing values using imputation  
- Treated outliers appropriately  
- Preprocessed text: contraction expansion, lowercasing, punctuation removal, stopwords, tokenization, normalization  
- Encoded categorical data with **LabelEncoder**  
- Feature selection with **Chi-Square test**  

### 6. Data Transformation & Scaling
- Applied transformations where required  
- Used **StandardScaler** to standardize numerical features  

### 7. Dimensionality Reduction
- Checked necessity  
- Applied selectively (PCA not required as features manageable)  

### 8. Data Splitting & Handling Imbalance
- Train-test split ratio: **80:20**  
- Applied **SMOTE** for class imbalance correction  

### 9. Machine Learning Models
- **Model 1: Linear Regression**  
  - R² = 0.69, MSE = 0.07  
  - Hyperparameter tuning with Ridge Regression (GridSearchCV)  

- **Model 2: Random Forest Regressor**  
  - R² = 0.97, MSE = 0.006  
  - Hyperparameter tuning with GridSearchCV  
  - Best params: `{'n_estimators': 200, 'max_depth': None, 'max_features': 'log2'}`  

- **Model 3: Gradient Boosting Regressor**  
  - R² = 0.98, MSE = 0.0037  
  - Hyperparameter tuning with GridSearchCV  
  - Best params: `{'learning_rate': 0.1, 'max_depth': 5, 'n_estimators': 200}`  

### 10. Model Comparison & Business Impact
- **Gradient Boosting chosen as final model**  
- Metrics (R², MSE, RMSE) evaluated  
- Explained business value of each metric  

---

## 📊 Results

| Model                      | R² Score | MSE    | Notes                               |
|-----------------------------|----------|--------|-------------------------------------|
| Linear Regression           | 0.69     | 0.07   | Baseline model                      |
| Random Forest Regressor     | 0.97     | 0.006  | Strong improvement                  |
| Gradient Boosting Regressor | 0.98     | 0.0037 | Best performing model, final choice |

---

## 📌 Conclusion

This project demonstrates the complete ML pipeline — from EDA to deployment-ready models.
The insights gained through visualization and hypothesis testing can help Netflix:

- Optimize content recommendation

- Analyze regional preferences

- Support strategic content production decisions

- The final Gradient Boosting model achieved the highest accuracy and is recommended for real-world implementation.
