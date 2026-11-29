# Remote-Work-Mental-Health-Power-BI-Report
An interactive Power BI report exploring how work location, job characteristics, and lifestyle factors relate to stress and mental health among 5000 employees.

![Executive dashboard](images/01_Overview.png)

## Objective
Answer: *Does work location (Remote / Hybrid / Onsite) affect stress, mental health, productivity, and satisfaction? Which groups and factors stand out?*

## Dataset
- Source: [Kaggle: Remote Work & Mental Health](https://www.kaggle.com/datasets/waqi786/remote-work-and-mental-health)
- 5000 rows, one row per employee; demographics, work conditions, lifestyle, and well-being indicators.
- Note: group differences are very small, which suggests the data is likely synthetic (not confirmed by the dataset author).

## Tools & Skills
Power BI Desktop · Power Query · DAX · Dashboard design · Data storytelling

## Data Preparation (Power Query)
- Checked data types, nulls, and duplicates: no missing values and no duplicates. Employee_IDs were found in all 5000 rows; data types were already correct.
- Added calculated columns: `Age_Group` (22-29, 30-39, 40-49, 50-60), working-hours groups, virtual-meeting groups, experience groups.
- Created sort-order columns for ordinal fields (Work Location, Stress Level, Sleep Quality, Age Group...) and hid them from report view.

## Data Model
The source is already a flat table (one row per employee), so I kept a single table instead of splitting dimension tables mechanically. Measures are organized into display folders (e.g., KPIs, Stress, Mental Health, Reference Lines) inside the main table.

## Key Measures (DAX)
```DAX
High Stress Rate =
CALCULATE([Total Employees],Impact_of_Remote_Work_on_Mental_Health[Stress_Level] = "High")/[Total Employees]

Mental Health Issue Rate =
CALCULATE([Total Employees],Impact_of_Remote_Work_on_Mental_Health[Mental_Health_Condition] <> "None")/[Total Employees]

Overall High Stress Rate =
CALCULATE([High Stress Rate],REMOVEFILTERS(Impact_of_Remote_Work_on_Mental_Health[Job_Role]))
```

## Report Pages
| Page | Purpose |
|---|---|
| 1. Overview | KPI cards + headline comparison by work location (exported as PDF) |
| 2. Work Location | Remote vs Hybrid vs Onsite across isolation, work-life balance, hours, satisfaction |
| 3. Affected Employees | Differences by job role, industry, age, gender, experience |
| 4. Impact Factors | Working hours, meetings, sleep, activity, support, access to resources |

## Key Findings
1. Overall: 33.72% High Stress, 76.08% report at least one condition.
2. Differences across work location, role, age and gender are small (mostly under 2-3 percentage points); most groups sit close to the overall rates.
3. The largest gap is satisfaction with remote work: 30.28% satisfied among Remote vs 36.16% among Onsite.
4. Slight pattern: High Stress falls from 34.66% (poor sleep) to 32.07% (good sleep); worth testing on real data.

## Limitations
- Data is likely synthetic; differences may be random noise.
- Correlation only, no causal claims.
- Some subgroups (industry × condition) are small, so percentages fluctuate.
- The satisfaction question is about remote work, so its meaning for Onsite
  employees is unclear.
- No statistical significance tests were run.

## Files
- `Remote Work - Mental Health.pbix`: full report (open with Power BI Desktop)
- `Executive_Dashboard.pdf`: one-page dashboard
- `images/`: screenshots of each page

## Author
[Thùy Trang] · [thuytrang0811.neu@gmail.com]
