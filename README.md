# Energy Demand & Solar Power Forecasting (Italy, 2016)

## 📌 Project Overview
This project applies **Time Series Analysis (TSA)** techniques to forecast **electricity demand** and **solar power generation** in Italy for the year 2016. With the global push toward renewable energy, accurate forecasting of demand and generation is crucial for **grid stability, energy trading, and sustainable planning**.  

This project was developed as part of the **Time Series Analysis** course.

---

## 📂 Repository Structure
```
📁 Submission
 ├── 📓 Energy_Demand_&_Solar_Power_Generation_Forecasting_TSA_Code_(Abhijit_Saksham_Sharvin).ipynb   # Jupyter Notebook with code
 ├── 📄 Energy_Demand_&_Solar_Power_Generation_Forecasting_TSA_Project_(Abhijit Saksham Sharvin).docx # Detailed project report
 ├── 📊 TimeSeries_IT_2016_preprocessed.csv     # Preprocessed dataset
 ├── 📊 TimeSeries_TotalSolarGen_and_Load_IT_2016.csv # Original dataset
```

---

## 🗂 Dataset
- **Source**: Hourly records of Italian electricity demand and solar generation (2016).  
- **Features**:
  - `utc_timestamp` → Time in UTC  
  - `IT_load_new` → Energy demand (MW)  
  - `IT_solar_generation` → Solar power generation (MW)  

---

## ⚙️ Methodology
The analysis and forecasting pipeline included the following steps:

1. **Data Preprocessing**
   - Handling missing values & outliers  
   - Normalization & formatting of time indices  

2. **Exploratory Data Analysis (EDA)**
   - Seasonal patterns (daily/weekly/yearly)  
   - Correlation between demand and solar generation  

3. **Time Series Decomposition**
   - Trend, Seasonality, Residuals  

4. **Stationarity Tests**
   - Augmented Dickey-Fuller (ADF) test  
   - Differencing to achieve stationarity  

5. **Modeling & Forecasting**
   - Classical TSA models: **ARIMA, SARIMA, Holt-Winters**  
   - Modern models: **Facebook Prophet**  
   - Evaluation using **RMSE, MAPE, MAE**  

6. **Visualization**
   - Forecast plots with confidence intervals  
   - Comparison of model performances  

---

## 📊 Results & Insights
- Electricity demand shows **clear seasonal and daily patterns**.  
- Solar generation is highly **diurnal** and peaks around midday.  
- **SARIMA** captured seasonality well, while **Prophet** provided flexible long-term trends.  
- Forecasts can help energy providers plan **load balancing** and optimize **renewable integration**.  

---

## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone git@github.com:Abhiz2411/energy-demand-solar-forecasting.git
   cd energy-demand-solar-forecasting
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
   *(Common dependencies: pandas, numpy, matplotlib, seaborn, statsmodels, prophet, scikit-learn)*

3. Open Jupyter Notebook:
   ```bash
   jupyter notebook "Energy_Demand_&_Solar_Power_Generation_Forecasting_TSA_Code_(Abhijit_Saksham_Sharvin).ipynb"
   ```

---

## 🎓 Academic Context
This project was completed as part of the **Time Series Analysis course** in the **AI & Data Science program**.  

---

## 👨‍💻 Authors
- Abhijit Zende  
- Saksham  
- Sharvin  

---

## 📌 Future Work
- Incorporating **weather data (temperature, irradiance, cloud cover)** for improved solar forecasting.  
- Exploring **machine learning approaches (LSTM, GRU, Transformer-based models)**.  
- Extending analysis to **multi-year datasets** for long-term trends.  
