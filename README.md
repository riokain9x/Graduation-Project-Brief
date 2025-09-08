# 1. Project Overview

## 1.1. Project Title
**Analyzing Employee Well-being and Performance Patterns Across Remote, Hybrid, and On-site Work Arrangements**

## 1.2. Purpose and Outcome
- **Purpose.** To examine how different work arrangements (Remote, Hybrid, On-site) are associated with employee well-being outcomes, and to identify factors that relate to work–life balance, satisfaction with remote work, and mental health signals.
- **Outcome.** Evidence-based insights on which work model is associated with higher well-being, plus practical, data-informed recommendations about meeting frequency, workload management, and organizational support that help preserve mental health while sustaining productivity.

> **Note.** The dataset is cross-sectional and self-reported. Results indicate **associations**, not causal effects.

---

# 2. Dataset

## 2.1. Source
- **Origin:** Kaggle — *Remote Work and Mental Health Survey Dataset*  
- **Author:** `iramshahzadi9`  
- **URL:** https://www.kaggle.com/datasets/iramshahzadi9/remote-work-and-mental-health

## 2.2. Description
A cross-sectional survey dataset covering modern work experiences: work arrangements, satisfaction with remote work, productivity change, stress level, lifestyle factors (sleep, physical activity), organizational support, and demographics (role, industry, region, age, gender).

## 2.3. Key Fields & Levels
- **Gender:** Female, Male, Non-binary, Prefer not to say  
- **Job_Role:** Data Scientist, Designer, HR, Marketing, Project Manager, Sales, Software Engineer  
- **Industry:** Consulting, Education, Finance, Healthcare, IT, Manufacturing, Retail  
- **Work_Location:** Hybrid, Onsite, Remote  
- **Stress_Level:** High, Low, Medium  
- **Mental_Health_Condition:** Anxiety, Burnout, Depression, Unknown (*Unknown represents missing information*)  
- **Access_to_Mental_Health_Resources:** No, Yes  
- **Productivity_Change:** Decrease, Increase, No Change  
- **Satisfaction_with_Remote_Work:** Neutral, Satisfied, Unsatisfied (treated as an **ordinal** perception of remote-work satisfaction)  
- **Physical_Activity:** Daily, Unknown, Weekly (*Unknown represents missing information*)  
- **Sleep_Quality:** Average, Good, Poor (ordinal)  
- **Region:** Africa, Asia, Europe, North America, Oceania, South America  
- **Work_Life_Balance_Rating:** 1–5 (ordinal; higher is better)  
- **Social_Isolation_Rating:** 1–5 (ordinal; higher is more isolation)  
- **Employee_ID:** Unique row identifier  
- **Age:** Numeric (years)  
- **Company_Support_for_Remote_Work:** 1–5 (ordinal; higher is more perceived company support)

> During cleaning, all 1–5 scales are treated as numeric ordinals; category values such as *Unknown* are retained to represent missingness explicitly.

---

# 3. Data Ingestion & Cleaning (Power BI + Optional Python)

This project’s dashboard and analysis were built in **Power BI**. The ingestion/cleaning flow was implemented in **Power Query** (inside the `.pbix`) and optionally replicated in Python for reproducibility.

## 3.1. Typical Cleaning Steps (conceptual)
1. Import `Impact_of_Remote_Work_on_Mental_Health.csv`  
2. Standardize labels (trim, lowercase where applicable; keep human-readable labels for visuals)  
3. Convert 1–5 scales to **Whole number** (numeric)  
4. Keep explicit *Unknown* levels for categorical columns where the survey left answers blank  
5. Verify numeric types for `Age`, `Hours_Worked_Per_Week`, `Number_of_Virtual_Meetings`  
6. Export a clean table as `remote_work_clean.csv` for reproducibility

## 3.2. Optional Python (Colab) — Recreate the clean CSV
> Use this notebook to produce `remote_work_clean.csv` if you prefer a code path. The same clean file is used by the PBIX.

```python
# Final_Project.ipynb — minimal data prep to mirror Power Query
import pandas as pd

# 1) Read raw CSV
df = pd.read_csv('Impact_of_Remote_Work_on_Mental_Health.csv')

# 2) Drop technical ID if present
df = df.drop(columns=['Employee_ID'], errors='ignore')

# 3) Fill explicit Unknowns for survey-style missing (categoricals)
for col in ['Mental_Health_Condition', 'Physical_Activity']:
    if col in df.columns:
        df[col] = df[col].fillna('Unknown')

# 4) Ensure numeric types for key metrics
num_cols = [
    'Age', 'Hours_Worked_Per_Week', 'Number_of_Virtual_Meetings',
    'Company_Support_for_Remote_Work', 'Work_Life_Balance_Rating', 'Social_Isolation_Rating'
]
for c in num_cols:
    if c in df.columns:
        df[c] = pd.to_numeric(df[c], errors='coerce')

# 5) Save clean CSV for Power BI
df.to_csv('remote_work_clean.csv', index=False)
print('Saved: remote_work_clean.csv, shape =', df.shape)
```

