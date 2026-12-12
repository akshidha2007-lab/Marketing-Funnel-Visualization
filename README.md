# 📊 Amazon Retail Marketing Funnel Analysis using Tableau

## 📌 Project Overview

This project focuses on analyzing the customer journey in an Amazon retail marketing funnel using Python and Tableau.

The main objective is to understand how customers move from seeing an advertisement to making a purchase, identify customer drop-off points, and evaluate marketing campaign performance.

Two interactive Tableau dashboards were developed to visualize marketing performance and provide data-driven business recommendations.

## 🎯 Business Problem

Marketing teams need to understand how effectively their campaigns convert potential customers into actual customers.

This project addresses the following problems:

- Identifying where the highest customer drop-off occurs.
- Understanding customer conversion performance.
- Comparing marketing campaigns and channels.
- Analyzing regional performance.
- Evaluating advertising costs and returns.

## 🎯 Project Objectives

1. Analyze the complete marketing funnel.
2. Identify the stages with the highest customer drop-offs.
3. Compare campaign and channel performance.
4. Analyze monthly and regional conversion trends.
5. Calculate important marketing KPIs.
6. Develop interactive Tableau dashboards.
7. Provide data-driven business recommendations.

## 📁 Dataset Description

The dataset contains:

- Total Records: 4,382
- Original Fields: 16
- Date Range: January 2024 – December 2025
- Campaigns: 6
- Marketing Channels: 6
- Regions: 4, plus Unknown records.

### Important Fields

- Record_ID
- Campaign
- Channel
- Region
- Date
- Ad_Impressions
- Ad_Clicks
- Website_Visits
- Leads_Generated
- Conversions
- Ad_Spend_INR
- Revenue_INR

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Data preparation |
| Python (Pandas) | Data cleaning and preprocessing |
| Tableau | Data visualization and dashboard development |

## 🧹 Data Cleaning & Preparation

The following steps were performed:

1. Combined the required marketing data.
2. Checked missing values and duplicate records.
3. Replaced missing campaign, channel and region labels with 'Unknown'.
4. Created Month_Start and Quarter fields.
5. Prepared Funnel_Long data for funnel visualization.
6. Created calculated fields for CTR, Conversion Rate, Drop-off, CPA and ROAS.

### Data Quality Checks

- Missing Values: 0
- Duplicate Record_IDs: 0
- Unknown categories retained to preserve data totals.

## 📈 Tableau Dashboards

### Dashboard 1: Amazon Retail Marketing Funnel Performance Analysis

Visualizations include:

- Total Impressions, Clicks, Visits, Leads and Conversions.
- Campaign Comparison.
- Monthly Conversion Trend.
- Regional Comparison.
- Channel Conversion Heatmap.
- Final Marketing Funnel.

Interactive Filters:
- Campaign
- Region
- Channel
- Date

### Dashboard 2: Marketing Performance Analysis & Optimization

Visualizations include:

- Conversion Rate KPI.
- Cost Per Acquisition (CPA).
- Return on Ad Spend (ROAS).
- Drop-off by Stage.
- CPA by Channel.
- Stage Conversion Rate.
- Campaign Conversion Heatmap.
- Budget vs Results.

Interactive Filters:
- Date
- Campaign
- Channel
- Region

## 📌 Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Impressions | 44.80M |
| Total Clicks | 3.01M |
| Total Website Visits | 2.26M |
| Total Leads | 566.81K |
| Total Conversions | 143.82K |
| Conversion Rate | 0.32% |
| CPA | ₹231.79 |
| ROAS | 11.17X |

## 💡 Key Business Insights

1. **Highest Drop-off:** 93.28% of customers were lost at the initial ad-click stage.

2. **Website to Lead:** Approximately 25% of website visits resulted in leads.

3. **Lead to Conversion:** Approximately 25.4% of leads resulted in conversions.

4. **Channel Performance:** Conversion rates across channels were relatively similar, ranging from 0.29% to 0.33%.

5. **Campaign Performance:** Email Nurture recorded the highest conversions among named campaigns, with 27,102 conversions.

6. **Regional Performance:** West recorded the highest conversions among named regions, with 38,115.

7. **Monthly Trend:** Total conversions in 2025 were approximately 4.6% lower than in 2024.

## 🏢 Business Recommendations

- Improve advertisement targeting and design.
- Optimize landing pages and sign-up forms.
- Strengthen lead follow-up strategies.
- Evaluate campaigns using CPA and ROAS.
- Review regional marketing performance.
- Monitor monthly conversion trends.

## 📝 Conclusion

This project demonstrates how data analytics can help understand customer behaviour and evaluate marketing performance.

By using Python for data preprocessing and Tableau for interactive visualization, the project identifies important customer drop-off points and highlights opportunities to improve marketing effectiveness.

The dashboards provide useful insights to support better marketing decisions.

## 📂 Project Structure

```text
Amazon-Retail-Marketing-Funnel-Analysis/
│
├── Dashboard_Screenshots/
│   ├── Dashboard_1.png
│   └── Dashboard_2.png
│
├── Dataset/
│
├── Python_Code/
│
├── Tableau_Workbook/
│
└── README.md
```

## 🚀 How to Explore the Project

1. Clone or download this repository.
2. Open the Tableau workbook using Tableau Desktop.
3. Connect the dataset if required.
4. Explore both dashboards.
5. Use interactive filters to analyze different campaigns, channels, regions and dates.


**Project Category:** Data Analytics  
**Focus Area:** Marketing Analytics  
**Tools:** Excel | Python | Tableau
