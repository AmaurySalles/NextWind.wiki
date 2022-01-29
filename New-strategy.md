Objective : predict energy production for 12 next hours

Strategy : 
* Generate small datasets of X days
* Delete all small datasets that contain missing data
* Feature engineering with stats for each WTG (perfect WTG)
* Add weather forecast and history (scrapping)
* Baseline
* Try different models (SARIMAX, Prophet, RNN, LSTM, Transformer) with different temporalities (X days for small datasets)



