# Customer Churn Reduction & Retention Campaign Analysis

## 📌 Project Overview

Customer retention is a key driver of long-term business growth. This project focuses on identifying churn-prone customers using RFM (Recency, Frequency, Monetary) segmentation and evaluating the effectiveness of targeted retention campaigns through A/B testing.

The objective was to identify at-risk customers, measure campaign performance, and provide data-driven recommendations to improve customer engagement and repeat purchases.

---

## 🎯 Business Problem

The business observed:

- Declining customer engagement
- Reduced repeat purchase rates
- Increasing customer churn risk
- Potential revenue loss from inactive customers

To address this challenge, a targeted retention campaign was launched to re-engage customers and improve conversion rates.

---

## 🎯 Objectives

- Identify churn-prone customers using behavioral analysis
- Segment customers using RFM methodology
- Evaluate campaign effectiveness through A/B testing
- Measure conversion uplift and customer reactivation
- Generate actionable retention recommendations

---

## 🛠️ Tools & Technologies

- SQL
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook
- GitHub

---

## 📊 Dataset Overview

The dataset contains approximately **3,000 customers** with customer behavior and campaign participation information.

### Key Features

| Feature | Description |
|----------|-------------|
| Customer ID | Unique customer identifier |
| Recency | Days since last purchase |
| Frequency | Total number of purchases |
| Monetary Value | Total customer spend |
| RFM Score | Combined customer value score |
| Customer Segment | Customer classification |
| Campaign Group | Control or Treatment |
| Conversion Status | Campaign response outcome |

---

## 🔍 Methodology

### 1. Data Preparation

- Cleaned and validated customer-level data
- Standardized metrics for analysis
- Created datasets for segmentation and campaign evaluation

### 2. RFM Segmentation

Customers were segmented using:

- **Recency** – How recently a customer purchased
- **Frequency** – How often a customer purchased
- **Monetary Value** – How much a customer spent

Segments included:

- Champions
- Loyal Customers
- Potential Loyalists
- Need Attention
- At-Risk Customers

### 3. Churn Identification

Customers with low engagement and extended inactivity periods were identified as churn-prone and prioritized for retention campaigns.

### 4. A/B Testing

Customers were divided into:

**Control Group**
- No promotional offer

**Treatment Group**
- Received a targeted retention offer

Campaign performance was compared across both groups.

---

## 📈 Results

### Campaign Performance

| Metric | Control Group | Treatment Group |
|----------|----------|----------|
| Customers | 906 | 2,094 |
| Conversions | 100 | 494 |
| Conversion Rate | 11.0% | 23.6% |

### Conversion Lift

| Metric | Value |
|----------|----------|
| Control Conversion Rate | 11.0% |
| Treatment Conversion Rate | 23.6% |
| Absolute Lift | 12.6 Percentage Points |
| Relative Lift | 114.5% |

---

## 💡 Key Insights

- Customers who received retention offers converted at more than twice the rate of the control group.
- The campaign significantly improved customer engagement and reactivation.
- RFM segmentation helped identify customers most likely to respond to retention efforts.
- Targeted campaigns proved more effective than generic outreach strategies.

---

## 🚀 Business Impact

- Increased conversion rate from **11.0% to 23.6%**
- Achieved **114.5% conversion uplift**
- Improved customer reactivation among churn-prone segments
- Reduced potential revenue loss from inactive customers
- Enabled data-driven customer retention strategies

---

## ✅ Recommendations

- Continue targeted retention campaigns for churn-prone customers
- Prioritize high-value customer segments identified through RFM analysis
- Personalize offers based on customer behavior
- Expand A/B testing to optimize future campaigns
- Develop predictive churn monitoring models

---

## 🏁 Conclusion

This project demonstrates how customer segmentation and controlled experimentation can be leveraged to improve retention performance. By identifying churn-prone customers and evaluating campaign effectiveness through A/B testing, the business achieved a significant increase in customer conversion and established a scalable framework for future retention initiatives.
