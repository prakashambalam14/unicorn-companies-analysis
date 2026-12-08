# Data provenance and research notes

## Dataset files

| File | Role | Recorded dimensions |
|---|---|---:|
| `data/raw/Unicorn_Companies.csv` | Original input dataset | 1,074 rows × 10 columns |
| `data/processed/UNI_CLEANED.csv` | Pandas-cleaned output | 1,074 rows × 15 columns |

The original dataset publisher URL and redistribution terms were not identified in the supplied project documentation. Add the original source page and check its terms before redistributing or reusing the raw dataset.

## Research approach for missing or uncertain company details

Claude Web Search and Google AI Mode were used as research tools when investigating missing or uncertain company details. The prompts asked the tools to look up the relevant company information and check it using reliable sources rather than provide an unsupported guess. The replacement values were based on the information found through that research.

The tools helped locate information; they are not the underlying sources. The individual source URLs and exact prompts were not included in the project files provided for this repository. Therefore, this repository records the research method but does not claim to contain a complete, independently auditable source link for every replacement.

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
