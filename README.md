# NYC Airbnb 2019 — Data Cleaning Project

## Project overview
This project audits and cleans the **New York City Airbnb Open Data (2019)** dataset using Python and pandas. It demonstrates a reproducible data-cleaning workflow covering missing values, duplicates, data types, inconsistent text formatting, invalid values, and validation.

## Dataset source
- **Publisher/source:** Kaggle — *New York City Airbnb Open Data*
- **Exact source file used:** `AB_NYC_2019.csv`
- **Original rows and columns:** 48,895 rows × 16 columns
- **Raw file included:** `data/raw/AB_NYC_2019.csv`

The raw file is preserved unchanged in this repository. The dataset is provided here for this cleaning exercise; refer to the Kaggle dataset page for source context and licensing/usage terms.

## Main data quality findings
| Issue | Finding |
|---|---:|
| Missing `name` | 16 |
| Missing `host_name` | 21 |
| Missing `last_review` | 10,052 |
| Missing `reviews_per_month` | 10,052 |
| Exact duplicate rows | 0 |
| Duplicate listing IDs | 0 |
| `name` values with leading/trailing spaces | 238 |
| Nightly prices equal to zero | 11 |
| Incorrectly typed field | `last_review` was read as text |

Missing percentages are calculated in the notebook for every column, not only the columns listed above.

## Cleaning changes and reasons
1. **Original data preserved:** loaded the raw CSV and made a separate working copy. The raw file is never overwritten.
2. **Duplicates:** checked full-row duplicates and repeated listing IDs. Neither occurred in this file. `drop_duplicates()` is still included as a defensive step.
3. **Whitespace:** stripped leading/trailing whitespace from text columns. In particular, 238 listing names contained surrounding whitespace. Listing-title casing was preserved because titles are free-form text.
4. **Missing listing/host names:** replaced missing `name` and `host_name` values with `Unknown`, rather than inventing names.
5. **Review dates:** converted `last_review` to a datetime field. Blank dates remain missing (`NaT`) because a date cannot be inferred safely.
6. **Review rate:** left missing `reviews_per_month` values missing. These correspond to listings with no recorded reviews; imputing a rate would create unsupported information.
7. **Invalid price:** treated the 11 zero nightly prices as invalid and replaced them with the median price for the same `room_type`. This uses a relevant peer group and avoids assigning a price of zero.
8. **Categories:** trimmed and conservatively normalized neighbourhood/category text. Existing valid room-type labels were retained; free-form listing titles were not changed to title case.
9. **Validation:** checked duplicate rows/IDs, required text fields, positive prices, datetime type, and saved CSV dimensions.

## Repository structure
```text
AB_NYC_2019_Cleaning_Project/
├── data/
│   ├── raw/
│   │   └── AB_NYC_2019.csv
│   └── cleaned/
│       └── AB_NYC_2019_cleaned.csv
├── notebook/
│   └── AB_NYC_2019_Data_Cleaning.ipynb
└── README.md
```

## How to run
1. Download or clone this repository.
2. Install Python 3 and the required packages:
   ```bash
   pip install pandas numpy jupyter
   ```
3. Open a terminal in the `AB_NYC_2019_Cleaning_Project` project root.
4. Start Jupyter:
   ```bash
   jupyter notebook
   ```
5. Open `notebook/AB_NYC_2019_Data_Cleaning.ipynb` and run all cells from top to bottom.

The notebook uses relative paths and expects the working directory to be the project root folder. It writes the cleaned CSV to `data/cleaned/AB_NYC_2019_cleaned.csv`.

## Deliverables
- Executable Jupyter Notebook with markdown explanations, full audit, cleaning steps, and before/after validation.
- Cleaned CSV dataset.
- Original raw CSV preserved separately.
- This README.

## Important note
The cleaned file intentionally retains missing values in `last_review` and `reviews_per_month` because those blanks represent unavailable review history/rate information. They are not treated as errors that should be filled with guessed values.
