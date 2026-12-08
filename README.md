# Diabetes 30-Day Hospital Readmission Analysis
### Identifying High-Risk Patients for Priority Follow-up

## Project Overview

Hospital readmissions place additional pressure on healthcare systems and increase the burden on patients. Since hospitals have limited resources for post-discharge follow-up, identifying patients who are more likely to return within 30 days can help prioritize care coordination and intervention efforts.

This project analyzes diabetic patient hospital encounters to understand readmission patterns, identify high-risk patient segments, and generate actionable recommendations for prioritizing follow-up.

**Business Question:** If follow-up capacity is limited, which diabetic patients should hospitals prioritize to reduce 30-day readmissions?

## Dataset

**Source:** [UCI Diabetes 130-US Hospitals Dataset](https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008)

- Original records: 101,766 hospital encounters
- Features: 50
- Unique patients: 71,518
- Analysis cohort: 69,973 encounters after patient-level deduplication and exclusion of expired/hospice discharges.
- Target variable: 30-day readmission (`readmitted_30`)

The dataset contains patient demographics, admission information, diagnoses, laboratory procedures, medications, discharge details, and previous hospital utilization.

## Tools & Technologies

- **Python:** Data cleaning, exploratory data analysis, and visualization.
- **Pandas & NumPy:** Data manipulation and analysis.
- **Matplotlib:** Data visualization.
- **SQL (SQLite):** Cohort analysis, aggregations, CTEs, joins, and window functions.
- **SciPy:** Chi-square test of independence.
- **Jupyter Notebook:** Analysis and documentation.

## Project Workflow

### 1. Data Cleaning & Preparation
- Identified and removed duplicate records.
- Retained the first encounter for each patient to create a patient-level analysis cohort.
- Excluded expired and hospice discharge encounters.
- Evaluated missing values and handled selected categorical missing values.
- Created a binary target variable for readmission within 30 days.
- Derived age bands for patient segmentation.

### 2. Exploratory Data Analysis (EDA)
- Analyzed missing values and numerical distributions.
- Examined outliers using boxplots.
- Studied patient demographics and admission patterns.
- Compared hospital utilization metrics across readmission groups.
- Identified class imbalance in the target variable.

### 3. SQL Analysis
Used SQL queries, CTEs, conditional aggregation, and window functions to investigate:

- Overall cohort size and readmission rate.
- Readmission by admission type.
- High-priority patient segments based on age and previous inpatient visits.
- Readmission patterns by length of hospital stay.
- Impact of previous inpatient visits.
- Readmission by discharge destination.
- Relationship between insulin changes and readmission.
- HbA1c testing patterns.
- Medical specialties with above-average readmission rates.
- Readmission across medication-count groups.

### 4. Statistical Analysis
Performed one Chi-square test of independence to examine whether admission type and 30-day readmission were associated.

- Null hypothesis (H0): Admission type and readmission are independent.
- Alternative hypothesis (H1): Admission type and readmission are associated.
- Significance level: 0.05.

## Key Findings

| Metric | Result |
|---|---:|
| Analysis cohort | 69,973 |
| 30-day readmissions | 6,277 |
| Overall readmission rate | 8.97% |
| Highest-risk discharge segment | Another care facility |
| Readmission rate for this segment | 15.08% |
| Readmission rate for patients with 2+ prior inpatient visits | 21.49% |

### Important Insights

**1. Previous hospital utilization matters**

Patients with two or more previous inpatient visits had a 21.49% readmission rate, approximately 2.40 times the overall rate.

**2. Discharge destination is an important segmentation factor**

Patients discharged to another care facility had a 15.08% readmission rate, compared with approximately 7% among patients discharged home.

This group accounted for 28.7% of all readmissions while representing only 17.1% of the analysis cohort.

**3. Medication burden and hospital stay**

Patients receiving more medications and experiencing longer hospital stays generally showed higher readmission rates.

**4. Admission type has limited practical importance**

The Chi-square test returned:

- Chi-square statistic: 9.75
- Degrees of freedom: 2
- P-value: 0.008
- Cramér's V: approximately 0.013

Although the association was statistically significant, the difference between the highest and lowest admission-type readmission rates was only 0.89 percentage points. This indicates a very weak practical association.

## Business Recommendations

Based on the analysis:

1. Prioritize follow-up calls and care coordination for patients discharged to another care facility.
2. Flag patients with two or more previous inpatient visits for additional discharge planning and monitoring.
3. Include medication reviews and post-discharge care coordination for patients with higher medication burdens.
4. Avoid using admission type as the primary criterion for allocating follow-up resources because its practical effect is negligible.

## Limitations

- The dataset represents historical US hospital encounters from 1999–2008.
- The analysis is observational and does not establish causation.
- Several features contain substantial missing values.
- Some medical specialty groups have relatively small sample sizes.
- Patient-level deduplication means the analysis focuses on first retained encounters rather than all repeat encounters.
- Findings may not generalize to current healthcare systems or other countries.

## Conclusion

This project demonstrates how healthcare data analytics can translate hospital encounter records into actionable operational insights.

By combining Python-based data cleaning and EDA, SQL-driven segmentation, and statistical testing, the analysis identifies patient groups that may benefit from prioritized post-discharge follow-up.

The key finding is that **patients discharged to another care facility and those with multiple previous inpatient visits deserve greater attention when allocating limited follow-up resources.**

---

**Project Type:** Healthcare Analytics | SQL Business Analysis | Exploratory Data Analysis

**Author:** Shruti Sinha
