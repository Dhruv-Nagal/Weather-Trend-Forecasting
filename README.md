# 🌦️ Weather Trend Forecasting

An end-to-end Data Science project focused on weather data analysis, temperature prediction, and time series forecasting using Machine Learning and ARIMA.

---

## 📌 Project Overview

The objective of this project is to analyze historical weather observations from multiple cities around the world, identify important weather patterns, and build predictive models capable of estimating temperature and forecasting future weather trends.

The project covers the complete Data Science workflow including:

- Data Understanding
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Machine Learning
- Model Evaluation
- Time Series Forecasting

---

## 📂 Dataset

**Dataset:** Global Weather Repository

**Records:** 153,387

**Features:** 41

Target Variable:

- temperature_celsius

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- XGBoost
- Statsmodels
- Jupyter Notebook

---

## 📁 Project Structure

```text
Weather-Trend-Forecasting/
│
├── data/
├── notebooks/
├── images/
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 📊 Exploratory Data Analysis

The analysis included:

- Missing Value Analysis
- Outlier Detection
- Correlation Analysis
- Temperature Distribution
- Weather Pattern Analysis

### Sample Visualizations

### Correlation Heatmap

![Correlation Heatmap](images/correlation_heatmap.png)

### Temperature Correlation

![Temperature Correlation](images/temperature_correlation.png)

---

## ⚙️ Feature Engineering

The following transformations were performed:

- Datetime Feature Extraction
- Sunrise & Sunset Hour Extraction
- Daylight Duration Calculation
- One-Hot Encoding
- Standard Scaling

---

## 🤖 Machine Learning Models

| Model | MAE | RMSE | R² Score |
|------|------:|------:|------:|
| Linear Regression | 4.493 | 5.692 | 0.642 |
| Decision Tree | 1.832 | 2.769 | 0.915 |
| Random Forest | **1.259** | **1.829** | **0.963** |
| XGBoost | 1.592 | 2.166 | 0.948 |

### Best Performing Model

🏆 Random Forest Regressor

- MAE: 1.259
- RMSE: 1.829
- R² Score: 0.963

---

## 📈 Time Series Forecasting

Time series forecasting was performed on the Tokyo temperature data using ARIMA.

Workflow:

- Stationarity Test (ADF)
- First-order Differencing
- ARIMA Model Selection
- 30-Step Forecast
- Residual Analysis

Selected Model:

**ARIMA(3,1,3)**

---

## 📸 Forecast

![ARIMA Forecast](images/arima_forecast.png)

---

## 🚀 Key Results

- Random Forest achieved the highest predictive performance.
- XGBoost also demonstrated strong predictive capability.
- ARIMA successfully forecasted future temperatures after differencing.
- Feature engineering significantly improved model performance.

---

## 🔮 Future Improvements

- SARIMA
- Prophet
- LSTM
- Transformer-based Forecasting
- Hyperparameter Optimization

---

## 👨‍💻 Author

**Dhruv Nagal**

Aspiring Data Scientist

LinkedIn:
https://www.linkedin.com/in/dhruv-nagal-592b30249/

GitHub:
https://github.com/Dhruv-Nagal