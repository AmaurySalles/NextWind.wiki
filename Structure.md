1. Get data (all)
2. Add time steps (all)

Pipeline ML / Pipeline DL:
3. Impute missing (DL / ML)
4. Get sample (DL)
5. Retrieve target from sample 

# Fetch data steps (both ML & DL):
# 1. Read CSVs into dict(keys, pd.DataFrame)
# 2. Sort index in chronological order
# 3. Remove duplicates & add missing timestamps
# 4. Split train & test sets


# Preprocessing LSTM  steps:
# 1. Imput missing values
# 2. Split into sequences
# 
