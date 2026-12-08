# Unicorn Companies — Data Cleaning, Statistical Analysis & EDA

An end-to-end Python data analysis project covering data preparation, statistical analysis and exploratory analysis of **1,074 unicorn companies**.

The work is organised into two Jupyter notebooks: a Pandas cleaning workflow followed by NumPy-based statistical analysis and visual exploration with Matplotlib and Seaborn.

## Project overview

| Stage | File | What it contains |
|---|---|---|
| 1. Data cleaning | [01_data_cleaning.ipynb](notebooks/01_data_cleaning.ipynb) | Data inspection, corrections, standardisation and feature preparation with Pandas |
| 2. Cleaned dataset | [UNI_CLEANED.csv](data/processed/UNI_CLEANED.csv) | Cleaned output from the first notebook: 1,074 rows and 15 columns |
| 3. Statistics and EDA | [02_numpy_stats_and_eda.ipynb](notebooks/02_numpy_stats_and_eda.ipynb) | NumPy statistics, business questions, grouped analysis and visualisations |

**Raw dataset:** 1,074 rows × 10 columns  
**Cleaned dataset:** 1,074 rows × 15 columns

## Workflow

```text
data/raw/Unicorn_Companies.csv
            |
            v
01_data_cleaning.ipynb  (Pandas)
            |
            v
data/processed/UNI_CLEANED.csv
            |
            v
02_numpy_stats_and_eda.ipynb  (NumPy, Matplotlib, Seaborn)
            |
            v
Statistical findings, business questions and charts
```

## Repository structure

```text
unicorn-companies-analysis/
├── data/
│   ├── raw/
│   │   └── Unicorn_Companies.csv
│   └── processed/
│       └── UNI_CLEANED.csv
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   └── 02_numpy_stats_and_eda.ipynb
├── documentation/
│   ├── Python_Data_Cleaning_Documentation.docx
│   └── DATA_PROVENANCE.md
├── images/
│   ├── charts/      # 18 existing analysis charts
│   └── proofs/      # 23 existing notebook/documentation screenshots
├── .gitignore
├── requirements.txt
└── README.md
```

## 1. Data cleaning with Pandas

The first notebook prepares the original dataset for analysis. The documented work includes:

- Inspecting the dataset structure, data types and missing values.
- Checking duplicate-looking company names and distinguishing the two businesses named Bolt as Bolt Transport and Bolt Fintech.
- Reviewing company names containing punctuation and special characters.
- Converting valuation strings into a numeric `Valuation In Billions` field.
- Converting `Date Joined` into datetime format.
- Standardising industry labels and reviewing records classified as `Other`.
- Reviewing missing City values and applying company-to-city mappings.
- Checking Country and Continent values.
- Reviewing founding-year and unicorn-entry-date records, then calculating `Years_To_Unicorn`.
- Converting funding expressed in billions and millions into numeric `Funding Amount` values in billions.
- Splitting investor names into `Investor_1` through `Investor_4` and calculating `Investor Count`.
- Exporting the cleaned dataset.

The supplied documentation records 48 founding-year reviews and 9 `Date Joined` corrections. It also records 12 undisclosed funding values retained as missing and one remaining row with a missing secondary investor slot/count.

### Research used for missing or uncertain values

Google Search AI Mode was used as a research aid to investigate missing or uncertain company details. The prompt asked it to identify reliable source material rather than simply guess a value. AI Mode is not itself the evidence source: the underlying company, official or other reliable source page should be recorded for each adopted value.

The original project documentation does not include the individual source URLs for those lookups. See [DATA_PROVENANCE.md](documentation/DATA_PROVENANCE.md) for the method and a source-record template. Add the direct URLs you used wherever they are available so another reader can trace the corrections.

## 2. Statistical analysis with NumPy

The second notebook imports the cleaned CSV and applies NumPy to examine:

- Mean, median, minimum, maximum and standard deviation.
- Percentiles and interquartile range (IQR).
- Potential outlier boundaries and values flagged for review.
- Base-10 logarithmic transformation of valuation.
- `log1p` transformation of `Years_To_Unicorn`.
- Valuation, unicorn-duration and funding categories.
- Missing-value-aware funding statistics using NumPy's `nan`-aware functions.

