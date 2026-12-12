# Data Dictionary

Columns in `data/cleaned/healthcare_cleaned.csv` (10,000 rows, 22 columns).

## Original columns

| Column | Type | Description | Example |
|---|---|---|---|
| Name | Text | Patient's name | Chad Byrd |
| Age | Whole number | Patient's age (18-85) | 61 |
| Gender | Text | Male or Female | Male |
| Blood_Type | Text | Patient's blood type | B- |
| Medical_Condition | Text | Patient's medical condition | Obesity |
| Date_of_Admission | Date | Admission date | 2019-01-09 |
| Doctor | Text | Doctor's name | Paul Baker |
| Hospital | Text | Hospital name | Walton LLC |
| Insurance_Provider | Text | Patient's insurance company | Medicare |
| Billing_Amount | Whole number | Treatment cost (USD) | 18437 |
| Room_Number | Whole number | Patient's room number | 292 |
| Admission_Type | Text | Emergency, Urgent or Elective | Emergency |
| Discharge_Date | Date | Discharge date | 2019-02-08 |
| Medication | Text | Medicine prescribed | Lipitor |
| Test_Results | Text | Normal, Abnormal or Inconclusive | Normal |

## Columns created during analysis

| Column | Logic | Example |
|---|---|---|
| Age_category | Under 35 Young (18-34), 35-59 Middle, 60+ Senior | Senior |
| Segment | Age_category and Gender joined | Senior-Male |
| Week | Adm_Day 1-7 = Week 1, 8-14 = Week 2, 15-21 = Week 3, 22+ = Week 4 | Week 2 |
| Length_of_Stay | Discharge_Date minus Date_of_Admission, in days | 7 |
| Adm_Day | Day of month extracted from Date_of_Admission | 17 |
| Adm_Month | Month name extracted from Date_of_Admission | November |
| Adm_year | Year extracted from Date_of_Admission | 2022 |
