# Healthcare Analytics Dashboard

## About the Project

I created this Power BI dashboard to understand patient admission patterns, hospital operations, and billing trends using a healthcare dataset.

The main idea behind this project was to transform raw healthcare data into an interactive dashboard where users can explore patient demographics, medical conditions, admission types, and financial performance in one place.

The dashboard is divided into two pages: Patient Analytics and Financial Analytics.

## Dataset

The dataset used in this project was obtained from Kaggle.
It contains 55,500 healthcare records and 15 columns.

**Dataset Source:** (https://www.kaggle.com/datasets/prasad22/healthcare-dataset)

## Tools Used

- **Power BI Desktop** – Dashboard development and visualization
- **Power Query** – Data cleaning and transformation
- **DAX** – KPI calculations and analytical measures
- **Microsoft Excel / CSV** – Dataset handling

## Dataset

The dataset was obtained from Kaggle and originally contains 55,500 records with 15 columns.

It includes information such as patient age, gender, medical condition, admission date, discharge date, insurance provider, billing amount, medication, and test results.

## Data Cleaning and Preparation

Before creating the dashboard, I cleaned and transformed the dataset using Power Query.

- Removed duplicate records.
- Corrected column data types.
- Standardized patient names.
- Created age groups for demographic analysis.
- Calculated the length of hospital stay using admission and discharge dates.
- Added a unique admission ID for each record.
- Identified negative billing amounts for further analysis.

I also created a separate Date Table and connected it to the Healthcare table to perform time-based analysis.

## Dashboard Overview

### Page 1 – Hospital & Patient Analytics

This page focuses on understanding patient demographics and hospital admission patterns.

**Key metrics:**

- Total Admissions
- Average Length of Stay
- Emergency Admissions
- Average Age

The dashboard shows monthly admission trends, admissions across medical conditions and age groups, gender distribution, admission types, and test results.

Users can filter the data by year, medical condition, and admission type.

### Page 2 – Financial Analytics

This page focuses on understanding healthcare billing patterns across different patient categories.

**Key metrics:**

- Total Billing
- Average Billing
- Negative Billing Records

The dashboard provides a breakdown of monthly billing trends, billing by insurance provider and medical condition, and average billing across admission types and age groups.

Users can filter the financial data by year, insurance provider, and medical condition.

## DAX Measures

Some of the main DAX measures used in this project are:

**Total Admissions**

    Total Admissions = COUNTROWS(Healthcare)

**Total Billing**

    Total Billing = SUM(Healthcare[Billing Amount])

**Average Billing**

    Average Billing = AVERAGE(Healthcare[Billing Amount])

**Average Length of Stay**

    Average Length of Stay = AVERAGE(Healthcare[Length of Stay])

These measures update dynamically based on the filters applied to the dashboard.

## What This Dashboard Helps Analyze

- Patient admission trends over time.
- Medical conditions associated with higher admission volumes.
- Distribution of patients across different age groups.
- Emergency, elective, and urgent admission patterns.
- Billing contributions across insurance providers.
- Differences in average billing across patient categories.
- Negative billing records that may require further investigation.

## Project Files

- **Dataset/** – Original healthcare dataset
- **Dashboard/** – Power BI dashboard (.pbix)
- **Screenshots/** – Dashboard previews
- **README.md** – Project documentation

## What I Learned

Through this project, I gained practical experience in cleaning and transforming raw data, creating table relationships, writing DAX measures, and building interactive Power BI dashboards.

I also learned how to organize multiple business metrics into separate dashboard pages and present information in a way that is easy to understand.

## Note

This project uses a synthetic healthcare dataset for learning and portfolio purposes. Billing amounts represent recorded charges rather than actual hospital revenue or treatment costs. Negative billing records were retained because their exact causes are unknown.