# Decision Log (Project_Group_F)

**Owner:** Aisya (Cleaning Lead)

All data cleaning decisions were implemented in `src/clean.py`.

---

## Cleaning Decisions

| No. | Date | Decision | Rows Before → After | Reason | Code |
|------|------|----------|--------------------|---------|---------|
| 1 | 2026-12-11 | Strip extra spaces and convert `sex` to lower case; standardise `state` names | 1908 → 1908 | Prevent text inconsistencies from creating duplicate groups | `clean.clean_data` |
| 2 | 2026-12-11 | Convert `date` to datetime format and create `year` column | 1908 → 1908 | Required for trend analysis, sorting and statistical calculations | `clean.clean_data` |
| 3 | 2026-12-11 | Remove duplicate `(state, sex, date)` records | 1908 → 1908 | One record should represent one state, one sex group and one year. No duplicates were found | `clean.clean_data` |
| 4 | 2026-12-11 | Remove rows with missing `u_rate` values | 1908 → 1908 | Missing unemployment rates cannot be analysed. No missing values were found | `clean.clean_data` |
| 5 | 2026-12-11 | Keep only observations between 2010 and 2025 | 1908 → 765 | Research objectives focus on the 2010–2025 period | `clean.clean_data` |
| 6 | 2026-12-11 | Remove aggregate rows where `sex == "both"` | 765 → 510 | The `both` category combines male and female values and could result in double counting. A total of 255 rows were removed | `clean.clean_data` |
| 7 | 2026-12-15 | Add readable `sex_label` column (Male/Female), reorder columns and sort records | 510 → 510 | Improves readability and ensures consistent output order | `clean.clean_data` |
| 8 | 2026-12-15 | Store `state` as a categorical variable | 1908 → 1908 | Restricts entries to the 16 valid states and territories and helps prevent coding errors | `clean.clean_data` |

### Cleaning Result

The cleaning process reduced the dataset from:

- **1,908 raw rows**
- **765 rows for the 2010–2025 study period**
- **510 cleaned rows**

Final dataset size:

- **510 rows**
- **12 columns**

This represents **16 states × 2 sex groups × 16 years**, minus two observations because W.P. Putrajaya only contains data from 2011 onward.

---

## Data Validation Checks (`src/load_check.py`)

| No. | Check | Result |
|------|------|------|
| 1 | Required columns present | PASS |
| 2 | No missing values | PASS |
| 3 | No duplicate `(state, sex, date)` records | PASS |
| 4 | `u_rate` values between 0 and 100 | PASS |
| 5 | Years between 1982 and 2025 | PASS |
| 6 | `sex` contains only `both`, `female`, and `male` | PASS |
| 7 | All 16 states and federal territories are present | PASS |

### Known Issue

A review conducted on **15 December 2026** identified a coding issue in Check 1:

```python
set(COLS) >= set(df.columns)
```

This condition would still pass even if a required column were missing.

The correct condition should be:

```python
set(COLS) <= set(df.columns)
```

However, because all required columns were present in the raw dataset, the validation result remained correct.

**Status:** Fixed in `load_check.py`.

---

## Analysis Decisions

The following analytical decisions were implemented in `src/analyse.py` and `src/visualise.py`.

| ID | Date | Decision | Reason | Code |
|------|------|----------|---------|---------|
| A1 | 2026-12-15 | Use the median rather than the mean for all summaries | The median is less affected by extreme values and pandemic-related unemployment spikes | `analyse.analyse` |
| A2 | 2026-12-15 | State rankings use male and female rows only, excluding `both` | The `both` category was removed during cleaning to avoid double counting. This approach maintains consistency throughout the analysis | `analyse.analyse` |
| A3 | 2026-12-15 | Retain W.P. Putrajaya despite having only 15 years of data | Removing Putrajaya would exclude a federal territory from the analysis | `clean.clean_data` |
| A4 | 2026-12-15 | Focus Research Question 2 on W.P. Kuala Lumpur, Johor and Pulau Pinang | These states were selected because they represent major economic regions and provide useful comparisons of labour market trends across Malaysia | `KEY_STATES` in `analyse.py` |
| A5 | 2026-12-15 | Reconstruct the overall employment-to-population ratio for Figure 5 using available variables | Overall ratios were needed after the `both` observations were removed during cleaning | `visualise.plot_fig5_female_participation_vs_ep_ratio` |

### Additional Notes on Decision A2

Using only male and female observations resulted in:

- Sabah having the highest median unemployment rate (**5.80%**)
- W.P. Labuan having the second-highest (**5.05%**)

Using DOSM's original `both` category would have produced:

- W.P. Labuan (**6.65%**)
- Sabah (**5.70%**)

Despite the ranking difference, both methods identify Sabah and W.P. Labuan as the states with the highest unemployment levels.

---

## Notes for Other Team Members

1. The raw dataset contains three sex groups: `both`, `male`, and `female`. Analyses should be conducted on a single sex category unless otherwise specified.

2. The raw dataset covers the period 1982–2025. This project only uses data from 2010–2025.

3. W.P. Putrajaya contains data from 2011 onward, resulting in 15 years of observations.

4. No duplicate records were found.

5. No missing unemployment rate values were found.

6. All ten original variables contain complete data:

   - `state`
   - `sex`
   - `date`
   - `lf`
   - `lf_employed`
   - `lf_unemployed`
   - `lf_outside`
   - `p_rate`
   - `u_rate`
   - `ep_ratio`

7. After cleaning, only `male` and `female` observations remain, resulting in 510 rows.

8. W.P. Putrajaya contains 30 cleaned records (15 years × 2 sexes) instead of the expected 32.

---

## Feedback Received and Actions Taken

| Checkpoint | Feedback Received | Action Taken |
|------------|------------------|--------------|
| C1 | Lecturer requested clearer documentation of data cleaning procedures. | Added a detailed cleaning log showing every cleaning step, row count changes, reasons, and code references. |
| C2 | Lecturer requested stronger justification for analytical decisions. | Added an Analysis Decisions section explaining key methodological choices and assumptions. |
| C3 | Peer review identified the column-validation issue in `load_check.py` and requested clearer documentation of the removal of the `both` category. | Corrected the validation logic, documented the issue, and expanded the explanation of how removing `both` affects state rankings and analysis results. |

---

## Final Summary

The cleaning process successfully transformed the raw dataset from **1,908 rows** into a final analytical dataset of **510 rows and 12 columns** covering labour market indicators for **16 Malaysian states and federal territories**, separated by **male** and **female** populations for the period **2010–2025**.

All validation checks passed, no missing values or duplicate records were found, and all major cleaning and analysis decisions were documented to ensure transparency and reproducibility.