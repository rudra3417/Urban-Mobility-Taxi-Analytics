# Urban Mobility Analytics

## 1. Project Overview

Urban Mobility Analytics is a data analysis project based on NYC Yellow Taxi trip records. The project focuses on understanding taxi demand patterns, pickup locations, payment preferences, trip distances, trip durations and fare patterns.

The objective is to use SQL Server to clean and analyse real-world taxi data and Power BI to present meaningful insights through an interactive dashboard.

## 2. Business Problem

Taxi operators need to understand travel patterns and customer behaviour to make informed operational decisions.

This project explores the following questions:

- During which hours is taxi demand higher?
- Which pickup locations receive the most trips?
- Which payment methods are most commonly used?
- How are trip distances distributed?
- How does average fare vary across trip distances?
- How does trip duration vary across distance categories?

## 3. Dataset

- **Source:** New York City Taxi and Limousine Commission (NYC TLC)
- **Dataset:** Yellow Taxi Trip Records
- **Original Records:** 40,000
- **Cleaned Records:** 38,826

The dataset contains trip information such as pickup and drop-off timestamps, passenger count, trip distance, pickup and drop-off location IDs, payment type and fare details.

**Data Limitation:** The available sample is heavily concentrated on January 1, 2023. Therefore, the findings represent this sample and should not be generalised to year-round NYC taxi activity.

## 4. Tools and Technologies

- **SQL Server:** Data cleaning, validation and business analysis.
- **SQL Server Management Studio (SSMS):** Writing and executing SQL queries.
- **Power BI:** Dashboard development and data visualisation.
- **DAX:** Creating measures for key performance indicators.

## 5. Project Workflow

**Step 1: Data Preparation**
- Imported the original dataset into SQL Server.
- Created a separate working table for cleaning.

**Step 2: Data Cleaning**
- Identified and handled selected missing values.
- Checked for duplicate records.
- Investigated invalid trip details and unusual fare values.
- Checked trip distances and durations.
- Applied cleaning rules and retained unusual records when there was insufficient evidence to classify them as invalid.

**Step 3: Data Validation**
- Rechecked missing values in important analytical columns.
- Verified duplicate records and invalid trip details.
- Confirmed the final cleaned record count of 38,826.

**Step 4: SQL Analysis**
- Used SQL queries to answer business questions.
- Applied filtering, grouping, aggregate functions, CASE statements and date functions to analyse trip patterns.

**Step 5: Power BI Dashboard**
- Connected SQL Server to Power BI.
- Integrated the Taxi Zone Lookup dataset to display readable pickup location names.
- Created KPI cards, charts and interactive slicers.

## 6. Key SQL Analysis

The project covers the following business analyses:

1. Hourly taxi demand analysis.
2. Top pickup locations by trip volume.
3. Average fare by pickup location.
4. Average fare across distance groups.
5. Payment method distribution.
6. Total recorded fare amount by pickup hour.
7. Average trip duration by distance group.
8. Identification of trips with unusually high recorded fares.

## 7. Key Findings

- **Trip Distribution:** Short-distance trips (0–5 miles) accounted for approximately 77.2% of all trips.
- **Payment Preference:** Credit card payments accounted for approximately 75.4% of trips.
- **Hourly Demand:** The sample showed higher trip demand during late-night and early-morning hours.
- **Pickup Locations:** Trip volumes varied across pickup locations, with some zones recording higher demand.
- **Fare Patterns:** Average fare increased across higher trip-distance categories.

## 8. Power BI Dashboard

The interactive dashboard presents the analysis through four KPI cards and five visualizations.

**Key Performance Indicators:**
- Total Trips
- Average Fare
- Average Duration
- Total Fare

**Visualizations:**
- Hourly Trip Demand
- Payment Method Distribution
- Top 5 Pickup Locations
- Average Fare by Distance
- Trip Distribution by Distance Group

**Interactive Filters:**
- Payment Method
- Pickup Location ID

The dashboard allows users to explore trip patterns by applying different filters.

## 9. Business Recommendations

Based on the findings:

- **Trip Distribution:** Taxi operators can consider the high proportion of short-distance trips when reviewing service coverage and operations.
- **Payment Preferences:** Reliable electronic payment facilities should be maintained to support the large share of credit card transactions.
- **Pickup Locations:** Higher-demand pickup zones can be considered when reviewing service coverage and operational planning.

## 10. Project Structure

```text
Urban-Mobility-Analytics/
│
├── PowerBI/
│   ├── Dashboard Image
│   └── NYC Taxi Analytics.pbix
│
├── SQL/
│   └── Your_Actual_SQL_File.sql
│
└── README.md
```

## 11. Conclusion

This project demonstrates practical experience in SQL-based data cleaning, data validation, business analysis and Power BI dashboard development.

It helped me understand how to work with real-world datasets, investigate data quality issues, answer business questions using SQL and communicate analytical findings through interactive visualisations.
