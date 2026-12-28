# E-Commerce Sales & Order Performance Analysis

**Data Cleaning | Exploratory Data Analysis | Business Performance | Excel Dashboard | Data Quality Investigation**

## Project Overview

This project examines e-commerce order performance, customer purchasing behavior, and potential revenue losses using a transactional dataset containing 100 order records.

Rather than focusing solely on sales figures and dashboard visuals, the project investigates the reliability of the underlying data, identifies inconsistencies and unusual transactions, evaluates order outcomes, and translates the findings into actionable business insights.

The analysis was designed to answer an important business question:

**How well is the business converting customer orders into successful deliveries, and what operational factors may be contributing to lost revenue?**

The project covers the complete analytical workflow, from raw data inspection and cleaning to anomaly investigation, business analysis, and interactive dashboard development.

## Business Objectives

The primary objectives of this analysis were to:

- Evaluate overall order performance and fulfilment outcomes.
- Understand the financial impact of returned, cancelled, and unsuccessful orders.
- Identify products and categories experiencing high return rates.
- Investigate payment methods associated with cancellations and delivery challenges.
- Detect unusual transactions, inconsistent records, and potential data entry errors.
- Establish a transparent approach to correcting, flagging, or retaining questionable data.
- Build an interactive dashboard that communicates business performance clearly.
- Develop recommendations based on observed patterns rather than assumptions.

## Dataset Description

The dataset contains transactional e-commerce order records with the following fields:

| Column | Description |
|---|---|
| ID | Unique record identifier |
| Customer_Name | Name of the customer |
| Order_ID | Transaction or order reference |
| Order_Date | Date the order was placed |
| Product | Product purchased |
| Category | Product category |
| Quantity | Number of units ordered |
| Price | Unit price |
| Payment_Method | Payment method used |
| Status | Order fulfilment outcome |
| Total | Recorded order value |

The dataset contains a mixture of categorical, numerical, and date-based variables, making it suitable for operational and commercial performance analysis.

## Tools & Technologies

- **Microsoft Excel** — Data analysis, calculations, PivotTables, and dashboard development.
- **Power Query** — Data transformation, cleaning, standardisation, and repeatable preparation workflows.
- **Excel Charts & Interactive Controls** — Performance visualisation and dashboard filtering.

## Analytical Workflow

### 1. Data Understanding and Initial Profiling

The raw dataset was examined to understand its structure, identify inconsistencies, and assess whether the records were suitable for analysis.

The initial investigation covered:

- Missing and incomplete values.
- Duplicate records and order references.
- Inconsistent date formats.
- Incorrect or suspicious numerical values.
- Product and category inconsistencies.
- Unusual order quantities and prices.
- Inconsistencies between recorded order values and transaction details.
- Variations in order status and payment method.

The objective was to establish data reliability before drawing business conclusions.

### 2. Data Cleaning and Transformation

Power Query was used to structure and standardise the dataset while maintaining a clear distinction between original records and transformed data.

The cleaning process included:

- Standardising column formats and data types.
- Cleaning and validating date fields.
- Investigating missing values.
- Checking product and category consistency.
- Reviewing duplicate records.
- Identifying unusual prices, quantities, and order values.
- Creating a structured approach to documenting cleaning decisions.
- Maintaining traceability between original and cleaned data.

The final cleaned dataset contains **100 records and 12 columns**, including an `Imputed_Fields` column used to document fields that required imputation.

One missing `Order_Date` remains documented rather than being filled with an unsupported assumption.

### 3. Anomaly Detection and Data Quality Investigation

A key part of this project involved investigating unusual values instead of automatically replacing them.

Examples of issues investigated included:

- A Blender transaction recorded at 10,000, which was retained as an original value and flagged for review rather than automatically replaced with an average.
- A separate Blender value of 1,000, investigated as a potential entry error in the context of other product prices.
- Unusually wide price variation among Jeans records, where the limited number of observations did not provide a reliable basis for estimating a replacement value.
- Missing and inconsistent order dates.
- Records requiring additional scrutiny before being used in financial analysis.

This approach recognises that unusual values are not necessarily incorrect.

**The objective was to distinguish genuine business transactions from probable data quality issues without introducing artificial values into the dataset.**

### 4. Order Performance and Business Analysis

The cleaned data was used to investigate the following performance areas:

**Order Fulfilment**
- Delivered orders.
- Returned orders.
- Cancelled orders.
- Overall order success and failure patterns.

**Revenue and Financial Performance**
- Recorded order value.
- Value associated with unsuccessful orders.
- Potential financial exposure from returns and cancellations.
- Comparison of order outcomes against recorded transaction values.

**Product and Category Performance**
- Return patterns across product categories.
- Product-level anomalies.
- Categories contributing to unsuccessful orders.
- Differences in performance across product groups.

**Payment Method Analysis**
- Order outcomes by payment method.
- Cancellation patterns.
- Delivery performance associated with different payment methods.

**Time-Based Analysis**
- Monthly order performance.
- Changes in order outcomes over time.
- Periods requiring further operational investigation.

### 5. Statistical Investigation

The project also explored whether observed order outcomes were associated with product category, payment method, product, or month.

Statistical testing was used as an additional layer of investigation rather than relying exclusively on visual patterns.

