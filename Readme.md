# Healthcare Dashboard (Power BI)

## Project Overview
This Power BI project analyzes healthcare and hospital admission records (~55,500 records across patient and hospital tables) to track patient demographics, billing amounts, length of stay, admission trends over time, and medical conditions across hospitals.

## Key Metrics (KPIs)
- **Total Patients:** 55.5K
- **Total Billing Amount:** $1.42bn
- **Average Length of Stay (LOS):** 15.51 days
- **Most Common Condition:** Hypertension

## Data Model & Tables
- **Fact_HSP:** Hospital admission and billing records (Admission Date, Discharge Date, Doctor, Hospital, Billing Amount, Room Number)
- **Dim_Patient:** Patient demographics and medical details (Patient ID, Age, Gender, Blood Type, Medical Condition, Insurance Provider, Admission Type, Age Bands)
- **Dim_Hospital:** Hospital reference data
- **Medication:** Medication details
- **DATE:** Calendar/date table for time intelligence (Year, Month, Quarter)
- **Dax Measures & Parameters:** Custom DAX calculations and report parameters

## Dashboard Highlights
- **Patients by Gender:** Breakdown of patient distribution across categories.
- **Admitted Patients by Year:** Yearly/period trend of admissions with filter options.
- **Patients by Hospital & Conditions:** Comparison of patient volume across hospitals alongside condition counts (such as Hypertension, Diabetes, Obesity, Cancer, Arthritis, and Asthma).

## Tools & Technologies
- **Power BI Desktop** (`Power_BI_Healthcare.pbix`)
- **DAX** (measures, calculated columns/tables, and parameters)
- **Power Query / Data Modeling**

## How to View
1. Clone or download this repository.
2. Open `Power_BI_Healthcare.pbix` in **Power BI Desktop**.