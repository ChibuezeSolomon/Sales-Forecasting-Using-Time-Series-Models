# Sales Forecasting Using Time Series Models

## Project Overview

This project develops an end-to-end sales forecasting system using time series modelling techniques on the Rossmann Store Sales dataset.

The objective is to forecast daily retail sales, identify important sales patterns, evaluate the influence of promotions and holidays, and compare statistical, forecasting, and deep learning approaches.

Three models were implemented and evaluated:

- **ARIMA:** Statistical time series baseline.
- **Prophet:** Forecasting model designed to capture trends and seasonality.
- **LSTM:** Deep learning model for learning sequential and nonlinear patterns.

The project demonstrates how historical sales data and business-related variables can support retail forecasting and decision-making.

## Project Objectives

- Forecast daily retail sales.
- Identify weekly and yearly sales patterns.
- Analyse the relationship between promotions, holidays, and sales.
- Compare statistical and deep learning forecasting approaches.
- Evaluate model performance using RMSE, MAE, and MAPE.
- Generate insights that can support retail planning and inventory decisions.

## Dataset

**Source:** Rossmann Store Sales dataset — Kaggle.

The dataset contains historical retail sales information and store-related attributes.

Key variables include:

| Variable | Description |
|---|---|
| Sales | Daily store sales |
| Customers | Number of customers |
| Promo | Indicates whether a store was running a promotion |
| Promo2 | Indicates participation in a continuing promotion |
| StateHoliday | State holiday indicator |
| SchoolHoliday | School holiday indicator |
| CompetitionDistance | Distance to the nearest competitor |
| StoreType | Store category |
| Assortment | Type of product assortment |

## Data Preparation

The following preprocessing steps were performed:

- Handled missing values in competition, promotion, and store metadata.
- Converted date columns into datetime format.
- Merged sales and store datasets.
- Filtered and structured the data for time series modelling.
- Ensured consistent time indexing and alignment across model inputs and predictions.

## Exploratory Data Analysis (EDA)

The exploratory analysis revealed several patterns:

- **Weekly and yearly seasonality:** Sales exhibited recurring patterns across days and periods.
- **Promotional impact:** Promotional periods were associated with noticeable changes in sales.
- **Holiday effects:** Public and school holidays influenced retail sales patterns.
- **Store-level variation:** Sales behaviour differed across stores.

## Feature Engineering

Time-based features were extracted, including:

- Day
- Month
- Year
- Day of the week

Additional business-related variables included:

- Promotions
- Customer counts
- Competition distance
- Holiday indicators

Lag features and sequential input windows were also prepared for LSTM modelling.

## Models Implemented

### 1. ARIMA — Statistical Baseline

ARIMA was implemented as a traditional statistical forecasting baseline to model time-dependent patterns in sales.

### 2. Prophet — Time Series Forecasting

Prophet was used to model trends and seasonal patterns.

The modelling approach also incorporated business-related variables and holiday information where supported by the prepared dataset.

### 3. LSTM — Deep Learning

A Long Short-Term Memory (LSTM) neural network was implemented to learn sequential patterns and nonlinear relationships in historical sales data.

The process involved:

- Scaling numerical inputs.
- Creating sequential training windows.
- Preparing time-dependent features.
- Training the model to predict future sales.

## Model Performance and Evaluation

The models were evaluated using three regression metrics:

- **RMSE:** Root Mean Squared Error.
- **MAE:** Mean Absolute Error.
- **MAPE:** Mean Absolute Percentage Error.

### Performance Comparison

| Model | RMSE | MAE | MAPE |
|---|---:|---:|---:|
| ARIMA | 983.130 | 829.791 | 20.931% |
| Prophet | 441.537 | 349.529 | 7.890% |
| LSTM | 801.780 | 667.937 | 15.333% |

### Best-Performing Model: Prophet

Prophet achieved the lowest RMSE, MAE, and MAPE among the three evaluated models.

This indicates that Prophet produced the most accurate forecasts under the evaluation setup used in this project.

Although LSTM captured sequential patterns, it did not outperform Prophet on the reported test metrics.

## Visualisation

The project includes visual analysis and model evaluation plots, including:

- Actual versus predicted sales comparisons.
- Zoomed-in forecast comparisons.
- Forecast error comparisons.
- Prophet trend and seasonality components.

These visualisations help assess forecast accuracy and understand the underlying sales patterns.

## Key Business Insights

### Promotions Influence Sales

Promotional periods were associated with noticeable changes in sales, making promotion-related variables useful for forecasting.

### Seasonality Matters

Weekly patterns and holiday-related changes demonstrate the importance of incorporating time-based information into retail forecasting.

### Store-Level Variation

Different stores exhibit different sales behaviours. This highlights the importance of considering store-level characteristics when developing retail forecasting solutions.

### Prophet Delivered the Best Forecasting Performance

Prophet achieved the strongest results across all three evaluation metrics, making it the best-performing model in this comparison.

## Challenges and Lessons Learned

During development, several challenges were addressed:

- Handling multiple store-level time series.
- Resolving scaling issues during LSTM preparation.
- Correcting time-index misalignment.
- Ensuring consistent alignment between actual values and predictions.
- Comparing different modelling approaches using consistent evaluation metrics.

These improvements helped make the model evaluation more reliable.

## Conclusion

This project compared ARIMA, Prophet, and LSTM for retail sales forecasting.

Prophet achieved the best performance, with an RMSE of 441.537, MAE of 349.529, and MAPE of 7.890%.

The results demonstrate that a well-configured forecasting model incorporating temporal patterns and relevant business variables can provide useful insights for retail sales planning.

Based on the evaluation results, Prophet is the preferred model among the three approaches tested in this project.

## Technology Stack

- **Programming:** Python
- **Data Manipulation:** Pandas, NumPy
- **Visualisation:** Matplotlib, Seaborn
- **Statistical Modelling:** Statsmodels (ARIMA)
- **Forecasting:** Prophet
- **Deep Learning:** TensorFlow / Keras (LSTM)
- **Machine Learning Utilities:** Scikit-learn

## Author

**Chibueze S. Imediegwu**

Data Scientist | Machine Learning Engineer
