# Comparison of Unemployment Rates and Labour Force Participation Gaps by State and Sex in Malaysia (2010–2025)

**Course:** STISK2023 Programming for Data Science (A261) · **Team:** Project_Group_F · **Product:** Option B, graph page (`product/dashboard.html`, built from `product/dashboard.qmd`)

## 1. The project in one minute

- **User:** final-year public university students in Malaysia (men and women).
- **Decision:** which states to target for first-job applications, based on unemployment and labour force participation by sex.
- **Question 1:** Which states had the lowest and highest median unemployment rate (`u_rate`) from 2010 to 2025, and how wide is the male–female gap?
- **Question 2:** How did participation (`p_rate`) and unemployment (`u_rate`) change by sex from 2010 to 2025, and how did female participation move with the overall employment-to-population ratio (`ep_ratio`) in W.P. Kuala Lumpur, Johor and Pulau Pinang?
- **Answer in one sentence:** Melaka (1.00%), W.P. Putrajaya (1.25%) and Pulau Pinang (2.05%) had the lowest typical unemployment and Sabah (5.80%) the highest; women's unemployment was higher than men's in 14 of 16 states, and women's participation rose from 43.2% to 51.1%.

## 2. Data

| Item | Detail |
|---|---|
| Dataset | Labour Force Survey (LFS) by state and sex, `lfs_state_sex.csv` |
| Publisher | Department of Statistics Malaysia (DOSM), via OpenDOSM: https://open.dosm.gov.my/data-catalogue/lfs_state_sex |
| Licence | CC BY 4.0 |
| Downloaded | 2026-04-01 by `fetch_data.py` (details in `data/raw/MANIFEST.json`) |
| Raw size | 1,908 rows × 10 columns, 16 states and federal territories, 1982–2025 |
| Study window | 2010–2025 → 510 cleaned rows (`male` and `female` only) |
| One row | one state, one sex group and one year |

More detail, including a column dictionary and limits, is in `docs/data_card.md`.

## 3. Requirements

