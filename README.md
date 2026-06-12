# 🌦️ Weather Forecasting System using Machine Learning

## 📌 Project Overview

This project develops a Machine Learning based Weather Forecasting System capable of predicting whether it will rain or not using atmospheric conditions.

The project follows a complete Data Science workflow including:

* Exploratory Data Analysis (EDA)
* Data Preprocessing
* Feature Engineering
* Model Training
* Hyperparameter Optimization
* Model Evaluation
* Prediction System Development

Several Machine Learning algorithms were implemented and compared to identify the most effective model for rainfall prediction.

---

## 🎯 Objectives

* Analyze weather conditions affecting rainfall.
* Compare multiple Machine Learning algorithms.
* Handle class imbalance in the dataset.
* Optimize model performance using hyperparameter tuning.
* Build a reusable rainfall prediction system.

---

## 📊 Dataset Information

The dataset contains **2,500 weather observations** and **5 weather-related features**.

### Features

| Feature     | Description                  |
| ----------- | ---------------------------- |
| Temperature | Atmospheric temperature      |
| Humidity    | Moisture content in the air  |
| Wind_Speed  | Wind velocity                |
| Cloud_Cover | Percentage of cloud coverage |
| Pressure    | Atmospheric pressure         |

### Target Variable

| Variable | Values         |
| -------- | -------------- |
| Rain     | Rain / No Rain |

---

## 🔍 Exploratory Data Analysis

The following analyses were performed:

* Dataset structure inspection
* Statistical summary
* Duplicate record detection
* Pairplot visualization
* Rainfall distribution analysis
* Outlier detection using boxplots
* Correlation matrix analysis

### Key Insights

* Dataset contains approximately:

  * 87% No Rain
  * 13% Rain
* No major outliers were detected.
* Features show low multicollinearity.
* Humidity and Cloud Cover exhibit the strongest relationship with rainfall.

---

## ⚙️ Data Preprocessing

### Steps Performed

1. Label Encoding of target variable.
2. Train-Test Split (80:20).
3. Feature Standardization using StandardScaler.
4. Handling class imbalance through Weighted Logistic Regression.

---

## 🤖 Machine Learning Models

### 1. Logistic Regression

A baseline classification model trained on standardized weather features.

**Results**

* Training Accuracy: 93.0%
* Testing Accuracy: 93.2%

**Strengths**

* Fast training
* Interpretable coefficients
* Strong baseline performance

---

### 2. Weighted Logistic Regression

To address class imbalance, class weights were adjusted using:

```python
class_weight='balanced'
```

**Results**

* Training Accuracy: 89.35%
* Testing Accuracy: 89.2%

**Advantages**

* Better rainfall detection
* Improved recall for minority class
* Reduced false negatives

---

### 3. Decision Tree Classifier

Implemented using Entropy criterion.

```python
criterion="entropy"
max_depth=6
```

**Results**

* Accuracy: 100%
* ROC-AUC: 1.00

**Insights**

* Humidity appeared as the root node.
* Highly interpretable model structure.

---

### 4. Random Forest Classifier

Ensemble learning approach combining multiple decision trees.

**Results**

* Test Accuracy: 99.8%
* MAE: 0.002
* ROC-AUC: ~1.00

**Advantages**

* Excellent generalization
* Robust predictions
* Reduced overfitting risk

---

### 5. Hyperparameter Tuned Random Forest

Optimization performed using RandomizedSearchCV.

#### Best Parameters

```python
{
    'max_depth': 5,
    'n_estimators': 14
}
```

**Performance**

* Accuracy: 99.8%
* Precision: 100%
* Recall: 98%
* F1-Score: 99%

---

## 📈 Model Comparison

| Model                        | Accuracy |
| ---------------------------- | -------- |
| Logistic Regression          | 93.2%    |
| Weighted Logistic Regression | 89.2%    |
| Decision Tree                | 100%     |
| Random Forest                | 99.8%    |
| Tuned Random Forest          | 99.8%    |

---

## 🏆 Best Model

### Random Forest Classifier

The Random Forest model demonstrated the best balance between:

* Accuracy
* Precision
* Recall
* Generalization capability

It was selected as the final production model for rainfall prediction.

---

## 📌 Feature Importance Ranking

The most influential weather indicators were:

1. Humidity
2. Cloud_Cover
3. Temperature
4. Wind_Speed
5. Pressure

---

## 🔮 Prediction System

A custom prediction function was developed allowing users to enter:

* Cloud Cover
* Humidity
* Temperature

and receive a prediction:

```text
🌧 Rain
or
☀ No Rain
```

---

## 🛠 Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* Scikit-Learn

---

## 📂 Project Structure

```text
Weather-Forecasting-System/
│
├── weather_forecast_system.ipynb
├── dataset.csv
├── README.md
│
├── images/
│   ├── pairplot.png
│   ├── correlation_matrix.png
│   ├── decision_tree.png
│   ├── feature_importance.png
│
└── models/
    └── random_forest_model.pkl
```

---

## 🚀 Future Improvements

* Integrate XGBoost and LightGBM
* Deploy using Streamlit
* Create Flask/FastAPI backend
* Add real-time weather API integration
* Enable hourly and multi-day forecasting

---
NOTE : The dataset contains strongly predictive weather features, resulting in near-perfect classification performance for tree-based models
---
## 👨‍💻 Author

**Umesh Kumar**

Machine Learning | Data Analytics | Python Developer

If you found this project useful, consider giving it a ⭐ on GitHub.
