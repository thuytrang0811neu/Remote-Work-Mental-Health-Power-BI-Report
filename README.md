# Remote-Work-Mental-Health-Power-BI-Report
An interactive Power BI report exploring how work location, job characteristics, and lifestyle factors relate to stress and mental health among 5,000 employees.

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
- Checked data types, nulls, and duplicates: [your result].
- Added calculated columns: `Age_Group` (22-29, 30-39, 40-49, 50-60), working-hours groups, virtual-meeting groups, experience groups.
- Created sort-order columns for ordinal fields (Work Location, Stress Level, Sleep Quality, Age Group...) and hid them from report view.

