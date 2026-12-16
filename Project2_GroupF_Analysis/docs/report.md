# Report: Unemployment and Labour Force Participation by State and Sex in Malaysia (2010–2025)

**Group:** Project_Group_F (STISK2023).

**Data:** DOSM Labour Force Survey by state and sex (OpenDOSM `lfs_state_sex.csv`, CC BY 4.0), 16 states and federal territories, 2010–2025 (510 cleaned rows).

Figure numbers follow `src/visualise.py` and the graph page.

## Summary of Answers

**Research Question 1.**

Melaka (1.00%), W.P. Putrajaya (1.25%) and Pulau Pinang (2.05%) had the lowest median unemployment rates between 2010 and 2025, and Sabah (5.80%) and W.P. Labuan (5.05%) the highest. Women's median rate was higher than men's in 14 of 16 states, by up to 1.70 percentage points (Pahang); the gap is close to zero in Selangor, Pulau Pinang and W.P. Kuala Lumpur, and reversed in W.P. Labuan (−2.85).

**Research Question 2.**

Women's median participation rose from 43.2% to 51.1% (+7.9 points), mostly by 2013, while men's stayed between 77.7% and 81.2%. Unemployment peaked in 2020–2021 (men 4.00% in 2020, women 4.40% in 2021) and in 2025 was at its lowest of the period (men 2.35%, women 2.90%). In W.P. Kuala Lumpur, Johor and Pulau Pinang the overall employment-to-population ratio rose by 9.7, 8.0 and 4.0 points from 2010 to 2025; since 2015 women's participation kept rising only in W.P. Kuala Lumpur.

**What this means for a final-year student.**

Melaka, W.P. Putrajaya and Pulau Pinang had the lowest typical unemployment, and Sabah and W.P. Labuan the highest. Women face higher unemployment than men in most states, so female graduates should also check the gap for each state. These figures cover all workers aged 15–64, not only graduates, and show patterns, not causes.

# Figure 1: State Unemployment Ranking

## Research Question

Which states recorded the highest and lowest unemployment rates?

## Findings

The analysis shows clear differences in unemployment rates across Malaysian states.

Melaka recorded the lowest median unemployment rate at 1.00%, followed by W.P. Putrajaya at 1.25%, while Sabah recorded the highest median unemployment rate at 5.80%.

These findings indicate that labour market conditions vary across different regions of Malaysia.

## Conclusion

States such as Sabah and W.P. Labuan recorded relatively higher unemployment rates, while W.P. Putrajaya, Melaka, and Pulau Pinang recorded lower unemployment rates.

## Method and Limitations

- Method: for each state, the median `u_rate` over 2010–2025, using the cleaned `male` and `female` rows (510 rows). The median is not weighted by population.
- This is not DOSM's combined `both` rate, which was removed in cleaning to avoid double counting. If the `both` rows were used instead, W.P. Labuan (6.65%) would be highest and Sabah second (5.70%). Sabah and W.P. Labuan are far above all other states under both methods.
- W.P. Labuan has a very small labour force (about 47,000 people in 2025), so its rate is more variable.
- W.P. Putrajaya has 15 years of data (2011–2025); all other states have 16.
- All Peninsular Malaysian states stayed at or below 3.75%.

# Figure 2: Labour Force Participation Rate by Sex

## Research Question

How did the labour force participation rate of men and women change from 2010 to 2025?

## Method

For each year, the median `p_rate` across states was calculated separately for `male` and `female` (not weighted by population).

## Findings

The female median participation rate rose from 43.2% in 2010 to 51.1% in 2025 (+7.9 percentage points). Most of the rise came early: it reached 50.9% in 2013 and stayed between 50.3% and 51.6% afterwards.

The male rate stayed between 77.7% and 81.2%.

The male–female gap therefore narrowed from 34.5 percentage points in 2010 to about 30 points in 2025.

Across all state-years, higher participation went with lower unemployment for women (r = −0.43) but with higher unemployment for men (r = +0.31).

## Conclusion

Women's participation grew mainly between 2010 and 2013 and has been roughly flat since, while men's stayed high. The correlations describe how the two rates move together across states and years; they do not show that one causes the other.

