# 🚢 Titanic Survival Prediction Project

## 📌 Objective
The goal of this project is to build a machine learning classification model to predict whether a passenger survived the Titanic disaster using passenger attributes and feature engineering techniques.

---

## 📊 Dataset
Dataset used:
Titanic Survival Dataset from Kaggle

Target Variable:
- Survived

Features used:
- Passenger Class
- Sex
- Age
- Fare
- Embarked
- Title
- Family Size
- Cabin Presence

---

## 🔍 Exploratory Data Analysis (EDA)
The following EDA steps were performed:
- Dataset inspection
- Statistical summary
- Missing value analysis
- Survival distribution analysis

---

## 📈 Visualizations
The following plots were used:
- Survival Count Plot
- Age Histogram
- Box Plot
- Scatter Plot

These visualizations helped understand passenger survival patterns and feature relationships.

---

## ⚙️ Feature Engineering
The following features were created:
- Title extraction from passenger names
- Family size feature
- Cabin presence feature

---

## 🧹 Data Preprocessing
The following preprocessing techniques were applied:
- Handling missing values
- Encoding categorical variables using one-hot encoding

---

## 🤖 Machine Learning Models Used
The following classification models were trained and compared:
- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

---

## 📊 Evaluation Metrics
Models were evaluated using:
- Accuracy Score
- Confusion Matrix
- Precision
- Recall
- F1-Score

Feature importance analysis was also performed using Random Forest.

---

## 💾 Saved Model
Best model saved using Joblib:

```python
joblib.dump(rf, "titanic_model.pkl")