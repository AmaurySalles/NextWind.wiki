Objective : predict energy production for 12 next hours

Strategy : 
* Generate small datasets of X days
* Delete all small datasets that contain missing data
* Feature engineering with stats for each WTG (perfect WTG)
* Add weather forecast and history (scrapping)
* Baseline
* Try different models:
   - SARIMAX,
   - Prophet,
   - DARts https://towardsdatascience.com/7-libraries-that-help-in-time-series-problems-d59473e48ddd
   - XGBoost (linear ML), 
   - LSTM,
   - Transformer


Day : 03/02/2022

* Delete scaling from pipeline
* Create function to do imputing
* Transform nacelle orientation in sin/cosin



