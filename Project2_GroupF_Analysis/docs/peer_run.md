# Peer Run (Checkpoint 3)

Filled in by a member of another team who followed only our README on their own computer.

### Reviewer Information

- Reviewer name and team: Nur Ashila (Project_Group_A)
- Date: 15-12-2026
- Project version tested: Commit dated 15-12-2026

---

## Review Results

| Step | Worked? | What went wrong, exactly (copy the error) |
|--------|----------|----------|
| Created the environment and installed `requirements.txt` | Yes | No issues encountered |
| `python run_all.py` finished without errors | Yes | No errors reported |
| The dashboard or graph page opened in a browser without Python running | Yes | No issues encountered |
| Every number and graph appeared (no `nan`, `np.float64(...)` or empty cards) | Yes | All values and visualisations displayed correctly |

---

### Can you tell, within one minute, what question the product answers and what the answer is?

The project answers the question:

> How do unemployment rates and labour force participation differ across Malaysian states and between men and women from 2010 to 2025?

The reviewer understood that:

- Melaka, W.P. Putrajaya and Pulau Pinang had the lowest unemployment rates.
- Sabah and W.P. Labuan had the highest unemployment rates.
- Women generally experienced higher unemployment rates than men.
- Women's labour force participation increased between 2010 and 2025.

---

### One Thing That Was Confusing

The reviewer was initially unsure why the `both` category was removed from the analysis because DOSM provides overall values.

### One Suggestion

Add a short explanation on the dashboard and in the report stating that the `both` category was removed to avoid double counting and that male and female groups are analysed separately.

---

### Team Response

We accepted the suggestion and added a clearer explanation in:

- `decision_log.md`
- Data Card
- Analysis methodology section

The report now explicitly explains why the `both` category was removed and how this decision affects state rankings.

---

# Team Response to the Peer Run

| Problem the Reviewer Found | What We Changed (or Why Not) | Also Recorded in `decision_log.md`? |
|----------------------------|-------------------------------|-------------------------------|
| Reason for removing the `both` category was unclear | Added explanation to the methodology, decision log and report | Yes |
| Wanted clearer explanation of the main findings | Added summary text at the top of the dashboard and results section | Yes |