- Python 3.11 or newer
- Quarto 1.6 or newer (https://quarto.org/docs/get-started/)
- The packages in `requirements.txt` (exact versions are pinned there)
- Extra packages beyond `requirements.txt`: none

## 4. How to run

```bash
# 1. Create and activate an environment (Windows: .venv\Scripts\activate)
python -m venv .venv
source .venv/bin/activate

# 2. Install the packages
python -m pip install -r requirements.txt

# 3. Rebuild everything from the raw data
python run_all.py
```

Then open `product/dashboard.html` in any browser (Python is not needed to view it).

- If Quarto is not installed or not found, run `python run_all.py --no-render`. This runs every stage except building the page.
- All paths are relative, so the project can be run from any folder.
- `run_all.py` is designed to finish in under 5 minutes on an ordinary laptop.

## 5. What each stage does

| Stage | File | What it does | Output |
|---|---|---|---|
| 2. Acquire | `fetch_data.py` | Downloads the raw file and records where it came from | `data/raw/lfs_state_sex.csv`, `data/raw/MANIFEST.json` |
| 3a. Check | `src/load_check.py` | Runs 7 True/False checks on the raw data and stops the pipeline if one fails | PASS/FAIL lines |
| 3b. Clean | `src/clean.py` | Tidies text, adds `year`, keeps 2010–2025, removes the aggregate `both` rows, adds `sex_label` | `data/processed/lfs_clean.csv` (510 rows, 12 columns) |
| 4. Analyse | `src/analyse.py` | Builds the summary tables (medians, gaps, key states, volatility, correlation) | `outputs/tables/*.csv` |
| 5. Visualise | `src/visualise.py` | Draws the 5 figures with Matplotlib and Seaborn | `outputs/figures/*.png` |
| 6. Deliver | `product/dashboard.qmd`, `run_all.py` | Builds the self-contained graph page | `product/dashboard.html` |

### The 7 data checks (`src/load_check.py`)

1. All 10 required columns are present.
2. No missing values.
3. No duplicate (state, sex, date) rows.
4. `u_rate` is between 0 and 100.
5. Years are between 1982 and 2025.
6. `sex` is only `both`, `male` or `female`.
7. There are 16 states.

### Output tables (`outputs/tables/`)

| Table | File | Content |
|---|---|---|
| 1 | `state_sex_summary.csv` | Median `u_rate`, `p_rate`, `ep_ratio` by state and sex |
| 2 | `state_gender_gap.csv` | State ranking and the female-minus-male gaps |
| 3 | `annual_medians.csv` | Yearly medians by sex |
| 4 | `three_key_state.csv` | Yearly values for W.P. Kuala Lumpur, Johor and Pulau Pinang |
| 5 | `state_volatility.csv` | Standard deviation of yearly rates by state |
| 6 | `participation_unemployment_corr.csv` | Correlation of `p_rate` and `u_rate` by sex |

### Figures (`outputs/figures/`)

| Figure | File | Shows |
|---|---|---|
| 1 | `fig1_state_unemployment_ranking.png` | Median unemployment rate by state (bar chart) |
| 2 | `fig2_participation_rate_by_sex.png` | Participation rate by sex, 2010–2025 (line chart) |
| 3 | `fig3_state_gender_gap.png` | Male vs female unemployment by state (dumbbell plot) |
| 4 | `fig4_unemployment_rate_by_sex.png` | Unemployment rate by sex, 2010–2025 (line chart) |
| 5 | `fig5_female_participation_vs_ep_ratio.png` | Female participation vs overall employment ratio in three states (line charts) |

## 6. Main results

| Finding | Number |
|---|---|
| Lowest median unemployment | Melaka 1.00%, W.P. Putrajaya 1.25%, Pulau Pinang 2.05% |
| Highest median unemployment | Sabah 5.80%, W.P. Labuan 5.05% |
| States where women's unemployment is higher than men's | 14 of 16 (largest: Pahang +1.70 points) |
| Women's median participation, 2010 → 2025 | 43.2% → 51.1% (+7.9 points) |
| Men's median participation, 2010 → 2025 | 77.7% → about 81.2% |
| Unemployment peak (median) | men 4.00% in 2020, women 4.40% in 2021 |
| Unemployment in 2025 | men 2.35%, women 2.90% (lowest of the period) |
| Correlation of participation and unemployment | women r = −0.43, men r = +0.31 (patterns, not causes) |

Full explanations are in `docs/report.md` and `docs/analysis_findings.md`.

## 7. Technical checklist

Where our own code does each item (file and function):

| Course week | Topic | Where our code does it |
|---|---|---|
| 2 | Python basics: functions with docstrings | `src/load_check.py` → `check_dataset`; `src/analyse.py` → `analyse`; `src/visualise.py` → `plot_fig1_state_unemployment_ranking` … `plot_fig5_female_participation_vs_ep_ratio`, `build_all_figures` |
| 3–4 | NumPy | `src/analyse.py` → `analyse` (`np.corrcoef` on the `p_rate` and `u_rate` arrays, Table 6) |
| 5 | Lists and dictionaries | `src/analyse.py` → `KEY_STATES` list; `src/load_check.py` → `COLS` list and the `results` dictionary in `check_dataset`; `src/visualise.py` → colour `palette` dictionaries |
| 6 | DataFrames: select, filter, sort, merge, reshape | `src/analyse.py` → `analyse` (Table 2: `pivot`, `merge`, `sort_values`; Table 4: `isin` filter) |
| 7 | Factors and tables | `src/clean.py` → `clean_data` (`astype("category")`); `src/analyse.py` → `analyse` (`groupby`, `pivot`) |
| 8 | Control statements and stopping checks | `src/load_check.py` → `check_dataset` (`if not all(results.values()): sys.exit`); `src/visualise.py` → `plot_fig3_state_gender_gap` (`for` loop with `if`) |
| 9 | Input and output | `src/clean.py` → `clean_data` (`read_csv`, `to_csv`); `src/analyse.py` → `analyse` (writes the tables); `src/visualise.py` → `build_all_figures` (reads tables, saves PNGs) |
| 10 | Strings | `src/clean.py` → `clean_data` and `src/load_check.py` → `check_dataset` (`.str.strip().str.lower()`) |
| 11 | Statistics | `src/analyse.py` → `analyse` (median, standard deviation, correlation) |
| 12 | Graphics | `src/visualise.py` (Matplotlib and Seaborn, saved with `plt.savefig`) |
| 13 | Reports | `product/dashboard.html` |
| 14 | Publishing | `run_all.py` builds the self-contained `product/dashboard.html` |

## 8. Project structure

```text
Project_GroupF_Analysis/
├── README.md              this file
├── requirements.txt       exact package versions
├── fetch_data.py          downloads the raw data
├── run_all.py             runs every stage in order
├── src/                   config.py, load_check.py, clean.py, analyse.py, visualise.py
├── product/               dashboard.qmd → dashboard.html
├── data/raw/              raw file and MANIFEST.json (never edited)
├── data/processed/        lfs_clean.csv (written by run_all.py)
├── outputs/               tables/ and figures/ (written by run_all.py)
└── docs/                  proposal, data_card, decision_log, report, analysis_findings,
                           graph_checklist, peer_run,contribution_group_F, ai_use
```

## 9. Limitations

- Medians across states are not weighted by population, so they are not national rates.
- The data covers all workers aged 15–64, not only graduates, and has no salary or field-of-study information.
- W.P. Putrajaya has 15 years (from 2011) and W.P. Labuan has a very small labour force, so both are less reliable.
- State rankings use the male and female rows together, not DOSM's combined `both` rate. On the `both` rows W.P. Labuan (6.65%) would be highest and Sabah second (5.70%).
- The results show patterns, not causes.

## 10. Team (Project_Group_F)

| Role | Member | Owns |
|---|---|---|
| Data lead | Nurul Athirah Binti Mohd Rozali (310415) | `fetch_data.py`, `docs/data_card.md` |
| Cleaning lead | Nur Hidayatul Aisya binti Jusoh (310283) | `src/load_check.py`, `src/clean.py`, `docs/decision_log.md` |
| Analysis lead | Sharifah Zulaikha binti Syed Zafrol Rizal (310567) | `src/analyse.py` |
| Graphs lead | Muhammad Syafiq bin Azharul Nayan (309466)| `src/visualise.py`, `docs/graph_checklist.md` |
| Product lead | Nur Aina Suhaila Binti Abdul Ghani (310176)| `product/dashboard.html`, `run_all.py`, `README.md` |

Roles and graph owners are described in `docs/proposal.md` and `docs/contribution_group_F.md`.

## 11. Documentation

`docs/proposal.md` · `docs/data_card.md` · `docs/decision_log.md` · `docs/analysis_findings.md` · `docs/report.md` · `docs/graph_checklist.md` · `docs/peer_run.md` · `docs/contribution_group_F.md` · `docs/ai_use.md` · 

## 12. Sources

Department of Statistics Malaysia (DOSM). *Labour Force Survey by State and Sex (lfs_state_sex)*. OpenDOSM. https://open.dosm.gov.my/data-catalogue/lfs_state_sex. Licence: CC BY 4.0. Accessed 2026-04-01.
