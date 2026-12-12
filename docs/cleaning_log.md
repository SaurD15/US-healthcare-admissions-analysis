# Data Cleaning Log

Raw file: `data/raw/healthcare_raw.csv`. Cleaned file: `data/cleaned/healthcare_cleaned.csv`.
All cleaning was done in Excel. Steps are recorded in the `Cleaning Logs` sheet of the workbook.

| # | Column | Issue found | Fix applied |
|---|---|---|---|
| 1 | Age | Letter "I" typed instead of digit "1" (e.g. `8I`) | Replaced with the digit (81) and converted to number |
| 2 | Gender | "M" used instead of "Male" | Replaced with "Male" |
| 3 | Blood Type | Inconsistent labels: "O neg", "AB negative", "0+", "+ve" | Standardised to "O-", "AB-", "O+", "+" |
| 4 | Medical Condition | Inconsistent capitalisation ("ARTHRITIS") | Capitalised each word |
| 5 | Insurance Provider | "UnitedHealthcare" | Standardised to "United Healthcare" |
| 6 | Billing Amount | Letter "O" typed instead of zero ("6452O") and null values | Replaced with 0 and converted to whole number |
| 7 | Admission Type | "Emer" instead of "Emergency", stray spaces | Replaced and trimmed |

## Known limitations

- 24 billing records (0.24%) were set to 0 because the value was missing or unreadable. They have a negligible effect on averages (overall mean $23,332 vs $23,389 excluding them), but a stricter approach would exclude them.
- The `Hospital` column has 8,633 unique values across 10,000 rows, so hospital-level comparisons are not meaningful in this dataset.
