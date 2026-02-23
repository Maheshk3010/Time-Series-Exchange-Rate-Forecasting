 📈 Exchange Rate Forecasting using Time Series Models

 🔍 Project Overview
This project focuses on forecasting USD to AUD exchange rates using classical Time Series forecasting techniques.

Two statistical models were implemented and compared:

- ARIMA (AutoRegressive Integrated Moving Average)
- Exponential Smoothing (Holt’s Linear Trend)

The objective is to analyze historical exchange rate trends and evaluate model performance based on forecasting accuracy.

---

 📂 Dataset Information
- Dataset: `exchange_rate.csv`
- Date Column: Historical timeline
- Target Variable: USD to Australian Dollar exchange rate

---

 🧠 Methodology

 1️⃣ Data Preparation & Exploration
- Converted date column into datetime format
- Set date as time index
- Sorted time series chronologically
- Visualized trend patterns
- Handled missing values
- Conducted stationarity check using Augmented Dickey-Fuller (ADF) test
- Analyzed ACF and PACF plots for parameter estimation

---

 2️⃣ ARIMA Model
- Selected ARIMA(p, d, q) parameters based on ACF & PACF analysis
- Fitted ARIMA model on training data
- Performed residual diagnostics
- Generated out-of-sample forecasts

---

 3️⃣ Exponential Smoothing Model
- Implemented Holt’s Linear Trend model
- Optimized smoothing parameters
- Forecasted future exchange rate values
- Compared forecasts with actual observations

---

 4️⃣ Model Evaluation
Performance evaluated using:

- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)
- MAPE (Mean Absolute Percentage Error)

Both models were compared to determine the most reliable forecasting approach.

---

 📊 Key Findings
- ARIMA captured short-term fluctuations effectively.
- Exponential Smoothing provided stable trend-based forecasts.
- Model selection depends on volatility and stationarity of the dataset.

---

 🛠 Technologies Used
- Python
- Pandas
- Matplotlib
- Statsmodels
- Scikit-learn


---

 👨‍💻 Author
Mahesh Kale  
B.Sc. CS (AIML & VR)  
Data Science Intern | Machine Learning Enthusiast
