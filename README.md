# US Healthcare Admissions & Cost Analysis (Excel)

An end-to-end Excel case study analysing **10,000 hospital admissions (Oct 2018 - Oct 2023)** to understand how patient demographics and admission types drive **treatment cost** and **hospital resource planning**.

**Tools:** Microsoft Excel (data cleaning, calculated columns, PivotTables, PivotCharts, summary tables)
**Skills shown:** data cleaning and validation, feature engineering, descriptive analysis, segmentation, business recommendations

---

## Business problem

Hospital managers need to know *who* they treat, *what it costs* and *when demand peaks*, so they can plan beds, staff and medicine stock. This project answers:

1. Which patient groups (age, gender, blood type) are linked to which medical conditions?
2. Which conditions arrive as planned (elective) vs. urgent or emergency admissions?
3. Where do treatment costs concentrate?
4. When is demand highest, and what can be scheduled or stocked ahead of time?

## Dataset

| | |
|---|---|
| Records | 10,000 patient admissions |
| Period | 30 Oct 2018 - 30 Oct 2023 |
| Patients | Age 18-85, 50.8% female / 49.2% male |
| Conditions | Hypertension, Obesity, Cancer, Arthritis, Asthma, Diabetes |
| Insurers | Medicare, Cigna, Aetna, Blue Cross, United Healthcare |

Full column descriptions: [`docs/data_dictionary.md`](docs/data_dictionary.md)

## Approach

1. **Clean** the raw data: typos in numbers, inconsistent labels, nulls ([cleaning log](docs/cleaning_log.md))
2. **Engineer features:** age category, patient segment (age group + gender), length of stay, admission day / month / year, week of month
3. **Analyse** with PivotTables in four stages: demographics, admission type, cost, resource planning
4. **Recommend** actions backed by the numbers

## Key findings

### 1. Demographics: each segment has a clear condition profile
![Condition mix by segment](images/condition_mix_by_segment.png)

- **Asthma** is the top condition for young patients (26% of young women, 27% of young men).
- **Hypertension** leads for middle-aged and senior men (31% and 26%).
- **Obesity** peaks in middle-aged women (25%).
- **Arthritis** is the top condition for senior women (20%); arthritis and cancer rise with age.

### 2. Admission type: some conditions can be planned, others cannot
![Admission type by condition](images/admission_type_by_condition.png)

- **Obesity (57%) and arthritis (55%)** are mostly elective, so they can be scheduled and rescheduled.
- **Asthma** arrives mostly as urgent (53%); **hypertension and diabetes** are mostly urgent or emergency (88% and 92%).
- Hypertension is the largest group (2,155 admissions, 21.6%), which makes its emergency load the biggest single planning issue.

### 3. Cost: condition matters far more than demographics
![Average bill by condition](images/avg_bill_by_condition.png)

| Cut | Highest | Lowest |
|---|---|---|
| Medical condition | Cancer **$39,664** | Obesity **$12,473** |
| Admission type | Emergency $24,228 | Urgent $22,683 |
| Age category | Senior $23,610 | Young $23,157 |
| Insurance provider | Cigna $24,174 | Blue Cross $22,718 |

Cancer costs about **3x** as much as obesity per admission. Differences by age, admission type, insurer and segment are small (within about $1,600 of each other), so cost control efforts are better aimed at **condition-specific pathways**, especially cancer and diabetes ($30,014).

### 4. Resource planning: demand depends on the day of the month, not the season
![Admissions by day of month](images/admissions_by_day_of_month.png)

- **No emergency admissions on days 1-7 of any month** (0 of 3,587), while emergencies jump from day 8 and peak around day 15.
- Week 1 is the quietest week (1,519 admissions) vs. Week 2 (2,755), Week 3 (2,589) and Week 4 (3,137, but this week covers 10 days: 22nd to 31st). Per day, Weeks 2 and 3 are actually the busiest (about 394 and 370 admissions per day vs. about 314 in Week 4 and 217 in Week 1).
- **Emergency and urgent patients stay ~15.5 days; elective patients ~10 days**, so elective cases free beds about 5 days sooner.

![Length of stay](images/length_of_stay_by_admission_type.png)

![Admissions by month and year](images/admissions_by_month_and_year.png)

- **No seasonality:** monthly admissions are flat (778 - 883 per month).
- 2019-2022 each have around 2,000 admissions. 2018 and 2023 are partial years in the data.

## Recommendations

| # | Recommendation | Evidence |
|---|---|---|
| 1 | Schedule elective procedures in the **first week of the month**, when there are no emergency admissions | Emergency admissions on days 1-7 = 0 |
| 2 | Use spare Week 1 capacity for about **450 elective appointments** to relieve the busy later weeks | Week 1 vs. Week 4 total admissions |
| 3 | **Pre-order Penicillin in March**: April-June have the highest demand for it (about 564 units) | Highest medicine demand by month |
| 4 | Prioritise asthma and hypertension readiness (largest urgent and emergency volumes) and keep steady capacity for obesity and arthritis elective care | Admission type by condition |
| 5 | Focus cost-control work on cancer and diabetes, the two highest-cost conditions | Average bill by condition |

## Limitations (read before drawing conclusions)

- **Week 4 is longer** (days 22-31) than the other weeks, so its higher total is partly because it has more days. Per day, Weeks 2 and 3 are busier (about 394 and 370 vs. about 314), which means the mid-month peak is the real pressure point. The Excel recommendation to offload Week 4 should be read with this in mind.
- **Billing:** 24 records (0.24%) had missing or unreadable amounts and were set to 0. Effect on averages is negligible, but noted.
- **Hospital names:** 8,633 unique values across 10,000 rows, so hospital-level comparison was not possible.
- The medicine ranking counts prescriptions per month. Differences between medicines are small (for example, 193 Penicillin vs. 174 Ibuprofen in January), so treat it as a directional signal.
- Findings are descriptive, not causal. The dataset appears to be a public or synthetic healthcare dataset and should not be used for real clinical or financial decisions.

## Repository structure

```
.
├── README.md
├── LICENSE
├── .gitignore
├── excel/
│   └── US_Healthcare_Data_Project.xlsx      # full workbook: raw, cleaned, pivots, charts, recommendations
├── data/
│   ├── raw/healthcare_raw.csv               # original data (10,000 rows)
│   └── cleaned/healthcare_cleaned.csv       # cleaned data with engineered columns
├── docs/
│   ├── data_dictionary.md
│   └── cleaning_log.md
└── images/                                  # charts used in this README
```

## How to explore

1. Open `excel/US_Healthcare_Data_Project.xlsx` in Microsoft Excel. This workbook holds the full analysis. Sheets, in order: Cover, Raw Data, Data Dictionary, Cleaning Logs, Cleaned data, Sample Size, 1. Demographics, 2. Admission Type, 3. Cost Optimization, 4. Resource, Recommendations.
2. The CSV files in the `data/` folder are provided for reference. All analysis in this project was done in Excel.

## Author

**[Saurabh Kumar]** · [LinkedIn] (www.linkedin.com/in/saurabh-kumar-558807247) · [saurabhkumar7337329@gmail.com]
