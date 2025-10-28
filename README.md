# aapl-10-year-stock-data-analysis

## Project Overview
A comprehensive machine learning pipeline for analysing Apple Inc. (AAPL) stock data and building predictive models for price forecasting. This project demonstrates end-to-end financial data science from exploratory analysis to deployed predictions.

## Features
- **Historical Analysis**: 10 years of AAPL stock data analysis
- **Technical Indicators**: Moving averages, daily returns, volatility metrics
- **Multiple ML Models**: Linear, Polynomial, and KNN regression
- **Price Forecasting**: Future price predictions with confidence scoring
- **Interactive Visualisations**: Comparative charts of historical vs predicted prices
- **Model Persistence**: Saved models for deployment

## Technical Implementation
- **Data Processing**: pandas for data manipulation and feature engineering
- **Machine Learning**: scikit-learn with multiple regression algorithms
- **Visualisation**: matplotlib and interactive plots
- **Model Deployment**: pickle for model serialisation

## Key Metrics
- Model performance comparison with confidence scores
- 100-day moving average trends
- Daily return volatility analysis
- Future price forecasts with visualisation

## Usage
```python
# Load and preprocess data
aapl_stock = pd.read_csv("aapl10yearstockdata.csv")

# Generate forecasts
forecast_prices = clfreg.predict(X_lately)


