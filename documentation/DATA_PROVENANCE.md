# Data provenance and research notes

## Dataset files

| File | Role | Recorded dimensions |
|---|---|---:|
| `data/raw/Unicorn_Companies.csv` | Original input dataset | 1,074 rows × 10 columns |
| `data/processed/UNI_CLEANED.csv` | Pandas-cleaned output | 1,074 rows × 15 columns |

The original dataset publisher URL and redistribution terms were not identified in the supplied project documentation. Add the original source page and check its terms before redistributing or reusing the raw dataset.

## Research approach for missing or uncertain company details

Google Search AI Mode was used as a research aid to investigate missing or uncertain company details. The prompt asked for the relevant company information and reliable supporting source material. AI Mode helped locate and assess source pages; it is not itself the evidence source.

For reproducibility, record the actual page used to support each adopted value. Prefer primary sources such as company websites, official announcements, company filings or government/registry records where available. When a secondary source is used, identify its publisher.

The supplied project documentation does not include the direct URLs returned or reviewed during the individual lookups, nor the exact prompt text. These details are therefore not invented here.

## Source register

Add the actual links used during the research if they are still available in browser history, saved links or notes.

| Company | Field checked | Adopted value | Direct source URL | Publisher / source type | Date checked |
|---|---|---|---|---|---|
| Add company | City / founding year / date joined | Add value | Add URL | Add publisher | Add date |
| Add company | City / founding year / date joined | Add value | Add URL | Add publisher | Add date |

## Data-quality notes recorded in the project documentation

- The original dataset contains 1,074 rows and 10 columns.
- The documentation reports 16 missing City values in the original dataset.
- The cleaning documentation records 48 founding-year reviews and 9 `Date Joined` corrections.
- Twelve undisclosed funding values are retained as missing in the cleaned dataset.
- The documentation notes one remaining row with a missing secondary investor slot/count.

These notes describe the checks recorded in the supplied project. They do not replace source-level evidence for individual corrections.
