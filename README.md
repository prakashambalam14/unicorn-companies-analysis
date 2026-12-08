# Unicorn Companies — Data Cleaning, Statistical Analysis & Visualisation

An end-to-end Python project using **Pandas, NumPy, Matplotlib and Seaborn** to clean and explore a dataset of 1,074 unicorn companies.

The repository keeps the original work in two notebooks: the first prepares the data with Pandas, and the second uses the exported cleaned CSV for statistical analysis, business-question exploration and visualisation.

## Project at a glance

| Stage | Main file | Purpose |
|---|---|---|
| 1. Data cleaning | `notebooks/01_data_cleaning.ipynb` | Inspect and clean the raw company dataset with Pandas |
| 2. Cleaned data | `data/processed/UNI_CLEANED.csv` | 1,074 records and 15 columns exported by the cleaning notebook |
| 3. Statistics and EDA | `notebooks/02_numpy_stats_and_eda.ipynb` | Statistical analysis, business questions and charts |

**Input dataset:** 1,074 rows × 10 columns  
**Cleaned dataset:** 1,074 rows × 15 columns

## Repository contents

```text
unicorn-companies-analysis/
├── data/
│   ├── raw/Unicorn_Companies.csv
│   └── processed/UNI_CLEANED.csv
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   └── 02_numpy_stats_and_eda.ipynb
├── images/          # Existing notebook charts and documentation figures
├── documentation/  # Original project documentation
└── README.md
```

## Workflow

```text
Unicorn_Companies.csv
        |
        v
01_data_cleaning.ipynb
        |
        v
data/processed/UNI_CLEANED.csv
        |
        v
02_numpy_stats_and_eda.ipynb
        |
        v
Statistical analysis, business questions and visualisations
```

## 1. Data cleaning with Pandas

The first notebook works from the original `Unicorn_Companies.csv` dataset. The documented work includes:

- Inspecting rows, columns, data types and missing values.
- Checking repeated company names; the two businesses named Bolt were distinguished as Bolt Transport and Bolt Fintech.
- Inspecting company names containing punctuation and special characters.
- Converting valuation strings into a numeric `Valuation In Billions` field.
- Converting `Date Joined` to datetime.
- Standardising industry labels and reviewing records assigned to `Other`.
- Reviewing missing City values and applying company-to-city mappings.
- Checking Country and Continent values.
- Reviewing founding-year and unicorn-entry-date records and calculating `Years_To_Unicorn`.
- Converting Funding values expressed in billions and millions to a numeric `Funding Amount` in billions.
- Splitting investor names into `Investor_1` through `Investor_4` and calculating `Investor Count`.
- Exporting the result to `UNI_CLEANED.csv`.

The documentation records 48 founding-year reviews and 9 `Date Joined` corrections. It also notes 12 undisclosed funding values retained as missing, and a remaining missing secondary investor slot/count in one row.

## 2. Statistical analysis with NumPy

The second notebook imports `UNI_CLEANED.csv`, selects numeric columns and uses NumPy for:

- Mean, median, minimum, maximum and standard deviation.
- Percentiles and interquartile range (IQR).
- Potential outlier boundaries and review.
- Base-10 log transformation of valuation.
- `log1p` transformation of `Years_To_Unicorn`.
- Category creation for valuation, unicorn duration and funding.
- Missing-value-aware funding statistics using `nan`-aware NumPy functions.

## 3. Business questions and visualisations

The analysis notebook explores:

- Companies founded per year.
- Funding totals by industry, including the highest- and lowest-funded industries.
- Average and total valuation by industry.
- Unicorn counts by country, continent and city.
- Company count compared with total valuation by geography and industry.
- Time taken to become a unicorn and its category distribution.
- Funding categories and their relationship with valuation categories.
- Investor frequency.
- Actual mean valuation compared with log-transformed mean valuation by industry.

The chart images in `images/` are taken from the notebook's saved outputs. The other numbered images are extracted from the accompanying project documentation.

## Selected results recorded in the project documentation

| Measure | Recorded result |
|---|---:|
| Mean valuation | 3.46 billion |
| Median valuation | 2 billion |
| Minimum valuation | 1 billion |
| Maximum valuation | 180 billion |
| Valuation Q1 / Q3 | 1 billion / 3 billion |
| Valuation IQR | 2 billion |
| Mean `Years_To_Unicorn` | 6.95 years |
| Median `Years_To_Unicorn` | 6 years |
| Largest founding-year group | 2015 — 154 companies |
| United States unicorn count | 562 |
| China unicorn count | 173 |
| India unicorn count | 65 |

These values describe the supplied dataset and the analysis recorded in the notebooks/documentation. They are not presented as current market statistics.

## How to explore the project

1. Open `notebooks/01_data_cleaning.ipynb` to follow the Pandas cleaning workflow.
2. Review `data/raw/Unicorn_Companies.csv` and `data/processed/UNI_CLEANED.csv` to compare the source and cleaned data.
3. Open `notebooks/02_numpy_stats_and_eda.ipynb` to explore the statistical calculations, business questions and charts.
4. Refer to `documentation/Python_Data_Cleaning_Documentation.docx` for the detailed written explanation and supporting screenshots.

## Running the notebooks

The notebooks are preserved as supplied. Their original CSV references are `Unicorn_Companies.csv` and `UNI_CLEANED.csv`; the files are stored in `data/raw/` and `data/processed/` respectively in this repository. The notebook code has not been changed for this repository, so open notebooks from the appropriate data folder or set the Jupyter working directory to the folder containing the referenced CSV before running the cells.

## Tools used

Python · Pandas · NumPy · Matplotlib · Seaborn · Jupyter Notebook

## Documentation

The full project documentation is available at [`documentation/Python_Data_Cleaning_Documentation.docx`](documentation/Python_Data_Cleaning_Documentation.docx).

---

**Project files:** original notebooks, raw dataset, Pandas-cleaned dataset, and existing project documentation/visuals.
