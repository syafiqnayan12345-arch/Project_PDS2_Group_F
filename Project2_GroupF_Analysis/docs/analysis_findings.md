# Analysis Findings

## Research Question 1

This analysis examined unemployment rates across Malaysian states from 2010 to 2025. The results were used to identify states with relatively low and high unemployment rates and to compare the differences between male and female workers.

### Method
The median unemployment rate (`u_rate`) of each state over the 2010–2025 period was calculated using the 510-row cleaned dataset containing both male and female observations. The results were summarised in **Table 1 (`state_sex_summary.csv`)** and **Table 2 (`state_gender_gap.csv`)**.

### Key Findings

1. The states with the lowest median unemployment rates were:
   - Melaka: **1.00%**
   - W.P. Putrajaya: **1.25%**
   - Pulau Pinang: **2.05%**

   The highest median unemployment rates were recorded in:
   - Sabah: **5.80%**
   - W.P. Labuan: **5.05%**

   The remaining states recorded median unemployment rates ranging from **2.65% to 3.75%**.

2. Female median unemployment rates were higher than male rates in **14 out of 16 states**.

   The largest gender gaps (female minus male) were observed in:
   - Pahang: **+1.70 percentage points**
   - Perlis: **+1.35 percentage points**
   - Perak: **+1.30 percentage points**

   The smallest gaps were found in:
   - Selangor: **+0.10**
   - Pulau Pinang: **+0.10**
   - W.P. Putrajaya: **+0.10**

3. Two exceptions were identified:
   - W.P. Labuan: **−2.85 percentage points**
   - W.P. Kuala Lumpur: **−0.10 percentage points**

These results indicate that women generally experienced higher unemployment rates than men across most Malaysian states.

---

## Research Question 2

Labour force participation rates and employment-to-population ratios were analysed to examine labour market changes over time. Differences between sexes and trends in selected states were also investigated.

### Method
Annual median values across all states were calculated for each sex and recorded in **Table 3 (`annual_medians.csv`)**. Trends for W.P. Kuala Lumpur, Johor, and Pulau Pinang were further analysed and presented in **Table 4 (`three_key_state.csv`)**.

### Key Findings

1. Female labour force participation increased from **43.2% in 2010** to **51.1% in 2025**, representing an increase of **7.9 percentage points**. Most of this increase occurred by **2013**, when participation reached **50.9%**.

   Male participation remained relatively stable, ranging between **77.7% and 81.2%** throughout the period.

2. Female unemployment rates were consistently higher than male unemployment rates in every year, with the gender gap varying from **0.15 to 0.90 percentage points**.

   - Male unemployment peaked at **4.00% in 2020**.
   - Female unemployment peaked at **4.40% in 2021**.
   - The lowest rates were recorded in **2025**, at **2.35% for males** and **2.90% for females**.

3. Across all 255 state-year observations, labour force participation and unemployment showed:
   - A negative correlation for women (**r = -0.43**)
   - A positive correlation for men (**r = 0.31**)

   These values are descriptive and do not imply causation.

4. Changes between 2010 and 2025 for the selected states are shown below:

| State | Female Participation | Employment-to-Population Ratio |
|---------|---------|---------|
| W.P. Kuala Lumpur | 54.3% → 66.9% | 64.2% → 73.9% |
| Johor | 43.2% → 51.1% | 62.4% → 70.4% |
| Pulau Pinang | 56.2% → 58.3% | 66.8% → 70.8% |

5. Since 2015, female participation has:
   - Increased in W.P. Kuala Lumpur by **7.7 percentage points**
   - Remained almost unchanged in Johor (**+0.2 points**)
   - Slightly decreased in Pulau Pinang (**−0.7 points**)

   However, employment-to-population ratios increased in all three states:
   - W.P. Kuala Lumpur: **+5.7 points**
   - Johor: **+5.3 points**
   - Pulau Pinang: **+2.1 points**

These findings suggest that improvements in employment outcomes do not always correspond to increases in female labour force participation.

---



# Conclusion

The analysis highlights important differences in labour market conditions across Malaysian states between 2010 and 2025.

Melaka, W.P. Putrajaya, and Pulau Pinang recorded the lowest typical unemployment rates, while Sabah and W.P. Labuan experienced the highest unemployment rates. These two territories also showed the greatest labour market instability.

In most states, women experienced higher unemployment rates than men, indicating the importance of examining gender differences when evaluating employment opportunities. Female labour force participation increased substantially over the study period, although most of the improvement occurred before 2013. Among the three selected states, continuous growth in female participation after 2015 was observed only in W.P. Kuala Lumpur.

Overall, the findings provide useful labour market insights for graduates and job seekers when assessing employment opportunities across different Malaysian states.

---

# Limitations

1. Median values across states were not weighted by population size and therefore should not be interpreted as national rates.

2. The data are based on survey estimates, meaning that very small differences (approximately 0.1–0.2 percentage points) may reflect sampling variation rather than meaningful change.

3. The analysis covers all individuals aged 15–64 and is not limited to graduates. It also does not provide information on salaries, occupations, or industry demand.

4. W.P. Putrajaya contains only 15 years of observations (from 2011 onward), while W.P. Labuan has a relatively small labour force population. Results for these areas should therefore be interpreted with caution.

5. Correlation results and selected state comparisons describe observed patterns only and should not be interpreted as evidence of causal relationships.