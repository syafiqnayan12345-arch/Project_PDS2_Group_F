# Data Card

## Dataset Name
**Labour Force Survey (LFS) by State and Sex**

## Data Source

**OpenDOSM Malaysia**

1. Dataset page: https://open.dosm.gov.my/data-catalogue/lfs_state_sex (Dataset ID: `lfs_state_sex`)
2. Direct download link used by `fetch_data.py`: *Insert exact CSV link from the SOURCES section in `fetch_data.py`*
3. Downloaded on **2026-04-01** using `fetch_data.py` and stored as `data/raw/lfs_state_sex.csv`. File details are recorded in `data/raw/MANIFEST.json`.

## Publisher

**Department of Statistics Malaysia (DOSM)**

## Licence

**CC BY 4.0** - Free to reuse with attribution.

Attribution used in this project:

> Source: Department of Statistics Malaysia (DOSM) via OpenDOSM.

## Dataset Description

This dataset contains labour market indicators by state and sex in Malaysia.

The values are obtained from the Labour Force Survey (LFS), a household survey conducted by DOSM. The dataset contains annual observations for 16 Malaysian states and federal territories, with three sex categories:

- `both` (male and female combined)
- `male`
- `female`

The original dataset contains **1,908 rows** and **10 columns**.

---

## Key Variables

- State
- Sex
- Date
- Unemployment Rate
- Labour Force Participation Rate
- Employment-to-Population Ratio

---

## Column Dictionary

| Column | Description | Unit |
|----------|-------------|------|
| `state` | One of the 16 Malaysian states or federal territories | Text |
| `sex` | `both`, `male`, or `female` | Text |
| `date` | Survey year recorded as 1 January | YYYY-MM-DD |
| `lf` | Labour force (employed + unemployed) | Thousand persons |
| `lf_employed` | Number of employed persons | Thousand persons |
| `lf_unemployed` | Number of unemployed persons | Thousand persons |
| `lf_outside` | Persons outside the labour force | Thousand persons |
| `p_rate` | Labour force participation rate | % |
| `u_rate` | Unemployment rate | % |
| `ep_ratio` | Employment-to-population ratio | % |

---

## Time Coverage

The study analyses data from **2010 to 2025**.

Although the original dataset covers **1982–2025**, there are no records for **1991** and **1994** because the survey was not conducted during those years.

Additional notes:

- W.P. Labuan data begins in **1992**.
- W.P. Putrajaya data begins in **2011**.
- Before 2011, Putrajaya was included within Selangor.

Within the study period:

- Most states contain **16 years** of observations.
- W.P. Putrajaya contains **15 years** of observations.

---

## Unit of Observation

Each record represents labour force information for a specific:

- State
- Sex category
- Year

The `date` variable is always recorded as **1 January** because the data is reported annually.

For every state-year combination, there are three records:

- `both`
- `male`
- `female`

The `both` category represents the combined total and should not be averaged with or added to the male and female categories.

Dataset size during processing:

| Stage | Rows |
|---------|------|
| Raw dataset | 1,908 |
| 2010–2025 subset | 765 |
| After removing `both` | 510 |

---

## Data Quality

Seven automated quality checks were performed on the raw dataset through `src/load_check.py`.

The checks verified:

1. Required columns are present.
2. No missing values exist.
3. No duplicate `(state, sex, date)` records exist.
4. `u_rate` values are between 0 and 100.
5. Years fall within 1982–2025.
6. `sex` contains only `both`, `male`, or `female`.
7. All 16 states and federal territories are present.

All seven checks passed successfully.

No values were manually modified.

---

## Purpose

This dataset is used to analyse unemployment rates and labour force participation patterns across Malaysian states and gender groups.

---

## Limitations

The dataset is aggregated at the state level and does not contain individual-level information.

Additional limitations include:

1. Values are survey estimates, and small differences (approximately 0.1–0.2 percentage points) may reflect sampling variation.
2. Small territories may produce less stable estimates. For example, W.P. Labuan had a labour force of approximately 47,000 people in 2025.
3. The dataset covers all working-age individuals (15–64), not only graduates.
4. No information is provided regarding education level, age group, field of study, occupation, or salary.
5. State-level medians used in the analysis are not population-weighted.
6. No personal data is included because all values are aggregated at the state level.

---

## Citation

Department of Statistics Malaysia (DOSM). *Labour Force Survey by State and Sex (lfs_state_sex).* OpenDOSM. Available at: https://open.dosm.gov.my/data-catalogue/lfs_state_sex. Licence: CC BY 4.0. Accessed on 1 April 2026.