> The Power BI file `Final Project.pbix` references either the raw CSV or the clean CSV and applies the same cleaning logic in Power Query before visuals.

---

# 4. Visualization Design (Power BI)

## 4.1. Baseline Structure Reading
- **Pie/Column/Bar** charts for each categorical field to understand distributions and spot data-quality issues (levels, sparsity).

## 4.2. Core Visuals (centered on Satisfaction & Work Location)
- **Baseline (100% Stacked Column):** *Work_Location* on X, *Satisfaction_with_Remote_Work* as legend, *Count* as values → compare satisfaction mix across Remote/Hybrid/Onsite.
- **Company Support → Satisfaction:** (i) **100% Stacked Column** by support level (1–5), (ii) **Ribbon Chart** to see how the share of Remote/Hybrid/Onsite shifts as support increases.
- **Lifestyle “buffer”:** **Matrix/Heatmap** of *Work_Location × Sleep_Quality* with *Satisfied %*.
- **Workload shape:** **Histogram (binning)** over `Hours_Worked_Per_Week` (and/or `Number_of_Virtual_Meetings`) with 100% stacked by *Work_Location*; optionally small multiples by stress.

## 4.3. Slicers
- `Company_Support_for_Remote_Work`, `Sleep_Quality`, `Stress_Level`, `Industry`, `Job_Role`, `Region` to test robustness of patterns.

---

# 5. Findings & Insights

## 5.1. Satisfaction differs by Work Arrangement
- In this dataset, **Onsite** shows a **higher share of *Satisfied*** compared to **Hybrid** and **Remote**, while **Remote** shows the lowest. This baseline frames the subsequent analysis (why/how).

## 5.2. Productivity Polarization under Remote
- When comparing with `Productivity_Change`, **Remote** exhibits **higher shares in both Increase and Decrease** relative to other setups (i.e., more polarized self-reported productivity).  
- Interpretation: remote work appears to amplify differences in self-management and environment—some thrive, some struggle.

## 5.3. Stress Pattern
- **Remote** tends to show a **higher share of High stress** than Hybrid/Onsite in like-for-like comparisons. This pattern remains when slicing by support levels or hour bins, suggesting an association beyond raw workload alone.

## 5.4. Cross-check with Work–Life Balance
- Using `Work_Life_Balance_Rating` as an additional lens, **Remote** respondents more often report **lower WLB** relative to Onsite (Hybrid is in-between). This triangulates the Satisfaction baseline.

## 5.5. Workload (Hours, Meetings)
- **Average hours** and **average virtual meetings** are **not substantially different** across setups; distributions are broadly similar. Thus, hours/meetings alone do not fully explain satisfaction differences.

## 5.6. Company Support is a Strong Lever
- As `Company_Support_for_Remote_Work` **increases** from 1 to 5, the **share of Satisfied** **rises** and **Unsatisfied** declines; this gradient **differs by Work_Location** (e.g., Hybrid benefits strongly at high support).

## 5.7. Lifestyle
- `Sleep_Quality` shows **modest** but **consistent** differences: *Good* sleep is associated with higher *Satisfied %*, most visible in **Hybrid**; `Physical_Activity` shows **minor** differences in this dataset.

## 5.8. Experience & Age Structure
- **Remote** has a relatively higher share in the **2–6 years experience** band, and age distribution clusters around **~30**. These structure effects can partially explain satisfaction differences across setups.

## 5.9. Demographic Mix & Access to Mental Health Resources
- The **Remote** group includes higher shares of certain demographic categories (e.g., Female, Prefer not to say), and a non-trivial subset indicates **not accessing mental health resources**.  
- Implication: emphasize **psychological safety**, **inclusive policies**, and **confidential access** to resources, particularly for remote teams.

> All insights above are descriptive and context-sensitive. Always check slicers (Industry/Role/Region) to avoid aggregation artifacts (e.g., Simpson’s paradox).

---

# 6. Recommendations

## 6.1. Strengthen Company Support (the biggest lever)
- Formalize **mentorship/peer-to-peer** systems for Remote/Hybrid.
- Provide **tools/equipment** and clear collaboration norms to reduce friction.
- Track **Δ Satisfied %** when support programs are introduced.

