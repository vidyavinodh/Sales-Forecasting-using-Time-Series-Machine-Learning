📈 Sales Forecasting using Time Series & Machine Learning
📌 Project Overview

This project analyzes daily sales data from multiple restaurants and menu items to identify patterns, trends, and build predictive models for future sales forecasting.

The goal is to support inventory planning, resource allocation, and business decision-making using data-driven insights.

📁 Dataset Description

The project uses three main datasets:

Sales Data: Daily sales records including item ID, price, and quantity sold
Items Data: Information about menu items (calories, cost, etc.)
Restaurant Data: Details of restaurants and their IDs

These datasets were merged to create a unified analytical dataset.

🧹 Data Preparation
Merged sales, items, and restaurant datasets
Aggregated sales by date for trend analysis
Created time-based features:
Day of week
Month
Quarter
Year
Day of month/year
Week number
Encoded categorical variables (weekday encoding)
📊 Exploratory Data Analysis (EDA)
📉 Sales Trends
Daily sales patterns show clear peaks and dips over time
Strong seasonal behavior observed in overall sales
📅 Weekly Trends
Highest sales: Friday & Saturday
Strong weekday performance: Wednesday & Thursday
Lowest sales: Sunday
📆 Monthly & Quarterly Trends
Clear seasonal patterns observed across months and quarters
🏪 Restaurant Analysis
Identified top-performing restaurants by revenue and item count
Determined most popular items per restaurant
Analyzed high-cost items and their calorie distribution
🤖 Predictive Modeling
📌 Features Used
Quarter, Year, Month
Day of month, Day of year
Week number, Weekday encoding
📊 Models Evaluated
Model	             RMSE
Linear Regression	243.46
Random Forest	    60.42
XGBoost	            66.25
LSTM	            69.79
🏆 Best Model
Random Forest Regressor performed best
Captured non-linear relationships and seasonality effectively
Outperformed both traditional ML and LSTM models in this dataset
🔮 Forecasting
Generated 365-day future sales predictions using the Random Forest model
Outputs support:
Inventory planning
Staffing optimization
Business strategy decisions
🔍 Key Insights
Sales follow strong weekly and seasonal patterns
Certain restaurants consistently outperform others
Tree-based models handle structured time features better than LSTM in this case
🚀 Future Improvements
Add external features (holidays, promotions, weather)
Use advanced time series models (Prophet, ARIMA, Transformer-based models)
Improve LSTM performance with multivariate inputs
Hyperparameter tuning for ensemble models
🧰 Tech Stack
Python
Pandas, NumPy
Scikit-learn
XGBoost
TensorFlow / Keras (LSTM)
Matplotlib, Seaborn
📌 Conclusion

This project demonstrates how exploratory data analysis and machine learning forecasting models can be combined to predict restaurant sales. The Random Forest model provided the most accurate predictions and was used to generate future sales forecasts for business planning.