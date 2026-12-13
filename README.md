# Student Lifestyle and Wellbeing Analytics (SQL Server + Tableau)

An exploratory analysis of 502 student survey responses covering study pressure, sleep, diet, financial stress and self-reported depression. SQL Server is used for data profiling and cleaning, and Tableau for the visual analysis.

> **Sensitive topic:** this dataset contains self-reported mental-health information. The analysis shows how responses relate to each other. It does not diagnose anyone, and it does not show that one factor causes another.

## Business question
Which lifestyle and academic factors are most associated with students reporting depression?

## Data
- **File:** `data/student_lifestyle_dataset.csv`, 502 rows and 11 columns, no missing values and no duplicate rows.
- **Columns:** Gender, Age (18-34), Academic Pressure (1-5), Study Satisfaction (1-5), Sleep Duration (4 categories), Dietary Habits (Healthy / Moderate / Unhealthy), suicidal thoughts (Yes/No), Study Hours (0-12), Financial Stress (1-5), Family History of Mental Illness (Yes/No), Depression (Yes/No).
- **Balance:** 252 respondents are labelled Depression = Yes and 250 are No, an almost exact 50/50 split. That points to a sampled or curated dataset, not a random population sample.
- **Source and licence:** <!-- Add the source link and licence here before making the repo public. -->

## SQL (`sql/01_data_preparation.sql`)
The script, run against SQL Server, does the following:
1. Profiles every categorical column with `GROUP BY` counts (gender, sleep, diet, academic pressure, financial stress, study hours and others).
2. Standardises gender values (`Female` to `F`, `male` to `M`) and checks for blank and NULL values.
3. Creates an `Age_Group` column with `CASE`: A1 (18-24), A2 (25-30), A3 (31 and over).
4. Adds an `Index_Column` identity column.
5. Converts the Depression flag from 0/1 to No/Yes after changing the column type.

## Tableau workbook (`tableau/student_lifestyle_analysis.twb`)
The workbook connects to the SQL Server table and holds five worksheets: `AP & SC`, `FS & SC`, `SD & SC`, `SH & SC` and `SS & SC`. <!-- Edit: spell out what the abbreviations mean, probably Academic Pressure, Financial Stress, Sleep Duration, Study Hours and Study Satisfaction against student count. --> It contains worksheets only, with no combined dashboard yet.

## Findings computed from the dataset
Share of respondents with Depression = Yes, calculated directly from the CSV. These are associations only.

| Factor | Group | Depression = Yes |
|---|---|---|
| Overall | all 502 | 50.2% |
| Academic pressure | 1 (lowest) | 17.2% |
| | 3 | 50.4% |
| | 5 (highest) | 84.7% |
| Financial stress | 1 | 30.9% |
| | 5 | 70.8% |
| Study satisfaction | 1 (lowest) | 73.3% |
| | 5 (highest) | 30.9% |
| Dietary habits | Healthy | 39.8% |
| | Moderate | 47.7% |
| | Unhealthy | 62.7% |
| Suicidal thoughts | No | 26.0% |
| | Yes | 72.7% |
| Family history | No / Yes | 47.5% / 53.2% |
| Age group | A1 (18-24) | 61.5% |
| | A2 (25-30) | 47.2% |
| | A3 (31+) | 36.1% |
| Study hours | 0-4 / 5-8 / 9-12 | 35.4% / 57.1% / 59.0% |

Academic pressure, financial stress and study satisfaction show the clearest gradients. Gender makes little difference (female 48.5%, male 51.7%). Sleep duration does not show a steady pattern: three categories sit at about 52% and only "More than 8 hours" is lower, at 44.5%.

## Limitations
- Survey data from 502 respondents, nearly balanced on the outcome, so rates are not prevalence estimates.
- Associations in one dataset, with no causal claims. Reverse effects are possible (for example, students who feel depressed may report more pressure).
- Self-reported responses, with no clinical diagnosis.
- Study-hour bands (0-4, 5-8, 9-12) were chosen for this README and are not in the workbook.

## Repository structure
```
data/      student_lifestyle_dataset.csv
sql/       data preparation script
tableau/   Tableau workbook (.twb)
```

## How to use
1. Import the CSV into SQL Server and run `sql/01_data_preparation.sql`.
2. Open the `.twb` in Tableau Desktop and point the connection to your database.

## Author
Paras Shinkar