Potential outliers are identified for review; they are not automatically treated as incorrect observations or removed.

## 3. Business questions and visualisation

The analysis explores:

- Companies founded per year.
- Funding totals by industry.
- Average and total valuation by industry.
- Unicorn counts by country, continent and city.
- Company count compared with total valuation by geography.
- Time taken to become a unicorn and duration-category distribution.
- Funding-category comparisons with valuation categories.
- Investor frequency.
- Actual mean valuation compared with log-transformed mean valuation by industry.

### Selected charts

These are existing chart outputs from the analysis notebook, not newly generated graphics.

**Companies founded per year**

![Companies founded per year](images/charts/20_companies_founded_per_year_line_chart_full.png)

**Total funding by industry**

![Total funding by industry](images/charts/22_total_funding_by_industry_top_industries_bar_chart.png)

**Unicorn companies by country**

![Top countries by unicorn count](images/charts/27_top_10_countries_by_unicorn_company_count.png)

**Funding category vs valuation category**

![Funding category vs valuation category](images/charts/38_funding_category_vs_valuation_category_heatmap.png)

**Time taken to become a unicorn**

![Unicorn duration category distribution](images/charts/35_time_to_unicorn_category_distribution_pie_chart.png)

Browse all [18 charts](images/charts/) and [23 proof screenshots](images/proofs/).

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

These figures describe the dataset and results recorded in this project. They should not be interpreted as current market statistics.

## Run the project

### 1. Clone the repository

```bash
git clone https://github.com/prakashambalam14/unicorn-companies-analysis.git
cd unicorn-companies-analysis
```

### 2. Create and activate a virtual environment

Windows PowerShell:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

macOS / Linux:

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter from the notebooks folder

The notebooks use paths relative to their own folder. Start Jupyter with the working directory set to `notebooks`:

```bash
cd notebooks
jupyter notebook
```

Run `01_data_cleaning.ipynb` first. It reads the raw dataset from `../data/raw/` and writes the cleaned output to `../data/processed/`.

Then run `02_numpy_stats_and_eda.ipynb`. It reads the cleaned dataset from `../data/processed/`.

The analysis notebook also writes `cleaned_unicorn_dataset.csv` to the processed-data folder as in its existing workflow.

## Documentation and evidence

- [Full project documentation (DOCX)](documentation/Python_Data_Cleaning_Documentation.docx)
- [Image index](images/README.md)
- [Data provenance and research notes](documentation/DATA_PROVENANCE.md)

## Technologies used

| Technology | How it was used in this project |
|---|---|
| **Python** | Main programming language used for the data-cleaning, statistical-analysis and EDA workflows. |
| **Pandas** | Used to inspect and clean all 1,074 company records, standardise fields, handle missing values, transform columns and export the 15-column cleaned dataset. |
| **NumPy** | Used for numerical summaries, mean and median, standard deviation, percentiles, IQR, outlier-boundary checks, logarithmic transformations and analytical categories. |
| **Matplotlib** | Used to create line, bar and pie charts for founding-year trends, industry comparisons and geographic analysis. |
| **Seaborn** | Used for heatmap-style comparisons, including funding category versus valuation category and time-to-unicorn versus valuation category. |
| **Jupyter Notebook** | Used to organise the work into 2 notebooks: one for Pandas data cleaning and one for NumPy statistical analysis and EDA. |

**Project output:** 1,074 source records, a cleaned dataset with 15 columns, 18 analysis charts and 23 supporting proof screenshots.

*The GitHub Languages bar classifies the notebook files as Jupyter Notebook. The table above describes the actual programming language and libraries used inside those notebooks; it is not a percentage breakdown.*

## License and dataset terms

No repository-wide licence is included at this stage. The source dataset's original redistribution terms have not been identified in the supplied project files. Please check those terms before reusing or redistributing the raw dataset. The presence of a public GitHub repository does not by itself grant rights to reuse third-party data.

---

**Author:** Prakash Amb  
**Repository:** [github.com/prakashambalam14/unicorn-companies-analysis](https://github.com/prakashambalam14/unicorn-companies-analysis)
