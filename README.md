# 📈 Walmart Sales Forecasting  

This project provides a comprehensive solution for **forecasting weekly sales** at Walmart stores using historical data, store details, and external factors like holidays, temperature, fuel price, CPI, and unemployment.  

---

## ✨ Features
- **Data Loading & Merging** 🛒: Combines sales, store, and feature datasets.  
- **Feature Engineering** 🕰️: Creates time-based, lag, and rolling window features to capture seasonality and trends.  
- **Seasonal Decomposition** 📊: Visualizes seasonal, trend, and residual components of weekly sales.  
- **Model Training & Evaluation** 🤖: Trains regression models including:  
  - Linear Regression  
  - Ridge & Lasso Regression  
  - Random Forest  
  - Gradient Boosting  
  - XGBoost  
  - LightGBM  
  using **Time Series Cross-Validation**.  
- **Forecasting** 🔮: Generates forecasts for the next **4 weeks**.  
- **Visualization** 🖼️:  
  - Model comparison plots  
  - Actual vs predicted sales  
  - Feature importance charts  
  - Rolling averages plots  

---

## 🚀 Getting Started
1. **Unzip the data**  
   Run the first notebook cell to extract the necessary CSV files.  

2. **Run the main script**  
   Execute the second cell to process data, train models, and generate forecasts.  

3. **View results**  
   - Check the generated plots  
   - Explore the forecast file: `walmart_sales_forecasts.csv`  

---

## 📊 Results
The notebook compares models using **RMSE, MAE, and R²**.  
The **best performing model** is automatically selected for forecasting.  

### Model Performance Summary
