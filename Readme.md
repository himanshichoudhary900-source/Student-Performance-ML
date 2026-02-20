# 🎓 Student Performance Prediction using Machine Learning

## 📌 Project Overview

This project aims to predict student academic performance (Low / Medium / High) using behavioral and demographic features from the xAPI Educational Dataset.

The objective was to build a classification model and identify the key factors influencing academic performance.

---

## 📊 Dataset

- Dataset: xAPI Educational Dataset
- Total Records: 480
- Target Variable: `Class` (Low, Medium, High)

The dataset includes:
- Student engagement metrics (raised hands, visited resources, discussions)
- Attendance information
- Parent involvement indicators
- Demographic features

---

## ⚙️ Project Workflow

1. Data Cleaning
   - Checked for missing values
   - Removed duplicate records

2. Exploratory Data Analysis (EDA)
   - Examined class distribution
   - Analyzed feature types

3. Data Preprocessing
   - One-Hot Encoding for categorical features
   - Label Encoding for target variable
   - Train-Test Split (80/20)
   - Feature Scaling (for Logistic Regression)

4. Model Comparison
   - Decision Tree
   - Random Forest
   - Logistic Regression

5. Model Evaluation
   - Accuracy Score
   - Confusion Matrix
   - Classification Report
   - Cross-Validation

---

## 🏆 Final Model Selection

Logistic Regression was selected as the final model due to better stability and generalization performance.

### 📈 Performance

- Test Accuracy: ~74%
- Cross-Validation Accuracy: ~67%

---

## 🔎 Key Insights

- Student engagement features (VisITedResources, raisedhands, Discussion) were the strongest predictors.
- Fewer absence days significantly increased the likelihood of higher performance.
- Behavioral features had more impact than demographic features.
- Simpler models generalized better on this small dataset.

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib (optional)

---

## 📌 Conclusion

This project demonstrates a complete end-to-end machine learning workflow including preprocessing, model comparison, evaluation, and interpretation.

The results highlight the importance of student engagement in predicting academic success.

---

## 🚀 Future Improvements

- Hyperparameter tuning
- Deployment using Streamlit
- Testing on larger datasets