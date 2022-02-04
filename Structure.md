1. Get data (all)
2. Add time steps (all)

# Fetch data steps (both ML & DL):
1. Read CSVs into dict(keys, pd.DataFrame)
2. Sort index in chronological order
3. Remove duplicates & add missing timestamps
4. Remove start/end periods with high NaNs 



# Preprocessing steps (LSTM) :
1. Impute missing values (mean)
2. Split into sequences (chronological order)
3. Retrieve target from samples
5. Split train, val & test sets

# Preprocessing steps (ML):
1. Fetch pipeline 
2. Preprocess data (impute missing values (interpolation) & scale data)
3. Re-arrange into dictionary
4. Split train, val & test sets