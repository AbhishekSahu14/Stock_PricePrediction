Stock Price Prediction Using Regression and LSTM Models
Developed a predictive system to forecast future closing prices of a stock using historical market data (INR=X.csv). The dataset included key features such as Open, High, Low, Close, Adjusted Close, and Volume.

Key Steps & Approach:
- Data Preparation & Cleaning: Removed irrelevant features (e.g., Date, Adj Close, Volume), handled data types, checked for missing values, and confirmed absence of outliers.
- Exploratory Data Analysis (EDA): Visualized price trends, histograms, pair plots, and correlation matrices to understand feature relationships, revealing strong correlations between Open, High, Low, and Close prices.
- Modeling:
  - Implemented Linear Regression and Support Vector Regression (SVR) for initial price prediction.
  - Compared models using regression metrics (R² score, MAE, RMSE) and found Linear Regression to perform best.
  - Built and trained a Stacked LSTM model to capture temporal dependencies for more robust time-series forecasting.
- Results: The Linear Regression model achieved the highest R² score among traditional models, while LSTM provided improved temporal prediction capabilities.

Outcome: Delivered a stock price forecasting framework combining statistical and deep learning models to support informed investment decisions.