After correcting the permutation-testing approach, the observed p-values ranged approximately from 0.55 to 0.83 across the tested groupings.

These results did not provide sufficient evidence of statistically significant associations in the tested data.

Given the small dataset, the findings are treated as exploratory rather than definitive.

## Key Findings

The analysis identified several operational and commercial patterns.

| Metric | Finding |
|---|---:|
| Total order records | 100 |
| Delivered orders | 11 |
| Returned orders | 27 |
| Cancelled orders | 15 |
| Unsuccessful orders | 42% |
| Share of order value associated with unsuccessful orders | 47% |
| Books return rate | 43.5% |
| Cash on Delivery cancellation rate | 21.2% |
| Cash on Delivery orders delivered | 1 out of 33 |

### Business Interpretation

**1. Order performance presents a significant operational concern**

Only 11 orders were recorded as delivered, while returns and cancellations accounted for a substantial portion of the dataset.

This raises questions about the effectiveness of the order fulfilment process and the business's ability to convert recorded orders into completed sales.

**2. Financial exposure exceeds the proportion of unsuccessful orders**

Unsuccessful orders represented approximately 42% of the records but 47% of the recorded order value.

This suggests that the unsuccessful orders carried a disproportionately large financial impact.

However, recorded order value should not automatically be interpreted as realised revenue or actual financial loss without additional information about payment collection, refunds, delivery costs, and accounting treatment.

**3. Books showed a high return rate**

The Books category recorded a return rate of approximately 43.5%.

This warrants further investigation into product expectations, customer satisfaction, fulfilment quality, and possible product-specific issues.

**4. Cash on Delivery showed a concerning fulfilment pattern**

Cash on Delivery recorded a cancellation rate of approximately 21.2%, while only one out of 33 orders was delivered.

This may indicate operational challenges associated with the payment method, but further investigation would be required before attributing the outcome to payment behaviour alone.

**5. Data quality directly affects business conclusions**

The investigation demonstrated that unusual transaction values, missing dates, and incomplete records can materially influence performance metrics.

Data cleaning is therefore not simply a technical preparation task; it is a critical part of ensuring that business decisions are based on reliable evidence.

## Interactive Dashboard

An interactive Excel dashboard was developed to present the results in a clear and accessible format.

The dashboard was designed around a one-page layout, prioritising business performance and ease of interpretation over visual complexity.

### Dashboard Features

- Total Orders.
- Delivered Orders.
- Returned Orders.
- Cancelled Orders.
- Order Value.
- Net Revenue.
- Order performance by category.
- Order performance by payment method.
- Order status distribution.
- Monthly order trends.
- Interactive filters for Category, Payment Method, Status, and Month/Date.
- Controls to include or exclude the flagged ID 117 record.
- Controls to include or exclude estimated records where applicable.

The dashboard distinguishes between order value and net revenue to avoid treating recorded order amounts as equivalent to realised business revenue.

### Design Approach

The dashboard uses a consistent, business-focused colour palette:

- `#06141B` — Primary dark background.
- `#253745` — Secondary visual elements.
- `#9BA8AB` — Neutral information and supporting elements.
- Red — Reserved for lost, returned, or cancelled orders.

The design prioritises readability, minimal clutter, and quick interpretation of key business metrics.

## Project Deliverables

- Raw transactional dataset.
- Cleaned dataset.
- Data cleaning and transformation workflow.
- Data quality and anomaly investigation documentation.
- Analytical findings and business performance report.
- Interactive Excel dashboard.
- GitHub project documentation.

## Limitations

This analysis has several limitations:

- The dataset contains only 100 order records.
- Some unusual values could not be confidently classified as errors.
- The dataset does not provide sufficient information to establish the actual cost of returns, cancellations, or failed deliveries.
- Recorded order value does not necessarily equal collected revenue.
- The observed statistical relationships should not be interpreted as causal.
- Further investigation using a larger dataset and additional operational variables would improve the reliability of the conclusions.

## Recommendations

Based on the observed patterns, further business investigation should focus on:

- Reviewing the order fulfilment process and reasons for unsuccessful deliveries.
- Investigating the high return rate in the Books category.
- Examining the operational performance of Cash on Delivery orders.
- Establishing stronger controls for transaction entry and product pricing.
- Tracking actual revenue collected, refunds, delivery costs, and return costs.
- Monitoring order performance over a longer period.
- Improving the availability of customer and fulfilment data to support deeper analysis.

## What This Project Demonstrates

This project demonstrates practical data analytics skills beyond dashboard creation, including:

- Data profiling and quality assessment.
- Data cleaning and transformation using Power Query.
- Anomaly detection and evidence-based investigation.
- Responsible handling of missing and questionable values.
- Exploratory data analysis.
- Business performance and operational analysis.
- Revenue exposure assessment.
- Statistical investigation and interpretation.
- Interactive dashboard design.
- Business communication and insight development.

The project reflects an analytical approach that prioritises **data reliability, business understanding, and evidence-based decision-making over visualisation alone.**

---

## Project Status

Completed: Data cleaning, anomaly investigation, exploratory analysis, reporting, and dashboard development.

## Author

**Data Analyst | Economics Graduate | Accounting & Finance Background**

Interested in using data to investigate business problems, understand performance, identify operational inefficiencies, and support better decision-making.
