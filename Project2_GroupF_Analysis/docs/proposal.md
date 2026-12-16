# Proposal: Comparison of Unemployment Rates and Labour Force Participation Gaps by State and Sex in Malaysia (2010–2025)

## User and Decision
- **Target user:** Final-year public university students in Malaysia (both male and female graduates).
- **Decision:** Identify target states that offer lower unemployment rates and stable labour force participation across sexes before submitting first-job applications.

## Research Questions
1. Which states recorded the lowest and highest median unemployment rates (`u_rate`) between 2010 and 2025, and how wide is the gap between male (`male`) and female (`female`) workers?
2. How have labour force participation rates (`p_rate`) and unemployed rate (`u_rate`) changed by sex from 2010 to 2025 and To what extent has increased female labor force participation driven overall changes in (`ep_ratio`) across key Malaysian states over the past decade?

### Clarification of the research questions (added 2026-12-15)

- Research Question 1 is answered with the median `u_rate` of each state over 2010–2025 and the female-minus-male gap in each state.
- Research Question 2 is answered descriptively: (a) the median `p_rate` and `u_rate` by sex for each year; (b) for the three key states (W.P. Kuala Lumpur, Johor and Pulau Pinang), how female `p_rate` and the overall `ep_ratio` moved between 2010 and 2025. "Driven" is read as "moved together with": this data can show patterns but not causes.


## Data

- **Dataset:** Labour Force Survey (LFS) by state and sex, OpenDOSM dataset `lfs_state_sex` (`lfs_state_sex.csv`)
- **Publisher and link:** Department of Statistics Malaysia (DOSM), https://open.dosm.gov.my/data-catalogue/lfs_state_sex
- **Licence:** CC BY 4.0
- **Size and coverage:** 1,908 rows × 10 columns; 16 states and federal territories; raw data 1982–2025, study window 2010–2025
- **One row:** one state, one sex group (`both`, `male` or `female`) and one year
- **Access:** downloaded by code with no login (`fetch_data.py`)

## Scope and Assumptions

- The data covers all working-age people (15–64), not only graduates, so the results show the general labour market and not graduate-specific job chances.
- The study window is 2010–2025. W.P. Putrajaya has data from 2011 only.
- The aggregate `both` rows are removed in cleaning so that men and women are not counted twice.
- Summaries use medians across states, which are not weighted by population.
- The results show patterns, not causes.

## Product Choice
- **Option B:** Graph page (`product/dashboard.qmd`)

### Planned graphs (one per member)

| Figure | Graph | Question | Kind |
|---|---|---|---|
| 1 | State unemployment ranking (bar chart) | RQ1 | Comparison between groups |
| 2 | Participation rate by sex, 2010–2025 (line chart) | RQ2 | Trend over time |
| 3 | Male vs female unemployment by state (dumbbell plot) | RQ1 | Comparison between groups |
| 4 | Unemployment rate by sex, 2010–2025 (line chart) | RQ2 | Trend over time |
| 5 | Female participation vs overall employment ratio in three key states (line charts) | RQ2 | Relationship between two measures over time |

Graph owners are listed in `contribution_group_F.md`.

## Team Roles (Project_Group_F)
- **Data lead:** Nurul Athirah Binti Mohd Rozali (Owns Stage 2: `fetch_data.py` & `docs/data_card.md`; Reviews Cleaning)
- **Cleaning lead:** Nur Hidayatul Aisya binti Jusoh(Owns Stage 3: `src/load_check.py`, `src/clean.py` & `docs/decision_log.md`; Reviews Data Card & Checks)
- **Analysis lead:** Sharifah Zulaikha binti Syed Zafrol Rizal (Owns Stage 4: `src/analyse.py`; Reviews Graphs)
- **Graphs lead:** Muhammad Syafiq bin Azharul Nayan (Owns Stage 5: `src/visualise.py` & `docs/graph_checklist.md`; Reviews Analysis)
- **Product lead:** Nur Aina Suhaila Binti Abdul Ghani (Owns Stage 6: `product/dashboard.qmd`, `run_all.py` & `README.md`; Reviews Full Fresh Run)

