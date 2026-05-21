# 🌸 Iris Classification Project

## 📌 Objective
The goal of this project is to build a machine learning classification model to predict iris flower species using sepal and petal measurements.

---

## 📊 Dataset
Dataset used:
Iris Classification Dataset from Kaggle

Features:
- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

Target:
- Iris Species

---

## 🔍 Exploratory Data Analysis (EDA)
The following EDA steps were performed:
- Dataset shape
- Data information
- Statistical summary
- Missing value analysis
- Class distribution

---

## 📈 Visualizations
The following plots were used:
- Scatter Plot
- Box Plot
- Histogram
- Pair Plot

These visualizations helped analyze feature relationships and class separability.

---

## 🤖 Machine Learning Models Used
The following classification models were trained and compared:
- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree Classifier

---

## 📊 Evaluation Metrics
Models were evaluated using:
- Accuracy Score
- Confusion Matrix
- Precision
- Recall
- F1-Score

---

## 💾 Saved Model
Best model saved using Joblib:

```python
joblib.dump(lr, "iris_model.pkl")