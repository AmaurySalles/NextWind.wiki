MUST READ:
https://www.tensorflow.org/tutorials/structured_data/time_series


# Feature engineering
- Sine / cosine nacelle orientation - Amaury DONE
- Avg wind speed / direction - turn in vector (direction & magnitude) - Amaury DONE
- Find external meteo data - Nicolas
- Sine / cosine datetime column (at least time, for model to understand the daily periodicity)  


# Data pre-processing
- Shuffle train/val/test sets
- Chronological sequences with overlap
-

# Target / Sequence Length & Features
- Investigate different sequence length / target length
- Investigate with target forecasts (wind speeds, directions, etc.)


# Model hyper-parameters
- Investigate losses (mse / mae / huber)
- Fine-tune learning rate
- Discover Optuna

# Model architecture
- Try different layer sizes
- Try other models  https://www.tensorflow.org/tutorials/structured_data/time_series
                    https://machinelearningmastery.com/how-to-develop-lstm-models-for-multi-step-time-series-forecasting-of-household-power-consumption/


# Model runs
- Increase early stopping
- Increase / decrease batch size