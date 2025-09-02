Dimensionality Reduction & Stock Price Prediction
This project consists of two main parts:

1.Dimensionality Reduction using PCA (Principal Component Analysis)

2.Stock Price Prediction using ARIMA (AutoRegressive Integrated Moving Average)
 Project Structure
├── Part1_PCA.ipynb              # PCA implementation and visualization
├── Part2_Stock_ARIMA.ipynb      # Stock forecasting with ARIMA
├── stock_prices.csv             # Synthetic dataset (2 years of stock data)
└── README.md                    # Project documentation

 **Part 1: PCA for Dimensionality Reduction**

Objective:
Reduce a high-dimensional dataset (Iris dataset) to 2 principal components and visualize it.

Steps:

Load and standardize the Iris dataset

Apply PCA to reduce dimensions

Visualize results with a 2D scatter plot

Deliverables:

Reduced dataset in 2D (PC1, PC2)

Scatter plot showing clusters of different flower species

 **Part 2: Stock Price Prediction with ARIMA**

Objective:
Predict stock closing prices using historical data.

Dataset: stock_prices.csv

Date: Trading day

Open: Opening stock price

Close: Closing stock price

Volume: Trade volume

Steps:

Load & preprocess data (date formatting, missing values)

Exploratory Data Analysis (trend visualization, moving averages)

Feature Engineering (lag values, rolling averages)

Train ARIMA model (p,d,q)

Forecast future prices

Evaluate model with MAE, RMSE, and MAPE

Deliverables:

Trained ARIMA model

Time-series plots (Actual vs Predicted)

Forecasting error metrics

📊 Sample Results
PCA Visualization

Scatter plot of Iris dataset after dimensionality reduction (PC1 vs PC2).

Stock Forecasting

Line chart comparing actual vs predicted stock prices

Error metrics printed in console

 Installation

Run in Google Colab or locally:

pip install pandas numpy matplotlib seaborn scikit-learn statsmodels

▶️ Usage

Clone this repository

git clone https://github.com/your-username/stock-pca-arima.git
cd stock-pca-arima

**Open Colab or Jupyter Notebook**

Run Part1_PCA.ipynb for dimensionality reduction

Run Part2_Stock_ARIMA.ipynb for stock price forecasting

Upload the dataset if required (stock_prices.csv)

** Learning Outcomes**

Apply PCA for dimensionality reduction and visualization

Understand time-series forecasting using ARIMA

Learn feature engineering for time-series

Evaluate model performance with multiple error metrics

Practice working with deadlines and structured project workflows

**Dataset Info**

Synthetic dataset generated (2 years, business days)
Columns: Date, Open, Close, Volume

**Author**
Developed by MALI SREEJA
