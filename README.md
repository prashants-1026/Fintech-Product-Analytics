# Fintech Product Analytics
### Data Investigation & Quality Assessment | User Journey, Investment Behaviour, Campaigns & Experiments

**Author:** Prashant Warad  
**Project Type:** Independent Portfolio Project  
**Domain:** Fintech | Product Analytics | Business Analytics

---

## 1. Project Overview

This project analyses a simulated fintech platform using five related datasets: Users, Events, Investments, Experiment Assignments and Campaign Performance.

The objective is to understand how users interact with the platform—from visiting and registering to completing KYC and making investments—while examining investment behaviour, campaign efficiency, experiment assignments and data quality.

The project focuses on identifying meaningful patterns, validating data reliability and translating analytical observations into business insights.

## 2. Business Objectives

- Understand the user journey from platform visits to registrations, KYC completion and investments.
- Analyse investment activity across time, amounts and product types.
- Evaluate campaign efficiency using cost per registration.
- Examine experiment assignment data and its readiness for performance analysis.
- Identify missing values, duplicates, anomalies and inconsistencies across datasets.

## 3. Datasets Used

| Dataset | Purpose |
|---|---|
| Users | User profiles and registration information |
| Events | Platform interactions and user journey |
| Investments | Investment transactions and behaviour |
| Experiment Assignments | Experiment and variant allocation |
| Campaign Performance | Campaign spending and registration performance |

## 4. Tools & Libraries

- **Python** – Data analysis
- **Jupyter Notebook** – Interactive development environment
- **Pandas** – Data cleaning, manipulation and analysis
- **NumPy** – Numerical operations
- **Microsoft Excel** – Initial dataset inspection

## 5. Analytical Approach

1. **Data Loading & Inspection:** Examined dataset structures, columns, data types and records.
2. **Data Quality Assessment:** Checked missing values, duplicates, invalid entries and unusual numerical values.
3. **Data Validation:** Examined identifiers, timestamps and relationships across datasets.
4. **Exploratory Analysis:** Investigated user activity, investment behaviour, campaign performance and experiment assignments.
5. **Business Interpretation:** Translated findings into observations and recommendations.

## 6. Key Findings

**Investment Data**
- Examined 1,136 investment records.
- Identified 3 negative investment amounts and 2 unusually large values of ₹99,999,999.
- Found 1 missing investment status.

**Campaign Performance**
- April recorded the lowest observed cost per registration: ₹782.97.
- January recorded the highest observed cost per registration: ₹961.73.
- July campaign spending information was missing.

**Monthly Investor Activity**

| Month | Unique Investors |
|---|---:|
| January | 109 |
| February | 137 |
| March | 136 |
| April | 132 |
| May | 127 |
| June | 132 |
| July | 50 |

The sum of monthly distinct counts is 823 month-level investor observations, not necessarily 823 unique individuals across the entire period.

**Experiment Assignments**
- Examined 8,000 records across 4 columns.
- All four columns contained 8,000 non-null values.
- Further validation of duplicate assignments and variant distribution is required.

## 7. Business Insights

- Campaign performance should be evaluated beyond registrations by connecting acquisition data with KYC completion and investment outcomes.
- Investment anomalies should be validated before calculating financial summaries.
- Cohort-based analysis provides a more reliable measure of registration-to-investment conversion than comparing monthly totals.
- Experiment effectiveness requires valid assignment, outcome attribution and appropriate performance measurement.

## 8. Project Limitations & Next Steps

- Validate unusual and negative investment amounts.
- Investigate the missing investment status.
- Obtain the missing July campaign spending information.
- Complete the end-to-end user funnel and cohort-based conversion analysis.
- Validate experiment allocation and outcome data before measuring experiment lift.

## 9. Conclusion

This project demonstrates how data investigation, exploratory analysis and business interpretation can be applied to a simulated fintech platform.

The analysis highlights the importance of data quality, customer journey tracking, investment behaviour and campaign efficiency in making informed product and business decisions.

**Author:** Prashant S Warad 

**Prepared by: Prashant Warad**  
*Fintech Product Analytics | Independent Portfolio Project*
