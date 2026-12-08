# Notebooks

This folder contains the two Jupyter notebooks used in the project.

## 01_data_cleaning.ipynb

The Pandas workflow for inspecting and preparing the raw unicorn-company dataset. It reads `../data/raw/Unicorn_Companies.csv` and exports the cleaned dataset to `../data/processed/UNI_CLEANED.csv`.

## 02_numpy_stats_and_eda.ipynb

The follow-up workflow that imports `../data/processed/UNI_CLEANED.csv` and performs NumPy statistical analysis, business-question exploration and visualisation using Matplotlib and Seaborn. Its additional export is written to the processed-data folder.

## Execution order

1. Run `01_data_cleaning.ipynb`.
2. Run `02_numpy_stats_and_eda.ipynb`.

Launch Jupyter from the repository root and open the notebooks from this folder. The relative paths above are designed for that working directory. See the root README for the complete setup instructions.
