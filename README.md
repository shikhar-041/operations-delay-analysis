# Operations Delay Analysis – Media

## Project Overview

This project focuses on analyzing operational delays in a regional Gujarati news portal using Python and Exploratory Data Analysis (EDA).

The objective is to understand delay patterns across different regions, content categories, priorities, and time periods, and identify potential areas for operational improvement.

**Note:** This project uses a synthetically generated dataset of 10,000 records for learning and analytical purposes. It does not contain actual client or company operational data.

## Objectives

- Generate and analyze a dataset containing 10,000 records.
- Perform data cleaning and preprocessing using Pandas.
- Analyze delays across different regions and content types.
- Identify patterns based on submission day, hour, and month.
- Visualize key findings using charts.
- Explore possible operational bottlenecks and improvement opportunities.

## Tools & Technologies

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Microsoft Excel

## Dataset Description

The dataset contains 10,000 simulated news-content requests with information such as:

- Request ID
- Region
- Content Type
- Priority
- Submission Timestamp
- Assignment Timestamp
- Editing Start Timestamp
- Approval Timestamp
- Publication Timestamp
- Delay Hours
- Delay Status

Additional time-based and operational-stage features were created during data preprocessing.

## Data Cleaning

The following data-cleaning steps were performed:

- Checked and handled missing values.
- Removed duplicate records.
- Checked duplicate Request IDs.
- Validated timestamp sequences.
- Checked for negative delay values.
- Created additional time-based and stage-duration columns.

## Key Findings

- Total requests analyzed: 10,000
- Delayed requests: 5,676
- On-time requests: 4,324
- Overall delayed-request percentage: 56.76%
- Average delay: 12.57 hours
- Maximum delay: 22.38 hours

The analysis also examined regional performance, content categories, request priorities, and time-based delay patterns.

## Project Structure

```text
Operations_Delay_Analysis/
│
├── dataset/
│   ├── operations_delay_raw.csv
│   ├── operations_delay_cleaned.csv
│   ├── overall_summary.csv
│   ├── regional_summary.csv
│   ├── content_summary.csv
│   └── priority_summary.csv
│
├── reports/
│   ├── charts/
│   ├── Operations_Delay_Analysis.xlsx
│   ├── Operations_Delay_Analysis_Report.pdf
│   └── EDA_Summary.md
│
└── Operations_Delay_Analysis.ipynb
```

## Visualizations

The project includes visual analysis of:

- Requests by region
- Average delay by region
- Delayed vs. on-time requests
- Average delay by priority
- Average delay by content type
- Average delay by submission hour
- Average delay by submission day
- Monthly request distribution

## Conclusion

This project demonstrates a complete beginner-level data analytics workflow, including synthetic dataset generation, data cleaning, exploratory data analysis, visualization, and reporting.

The findings are exploratory and based on simulated data. They should not be interpreted as verified operational findings from a real news organization.

## Author

**Shikhar Mehta**

B.Tech – Computer Science and Engineering  
Parul University

**Project Domain:** Data Analytics  
**Status:** Completed