## 6.2. Workload & Meetings
- Pilot **meeting caps** (e.g., per week) or “no-meeting” blocks; monitor changes in *Satisfied %* and *High Stress %*.
- Evaluate meeting **necessity** and **asynchronous** alternatives.

## 6.3. Lifestyle & Mental Health
- Promote **sleep hygiene** and **micro-breaks**; encourage **physical activity**.
- Ensure **confidential access** to mental health resources and **inclusive communication** for all identity groups.

## 6.4. Measurement & Pilots
- Use A/B-style pilots by team/setup: baseline → intervention → follow-up (**Δ Satisfied %** and **Δ WLB**).

---

# 7. Limitations
- Cross-sectional, **self-reported** data; no causal identification.  
- Potential **confounding** by age/experience/industry/role/region.  
- Some **Unknown** levels encode missingness and can bias naïve comparisons.

---

# 8. Reproducibility & File Map

1. **`README.md`** — this report (research motivation, method, insights, and recommendations).  
2. **`Final Project.pbix`** — Power BI file used to build all visuals and explore insights.  
3. **`Impact_of_Remote_Work_on_Mental_Health.csv`** — raw dataset.  
4. **`remote_work_clean.csv`** — cleaned dataset exported for reuse.  
5. **`Final_Project.ipynb`** — Colab notebook for optional code-based cleaning and export.

> Open `Final Project.pbix` for the full interactive dashboard. If needed, run `Final_Project.ipynb` to regenerate `remote_work_clean.csv` from the raw CSV.

---

# 9. (Optional) DAX Cheatsheet Used in the PBIX

```DAX
-- Base counts
Total Rows = COUNTROWS('remote_work_clean')

Satisfied Count =
CALCULATE(
    [Total Rows],
    'remote_work_clean'[Satisfaction_with_Remote_Work] = "Satisfied"
)

Neutral Count =
CALCULATE(
    [Total Rows],
    'remote_work_clean'[Satisfaction_with_Remote_Work] = "Neutral"
)

Unsatisfied Count =
CALCULATE(
    [Total Rows],
    'remote_work_clean'[Satisfaction_with_Remote_Work] = "Unsatisfied"
)

-- Percentages
Satisfied %   = DIVIDE([Satisfied Count],   [Total Rows])
Neutral %     = DIVIDE([Neutral Count],     [Total Rows])
Unsatisfied % = DIVIDE([Unsatisfied Count], [Total Rows])

-- Share within Support levels
Total at Support =
CALCULATE([Total Rows], ALLEXCEPT('remote_work_clean', 'remote_work_clean'[Company_Support_for_Remote_Work]))

Share % of Location in Support =
DIVIDE([Total Rows], [Total at Support])

-- Safe versions for fixed Support levels (if the column is text, VALUE() coerces)
Satisfied % Support 5 =
VAR _lvl = 5
RETURN
DIVIDE(
    CALCULATE([Satisfied Count],
        FILTER(ALL('remote_work_clean'[Company_Support_for_Remote_Work]),
               VALUE('remote_work_clean'[Company_Support_for_Remote_Work]) = _lvl)),
    CALCULATE([Total Rows],
        FILTER(ALL('remote_work_clean'[Company_Support_for_Remote_Work]),
               VALUE('remote_work_clean'[Company_Support_for_Remote_Work]) = _lvl))
)

Satisfied % Support 1 =
VAR _lvl = 1
RETURN
DIVIDE(
    CALCULATE([Satisfied Count],
        FILTER(ALL('remote_work_clean'[Company_Support_for_Remote_Work]),
               VALUE('remote_work_clean'[Company_Support_for_Remote_Work]) = _lvl)),
    CALCULATE([Total Rows],
        FILTER(ALL('remote_work_clean'[Company_Support_for_Remote_Work]),
               VALUE('remote_work_clean'[Company_Support_for_Remote_Work]) = _lvl))
)

Delta Satisfied % (5–1) = [Satisfied % Support 5] - [Satisfied % Support 1]
```

---

# 10. How to Run

## 10.1. Power BI
- Open **`Final Project.pbix`** → refresh data sources (CSV files placed in the same folder).  
- Explore pages/slicers to verify the insights reported above.

## 10.2. Python (optional)
- Open **`Final_Project.ipynb`** in Colab or Jupyter.  
- Ensure `Impact_of_Remote_Work_on_Mental_Health.csv` is available in the working directory.  
- Run all cells to generate **`remote_work_clean.csv`**.

---

# 11. Conclusion
Work arrangement relates to well-being outcomes in this survey, with **Company Support** emerging as the most actionable lever. While **Onsite** shows higher satisfaction in this sample, **support improvements** and **meeting/workload hygiene** can lift outcomes across all setups—especially for **Remote/Hybrid** teams—without sacrificing productivity.
