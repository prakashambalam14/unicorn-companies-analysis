# Notebooks

This folder contains the two Jupyter notebooks used in the project.

## 01_data_cleaning.ipynb

The Pandas workflow for inspecting and preparing the raw unicorn-company dataset. It reads `../data/raw/Unicorn_Companies.csv` and exports the cleaned dataset to `../data/processed/UNI_CLEANED.csv`.

## 02_numpy_stats_and_eda.ipynb

The follow-up workflow that imports `../data/processed/UNI_CLEANED.csv` and performs NumPy statistical analysis, business-question exploration and visualisation using Matplotlib and Seaborn. Its additional export is written to the processed-data folder.

## Execution order

1. Run `01_data_cleaning.ipynb`.
2. Run `02_numpy_stats_and_eda.ipynb`.

For the current relative file paths, launch Jupyter with the working directory set to this `notebooks/` folder:

```powershell
cd notebooks
jupyter notebook
```

The root README contains the complete environment setup instructions.