## Limitations

- Medians across states are not weighted by population.
- Participation is measured for ages 15–64 only.
- Selangor's 2010 figures are not strictly comparable with later years, because DOSM's notes on related state tables say Putrajaya was counted inside Selangor before 2011.

# Figure 3: Male–Female Unemployment Gap by State

## Research Question

In which states is the gap between male and female unemployment largest?

## Method

For each state, the median `u_rate` over 2010–2025 was calculated separately for `male` and `female`. The gap is female minus male, in percentage points.

## Findings

Women's median unemployment rate was higher than men's in 14 of 16 states.

The largest gaps were in Pahang (+1.70: women 3.80%, men 2.10%), Perlis (+1.35) and Perak (+1.30).

The gap was smallest (+0.10) in Selangor, Pulau Pinang and W.P. Putrajaya.

Two places went the other way: W.P. Kuala Lumpur (−0.10) and W.P. Labuan, where men's rate (7.45%) was much higher than women's (4.60%), a gap of −2.85.

## Conclusion

Women generally experienced higher unemployment rates than men across most states.

## Limitations

- W.P. Labuan's labour force is small, so its large gap should be read with care.
- Differences of 0.1–0.2 points are within normal survey noise.

# Data Cleaning and Quality Checks

## Raw Data

The raw file `lfs_state_sex.csv` has 1,908 rows and 10 columns:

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

Each row describes one state, one sex group (`both`, `male` or `female`) and one year.

The raw data covers 1982–2025.

W.P. Labuan starts in 1992 and W.P. Putrajaya starts in 2011.

## Data Checks

Seven checks run on the raw data before any cleaning (`src/load_check.py`). If any check fails, the pipeline stops.

All seven checks passed:

1. All 10 required columns are present.
2. No missing values in any of the 10 columns.
3. No duplicate (state, sex, date) rows.
4. `u_rate` is between 0 and 100.
5. All years are between 1982 and 2025.
6. `sex` contains only `both`, `male` and `female`.
7. There are 16 distinct states and federal territories.

# Figure 4: Male and Female Unemployment Rates

## Research Question

How wide is the gap between male and female unemployment rates, and how did it change from 2010 to 2025?

## Method

For each year, the median `u_rate` across states was calculated separately for `male` and `female` (using the cleaned data).

The median is not weighted by state population, so it is not the national unemployment rate.

## Findings

Female unemployment was higher than male unemployment in every year from 2010 to 2025.

The gap was between 0.15 and 0.90 percentage points.

It was largest in 2010 and 2016 (0.90) and smallest in 2023 (0.15).

From 2010 to 2019 the average gap was about 0.7 percentage points.

Both rates rose sharply in 2020–2021.

The male rate went from 2.75% in 2019 to 4.00% in 2020, and the female rate from 3.40% to 4.35%.

After 2021 both rates fell, and in 2025 they were at their lowest level of the period (male 2.35%, female 2.90%).

## Conclusion

Women had a higher median unemployment rate than men in every year of the period.

## Limitations

- The median across states treats every state equally, regardless of its population.
- W.P. Putrajaya is included from 2011 only.
- The data are survey estimates, so small differences should be read with care.

# Figure 5: Female Participation and the Overall Employment-to-Population Ratio in Three Key States

## Research Question

To what extent did women's participation move together with the overall employment-to-population ratio (`ep_ratio`) in W.P. Kuala Lumpur, Johor and Pulau Pinang?

## Method

The overall `ep_ratio` (both sexes) was rebuilt as employed people divided by the working-age population, using `lf`, `lf_unemployed` and `p_rate` from the male and female rows.

Female participation is the `p_rate` of the `female` rows.

## Conclusion

Over the full period, women's participation and the overall employment ratio rose together in all three states, most strongly in W.P. Kuala Lumpur.



# Overall Limitations

1. Medians across states are not weighted by population, so they are not national rates.
2. The data are survey estimates, so small differences may be noise.
3. The data cover all workers aged 15–64, not only graduates.
4. The results show patterns, not causes.