MUST READ:
https://www.tensorflow.org/tutorials/structured_data/time_series


# Feature engineering
- Sine / cosine nacelle orientation
- Avg wind speed / direction - turn in vector (direction & magnitude)
- Find external meteo data
- Sine / cosine datetime column (at least time, for model to understand the daily periodicity)  

# Data pre-processing
- Shuffle train/val/test sets
- Chronological sequences with overlap
-


# Model hyper-parameters
- Investigate losses (mse / mae / etc.)
- Increase / decrease learning rate


# Model architecture
- Try different layer sizes
- Try other models  https://www.tensorflow.org/tutorials/structured_data/time_series


# Model runs
- Increase early stopping
- Increase / decrease batch size