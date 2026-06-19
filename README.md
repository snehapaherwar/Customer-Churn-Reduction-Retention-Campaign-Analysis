# Customer Churn Reduction & Retention Campaign Analysis

![Conversion Rate](visuals/conversion_rate_comparison.png)

## Overview

Customer retention is a critical driver of long-term business growth. Acquiring new customers is often significantly more expensive than retaining existing ones. This project focuses on identifying churn-prone customers using RFM (Recency, Frequency, Monetary) segmentation and evaluating the effectiveness of targeted retention campaigns through A/B testing.

The analysis measures campaign impact using customer conversion, reactivation, and revenue metrics to support data-driven retention strategies.

---

## Business Problem

The business observed:

- Declining customer engagement
- Reduced repeat purchase rates
- Increasing customer churn risk
- Potential revenue loss from inactive customers

To improve customer retention, a targeted campaign was launched for selected customer segments. The objective was to determine whether personalized offers could successfully reactivate customers and improve conversion rates.

---

## Project Objectives

- Identify high-value and churn-prone customers using RFM Analysis
- Segment customers based on purchasing behavior
- Evaluate retention campaign effectiveness through A/B testing
- Measure conversion uplift and business impact
- Recommend strategies to improve customer retention

---

## Dataset

The analysis was conducted on a dataset containing approximately **3,000 customers**.

### Key Features

| Feature | Description |
|----------|-------------|
| Customer ID | Unique customer identifier |
| Recency | Days since last purchase |
| Frequency | Number of purchases made |
| Monetary Value | Total customer spend |
| RFM Score | Combined customer value score |
| Customer Segment | Behavioral segment classification |
| Campaign Group | Control or Treatment |
| Conversion Status | Customer converted after campaign |
| Revenue | Post-campaign revenue generated |

---

## Methodology

### 1. Data Preparation

- Imported customer and campaign datasets
- Performed data cleaning and validation
- Standardized customer-level metrics
- Created analytical datasets for segmentation and campaign analysis

### 2. RFM Segmentation

Customers were scored using:

- **Recency** – How recently a customer made a purchase
- **Frequency** – How often a customer purchased
- **Monetary Value** – How much a customer spent

Based on RFM scores, customers were segmented into:

- Champions
- Loyal Customers
- Potential Loyalists
- Need Attention
- At-Risk Customers

### 3. Churn Identification

Customers with lower engagement levels and longer inactivity periods were identified as churn-prone and prioritized for retention campaigns.

### 4. A/B Testing Framework

Customers were assigned into:

#### Control Group
No retention offer was provided.

#### Treatment Group
Customers received a targeted retention offer.

Campaign performance was measured and compared across both groups.

### 5. Performance Measurement

The campaign was evaluated using:

- Conversion Rate
- Customer Reactivation Rate
- Revenue Impact
- Incremental Conversion Lift
- Retention Effectiveness

### 6. Statistical Analysis

Hypothesis testing was performed to validate whether the observed improvement in conversion rates was statistically significant.

---

## Key Findings

### Campaign Performance

| Metric | Control Group | Treatment Group |
|----------|----------|----------|
| Customers | 906 | 2,094 |
| Conversions | 100 | 494 |
| Conversion Rate | 11.0% | 23.6% |

### Conversion Lift

The treatment group achieved a conversion rate of **23.6%**, compared to **11.0%** in the control group.

**Incremental Conversion Lift = 114.5%**

This indicates that customers exposed to the retention campaign were more than twice as likely to convert compared to customers who did not receive an offer.

---

## Visualizations

### Customer Segmentation (RFM Analysis)

![RFM Segments](visuals/rfm_segments.png)

The RFM analysis identifies high-value customers, loyal customers, and churn-prone segments, enabling more effective targeting and retention strategies.

---

### Conversion Rate Comparison

![Conversion Rate](visuals/conversion_rate_comparison.png)

The treatment group achieved significantly higher conversion rates compared to the control group, demonstrating the effectiveness of targeted retention campaigns.

---

### Revenue Impact Analysis

![Revenue Impact](visuals/revenue_impact.png)

Revenue analysis highlights the financial impact of customer retention initiatives and supports campaign ROI evaluation.

---

## Business Impact

- Increased customer conversion rate by **114.5%**
- Improved customer reactivation among churn-prone segments
- Identified high-value customer groups for targeted retention efforts
- Enabled data-driven decision-making through controlled experimentation
- Demonstrated measurable campaign effectiveness and business value

---

## SQL Concepts Demonstrated

- Common Table Expressions (CTEs)
- Window Functions
- Aggregations
- CASE Statements
- Customer Segmentation
- Cohort Analysis
- Conversion Funnel Analysis
- Customer-Level Metrics

---

## Python Concepts Demonstrated

- Data Cleaning and Transformation
- Exploratory Data Analysis (EDA)
- RFM Segmentation
- A/B Testing
- Statistical Analysis
- Data Visualization
- Business Performance Reporting
- KPI Analysis

---

## Recommendations

- Continue targeted retention campaigns for churn-prone customers.
- Prioritize high-value customer segments identified through RFM analysis.
- Personalize offers based on customer purchase behavior.
- Implement ongoing A/B testing to optimize campaign performance.
- Develop predictive churn models to proactively identify at-risk customers.

---

## Technologies Used

- SQL
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Jupyter Notebook
- GitHub

---

## Conclusion

This project demonstrates how customer segmentation and controlled experimentation can be leveraged to improve customer retention. By identifying churn-prone customers and evaluating campaign effectiveness through A/B testing, businesses can make data-driven decisions that improve engagement, increase conversions, and maximize revenue.
