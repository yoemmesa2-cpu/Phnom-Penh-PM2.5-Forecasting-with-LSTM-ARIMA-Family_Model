
# Phnom Penh PM2.5 Forecasting

This project focuses on forecasting PM2.5 air pollution levels in Phnom Penh using time series forecasting methods and deep learning approaches. The study combines historical air quality and meteorological data, performs data cleaning and feature engineering, and evaluates forecasting models for short-term and long-term horizons.

![Python](https://img.shields.io/badge/Made%20with-Python-3776AB?logo=python&logoColor=blue)
![Jupyter](https://img.shields.io/badge/Made%20with-Jupyter-F37626?logo=jupyter&logoColor=orange)
# Project Member
1. YOEM MESA
2. YEAB KHEMRA
3. VOUN VICHIKA
4. SREANG RAKSMEY
## Project Overview

Air quality forecasting is important for public health, environmental monitoring, and urban planning. In this project, we build and compare forecasting models to predict PM2.5 concentrations in Phnom Penh for:

- 24-hour forecasting
- 168-hour forecasting

## Objectives

- Collect and preprocess air quality and weather data
- Filter the dataset to Phnom Penh only
- Perform feature engineering for improved forecasting performance
- Train and evaluate multiple forecasting models
- Compare classical statistical models with deep learning models

## Dataset

### Source Data
- Original dataset: cambo_air_quality.csv
- Scraped/collected from Open-Meteo

### Preprocessing Pipeline
1. Load the original air quality dataset
2. Clean and format the data
3. Filter records for Phnom Penh only
4. Save the cleaned subset as cleaned.csv
5. Create additional engineered features and save the processed dataset as phnom_penh.csv

## Files in This Repository

- eda.ipynb - Exploratory data analysis notebook for data understanding and visualization
- ARIMA_SARIMA_24h.ipynb - ARIMA and SARIMA forecasting for 24-hour horizon
- ARIMA_SARIMA_168h.ipynb - ARIMA and SARIMA forecasting for 168-hour horizon
- ARIMAX_&_SARIMAX.ipynb - ARIMAX and SARIMAX forecasting including 24h and 168h predictions
- DeepLearner_CNN_LSTM.ipynb - Deep learning-based forecasting using CNN and LSTM models
- cambo_air_quality.csv - Original collected dataset
- cleaned.csv - Cleaned dataset filtered to Phnom Penh
- phnom_penh.csv - Feature-engineered dataset used for modeling

## Methods Used

### Classical Time Series Models
- ARIMA
- SARIMA
- ARIMAX
- SARIMAX

### Deep Learning Models
- CNN
- LSTM

## Workflow

1. Data collection from Open-Meteo and air quality sources
2. Exploratory data analysis in eda.ipynb to inspect trends, seasonality, and correlations
3. Data cleaning and handling missing values
4. Filtering for Phnom Penh region
5. Feature engineering
6. Train/test split based on time order
7. Model training and evaluation
8. Comparison of forecasting performance using metrics such as RMSE, MAE, and R²

## Results and Findings

The forecasting experiments showed that PM2.5 prediction in Phnom Penh is feasible using both classical time series models and deep learning approaches.

### Model Performance Summary

- ARIMA and SARIMA performed reasonably well for short-term prediction, especially for the 24-hour horizon.
- SARIMA generally outperformed basic ARIMA because it captured seasonal patterns more effectively.
- ARIMAX and SARIMAX improved results when external variables such as temperature, humidity, wind, and other meteorological features were included.
- The deep learning models (CNN and LSTM) were explored as alternative approaches for capturing nonlinear patterns in the data.

### Observed Outcomes

- The 24-hour forecasting task was easier and produced more stable predictions.
- The 168-hour forecasting task was more challenging because long-term errors tend to increase over time.
- Feature engineering and the inclusion of meteorological variables contributed positively to predictive accuracy.
- The results indicate that PM2.5 levels in Phnom Penh are influenced not only by their own historical trend but also by weather-related conditions.

### Example Evaluation Metrics

Typical evaluation metrics used in this project include:

- RMSE: lower values indicate better forecasting accuracy
- MAE: measures the average absolute prediction error
- R²: indicates how much variance in the target is explained by the model

### Interpretation

Overall, the project demonstrates that statistical models such as SARIMA and SARIMAX can provide strong baseline forecasting performance, while deep learning approaches may offer additional potential for capturing complex temporal dependencies. The findings suggest that combining historical PM2.5 values with engineered environmental features can improve forecasting quality.

## Environment Requirements

To run the notebooks, install the following Python libraries:

```bash
pip install pandas numpy matplotlib seaborn statsmodels scikit-learn tensorflow keras pmdarima
```

## How to Run

1. Clone the repository
2. Open the notebook files in Jupyter Notebook or JupyterLab
3. Run the cells in order
4. Use the processed datasets in the repository for reproducibility

## Notes

- The project is designed for experimental and educational purposes
- The forecasting results may vary depending on data preprocessing and hyperparameter choices
- Time-based splitting is recommended to avoid data leakage

## Author

Phnom Penh PM2.5 Forecasting Project

## License

This project is intended for academic and personal use.

