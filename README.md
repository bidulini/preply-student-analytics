# Preply Student Analytics Dashboard

## Project Overview

![Preply Student Analytics Dashboard](dashboard-preview.png)

This project explores student data from an online tutoring business using **Microsoft Power BI**. The goal was to transform a raw student roster into an interactive dashboard that provides insights into student status, trial-to-paid conversion, cancellations, corporate students, and current lesson package utilization.

The project uses anonymized student records and focuses on practical business questions that can support better understanding of student engagement and business performance.

## Business Questions

The dashboard was designed to answer the following questions:

- How many students are included in the dataset?
- How many students are currently active, in trial, or cancelled?
- What proportion of students converted from trial to paid subscriptions?
- What share of the student base has cancelled?
- Do cancellation patterns differ between corporate and non-corporate students?
- How effectively are students using their current lesson packages?

## Tools and Technologies

- **Microsoft Power BI Desktop** – data modeling, DAX measures, and dashboard development
- **Power Query** – data cleaning, transformation, and calculated columns
- **DAX** – business calculations and KPI measures
- **CSV** – source data format

## Data Preparation

The dataset contains 80 anonymized student records.

The preparation process included:

- Assigning unique student IDs.
- Reviewing missing values and data quality.
- Converting lesson count fields to decimal number data types.
- Inspecting student status and corporate account distributions.
- Preserving missing values rather than treating them as zero.
- Creating a calculated column for current package utilization.
- Categorizing package utilization into Low, Moderate, and High groups.

Package utilization was calculated as:

**Lessons Completed ÷ Lessons Purchased**

Records without valid package information were excluded from utilization calculations.

## Key Metrics and DAX

The dashboard includes the following measures:

- **Total Students** – distinct count of student IDs.
- **Active Students** – students with Active status.
- **Trial Students** – students with Trial status.
- **Paid Students** – students with Active or Cancelled status.
- **Trial-to-Paid Conversion** – paid students divided by total students.
- **Cancelled Students** – students with Cancelled status.
- **Cancellation Share** – cancelled students divided by total students.
- **Average Package Utilization** – average utilization across records with available package data.

Example DAX measure:

```DAX
Trial-to-Paid Conversion =
DIVIDE([Paid Students], [Total Students])
```

The `CALCULATE` function was used to apply filters to measures, while `DIVIDE` was used for safe division.

## Dashboard Features

The interactive dashboard includes:

- KPI cards for key student metrics.
- Student status overview.
- Trial-to-paid conversion and cancellation indicators.
- Corporate vs. non-corporate comparisons.
- Current package utilization distribution.
- Average package utilization.
- A Corporate slicer for interactive filtering.

## Key Findings

Based on the available dataset:

- 80 student records were analyzed.
- 38 students had an Active or Cancelled status.
- The observed trial-to-paid conversion was 47.5%.
- 34 students had Cancelled status.
- The cancellation share of the full dataset was 42.5%.
- Corporate students showed a lower cancellation share than non-corporate students in this sample.
- Average package utilization was approximately 94.77% across records with available package data.

These figures describe the available dataset and should not be interpreted as complete business-wide or time-based performance indicators.

## Data Limitations

Several limitations affect the interpretation of the results:

- The available roster contained 80 records, not the full student population.
- Eight records had missing student status.
- Three records had missing corporate classification.
- Only 36 records contained sufficient information to calculate package utilization.
- Package renewal dates were unavailable, so low utilization cannot reliably be interpreted as dissatisfaction or churn risk.
- The dataset did not contain historical monthly records, so conventional monthly retention and churn rates could not be calculated.

These limitations were retained and documented rather than filled with assumptions.

## Skills Demonstrated

- Data cleaning and transformation with Power Query
- Data quality inspection
- Data modeling and calculated columns
- DAX measures and filter context
- KPI development
- Interactive dashboard design
- Business analysis and interpretation
- Communicating data limitations

## Project Objective

This project demonstrates the practical application of Power BI to a real-world business scenario, from raw data preparation to interactive reporting and business interpretation.
