# NexaTel Customer Churn Analytics Project

End-to-end analytics project on a telecom and digital-services dataset: data cleaning, exploratory analysis, churn KPIs, a 5-page Power BI dashboard, and a management report, built to answer why customers are leaving, how much revenue is affected, and what can be done about it.

![Python](https://img.shields.io/badge/Python-Pandas%20%7C%20Analysis-blue)
![Visualisation](https://img.shields.io/badge/Matplotlib-11557c)
![Power BI](https://img.shields.io/badge/Power%20BI-dashboard-F2C811)

https://github.com/user-attachments/assets/2556e3ca-d3d1-4dc1-99d9-b38a91f64fc8

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Objectives](#2-objectives)
3. [Business Questions](#3-business-questions)
4. [Dataset](#4-dataset)
5. [Tools and Technologies](#5-tools-and-technologies)
6. [Workflow and Methodology](#6-workflow-and-methodology)
7. [Data Cleaning and Preprocessing](#7-data-cleaning-and-preprocessing)
8. [Exploratory Data Analysis](#8-exploratory-data-analysis)
9. [Key Performance Indicators](#9-key-performance-indicators)
10. [Power BI Dashboard](#10-power-bi-dashboard)
11. [Key Findings](#11-key-findings)
12. [Business Recommendations](#12-business-recommendations)
13. [Repository Structure](#13-repository-structure)
14. [Viewing the Power BI Dashboard](#14-viewing-the-power-bi-dashboard)
15. [Limitations and Future Improvements](#15-limitations-and-future-improvements)
16. [Skills Demonstrated](#16-skills-demonstrated)
17. [Author](#17-author)

---

## 1. Project Overview

NexaTel Digital Services is an Indian telecom and digital-services operator in this simulated analytics project. It sells prepaid and postpaid mobile, 4G, 5G, fiber broadband, enterprise connectivity, IoT, smart home, and OTT bundle products.

**Business problem:** management needs to know who is leaving, why, how much revenue is affected, and where retention effort should go. This project takes raw data from 24 tables to a management-ready dashboard and report.

## 2. Objectives

- Assess data quality (missing values, duplicates, data types, outliers, referential integrity) before analysis.
- Explore churn patterns with 10 EDA charts.
- Calculate 10 business KPIs, plus a bonus cohort retention analysis.
- Build a 5-page Power BI dashboard.
- Turn findings into a management summary with risks, opportunities, and recommendations.

## 3. Business Questions

| # | Question |
|---|----------|
| 1 | Which plans and customer segments have the highest churn, and why? |
| 2 | Are unresolved or repeat complaints driving customers away? |
| 3 | Which customers are the most valuable, and which of them are most at risk? |
| 4 | Are there network-quality problem areas linked to higher churn? |
| 5 | Which states and circles are losing the most subscribers? |
| 6 | Do retention campaigns keep customers, or is spend being wasted? |

## 4. Dataset

24 CSV tables with 756,952 records in total.

| Area | Tables |
|------|--------|
| Customers and plans | `customers`, `subscriptions`, `plans`, `plan_history`, `contracts`, `devices` |
| Revenue | `billing`, `payments`, `recharges` |
| Usage and network | `usage_voice`, `usage_sms`, `usage_data`, `network_quality` |
| Service and experience | `support_tickets`, `complaints`, `customer_feedback` |
| Campaigns | `retention_campaigns`, `marketing_campaigns` |
| Operations and geography | `employees`, `stores`, `regions`, `cities`, `states` |
| Data quality | `data_quality_issue_log` |

> The raw CSV files are not included in this repository.

## 5. Tools and Technologies

| Area | Tools |
|------|-------|
| Data cleaning, EDA, and KPIs | Python: Pandas, Matplotlib |
| Dashboard | Power BI Desktop |
| Version control | GitHub |

## 6. Workflow and Methodology

| Phase | Deliverable | Focus |
|-------|-------------|-------|
| 1 | Data loading, cleaning and quality report | Missing values, duplicates, data types, outliers, referential integrity |
| 2 | EDA with 10 charts | Churn by billing cycle, tenure, complaints, segment, state, network quality, campaigns |
| 3 | KPI calculations | 10 KPIs with formulas and targets, plus cohort retention |
| 4 | Dashboard and management report | 5-page Power BI dashboard and summary for the Chief Customer Officer |

## 7. Data Cleaning and Preprocessing

Report: [Phase 1 Data Quality Report](reports/NexaTel_Phase1_Data_Quality_Report_Bindiya_Anand.pdf)

**Treatments applied**

- Loaded all 24 files without errors.
- Removed duplicate keys, keeping the first row: 76 customers, 344 invoices, 276 payments.
- Converted text dates to datetime, including 383 `acquisition_date` values in a different format.
- Set 23 impossible ages to blank.
- Fixed city name capitalisation using the cities table.
- Flagged, but did not delete, invalid PIN codes, invalid phone numbers, billing issues, broken invoice links, and data usage outliers.

**Checks and outcomes**

| Check | Outcome |
|-------|---------|
| Foreign-key checks | 33 of 34 passed; 184 payments point to a missing invoice |
| Negative `total_amount_inr` | 229 invoices |
| Future `billing_date` (after 21-10-2026) | 109 invoices |
| GST not equal to 18% of base amount | 1,150 invoices |
| `data_gb_used` outliers (above 96.35 GB) | 1,730 rows |
| Invalid PIN / phone / email | 191 / 228 / 286 customers |
| Missing income / email / address | 954 / 745 / 380 customers |
| Null `plan_id` / invalid subscription status | 41 / 102 subscriptions |
| Unresolved complaints | 7,348 of 16,584 (44.31%) |

Most counts match or come close to the official issue log. Impossible ages, future billing dates, and usage outliers differ and were not investigated further.

## 8. Exploratory Data Analysis

Report: [Phase 2 EDA Report](reports/NexaTel_Phase2_EDA_Report_Bindiya_Anand.pdf)

| # | Analysis | Observation |
|---|----------|-------------|
| 1 | Overall churn rate | 3,506 of 19,000 customers churned (18.5%) |
| 2 | Churn by billing cycle | Monthly plans 22.2%, Annual plans 7.9% |
| 3 | Churn by tenure band | Highest for 0-3 months (74.9%), lowest for 3 years and above (8.3%) |
| 4 | Churn by unresolved complaints | 15.1% with none, 48.3% with three or more |
| 5 | Churn by customer segment | Mass highest (26.7%), Enterprise lowest (11.9%) |
| 6 | Top 10 states by churned customers | Maharashtra (305), Uttar Pradesh (285), Tamil Nadu (280); counts, not rates |
| 7 | Data usage by city tier | Metro highest (33.5 GB per month), Tier-3 lowest (18.3 GB); top 1% outliers removed |
| 8 | Monthly charge distribution | Average Rs.881, median Rs.499 |
| 9 | Dropped-call rate vs churn | 14.9% churn in the Low group, 22.8% in the Very High group |
| 10 | Retention campaign outcomes | 82.4% of contacted customers retained; 86.8% for those who accepted |

<details>
<summary><b>EDA Visualizations</b></summary>

**Overall Churn Rate**

![Overall Churn Rate](images/eda/01_overall_churn_rate.png)

**Churn by Billing Cycle**

![Churn by Billing Cycle](images/eda/02_billing_cycle.png)

**Churn by Tenure Band**

![Churn by Tenure Band](images/eda/03_tenure_band.png)

**Churn by Unresolved Complaints**

![Churn by Unresolved Complaints](images/eda/04_unresolved_complaints.png)

**Churn by Customer Segment**

![Churn by Customer Segment](images/eda/05_customer_segment.png)

**Top States by Churned Customers**

![Top States by Churned Customers](images/eda/06_top_states_churn.png)

**Average Data Usage**

![Average Data Usage](images/eda/07_average_data_usage.png)

**ARPU Distribution**

![ARPU Distribution](images/eda/08_arpu_distribution.png)

**Network Quality vs Churn**

![Network Quality vs Churn](images/eda/09_network_quality_vs_churn.png)

**Retention Campaign Outcomes**

![Retention Campaign Outcomes](images/eda/10_retention_campaign.png)

</details>

## 9. Key Performance Indicators

Report: [Phase 3 KPI Report](reports/NexaTel_Phase3_KPI_Report_Bindiya_Anand.pdf)

Monthly KPIs are for March 2026, the latest month with churn data.

| # | KPI | Definition | Result | Target | Status |
|---|-----|------------|--------|--------|--------|
| 1 | Customer Churn Rate (monthly) | Customers lost ÷ customers at start | 1.26% | < 2.1% | Met |
| 2 | Customer Retention Rate (monthly) | (End - new) ÷ start | 98.74% | None | Informational |
| 3 | ARPU | MRR ÷ active subscribers | Rs.951.92 per month | None | Informational |
| 4 | Customer Lifetime Value | ARPU × gross margin × (1 ÷ churn rate) | Rs.30,169 | None | Informational |
| 5 | Revenue Lost to Churn | Sum of monthly charges of all churned customers | Rs.2,329,595 per month | None | Informational |
| 6 | Monthly Recurring Revenue (MRR) | Sum of active subscription charges | Rs.14,920,323 | None | Informational |
| 7 | First Contact Resolution | Resolved on first contact ÷ total tickets | 40.41% | > 78% | Not met |
| 8 | Avg Resolution Time | Mean resolution hours | 16.04 hours | < 24 hours | Met |
| 9 | Contract Renewal Rate | Renewed ÷ due for renewal | 65.77% | > 88% | Not met |
| 10 | Avg Customer Tenure (active) | Mean tenure of active customers | 87.1 months | None | Informational |

**Segment view**

| Segment | ARPU | Lifetime Value | Revenue lost per month |
|---------|-----:|---------------:|-----------------------:|
| Enterprise | Rs.4,033.11 | Rs.1,184,441 | Rs.355,634.50 |
| Premium | Rs.914.86 | Rs.193,868 | Rs.1,172,473.50 |
| Value | Rs.505.45 | Rs.74,889 | Rs.584,748.00 |
| Mass | Rs.354.52 | Rs.34,065 | Rs.216,738.50 |

**Bonus: cohort retention**

Customers are grouped by the month they joined.

| Measure | 3 months | 6 months | 12 months |
|---------|---------:|---------:|----------:|
| Average across all cohorts | 98.23% | 96.85% | 95.14% |

Newer cohorts are weaker: 3-month retention is 77.36% for December 2025 joiners, and 12-month retention is 68.14% for February 2025 joiners.

<details>
<summary><b>KPI Visualizations</b></summary>

**Monthly Churn Rate**

![Monthly Churn Rate](images/kpi/01_monthly_churn_rate.png)

**Customer Lifetime Value**

![Customer Lifetime Value](images/kpi/02_clv.png)

**Monthly Revenue Lost**

![Monthly Revenue Lost](images/kpi/03_monthly_revenue_lost.png)

**Cohort Retention**

![Cohort Retention](images/kpi/04_cohort_retention.png)

</details>

## 10. Power BI Dashboard

File: [Power BI Dashboard](power_bi_dashboard/NexaTel_Phase4_Dashboard_Bindiya_Anand.pbit)

| Page | Focus |
|------|-------|
| **1. Executive Overview** | Overall retention health |
| **2. Customer Segment Analysis** | Churn and value across customer groups |
| **3. Service and Support Performance** | Complaints, tickets, and resolution |
| **4. Network Quality and Regional Churn** | Call quality and location-wise churn |
| **5. Retention Campaigns and Revenue Impact** | Campaign results and revenue affected |

<details>
<summary><b>Dashboard screenshots</b></summary>

**Executive Overview**
![Executive Overview](images/dashboard/01_executive_overview.png)

**Customer Segment Analysis**
![Customer Segment Analysis](images/dashboard/02_customer_segment_analysis.png)

**Service and Support Performance**
![Service and Support Performance](images/dashboard/03_service_support_performance.png)

**Network Quality and Regional Churn**
![Network Quality and Regional Churn](images/dashboard/04_network_quality_regional_churn.png)

**Retention Campaigns and Revenue Impact**
![Retention Campaigns and Revenue Impact](images/dashboard/05_retention_campaigns_revenue_impact.png)

</details>

## 11. Key Findings

Report: [Phase 4 Management Report](reports/NexaTel_Phase4_Management_Report_Bindiya_Anand.pdf)

1. **Churn is within target but rising.** Monthly churn grew from 0.44% in April 2025 to 1.26% in March 2026. Customers lost per month grew from 68 to 198, and only 4 new customers joined in March 2026.
2. **Short-tenure and monthly-plan customers have higher churn.** Churn is 74.9% in the 0-3 month tenure band and 22.2% on monthly plans.
3. **Unresolved complaints are linked to higher churn.** Churn rises from 15.1% with no open complaints to 48.3% with three or more.
4. **Poor call quality is linked to higher churn.** Churn is 22.8% in the Very High dropped-call group against 14.9% in the Low group.
5. **Premium customers account for the most lost revenue.** Their share is about Rs.1.17 million of Rs.2.33 million per month.
6. **Support and renewals are well below target.** First contact resolution is 40.41% (target 78%) and contract renewal is 65.77% (target 88%).
7. **Active high-risk customers carry revenue worth protecting.** They account for Rs.510,272 of monthly revenue.

## 12. Business Recommendations

1. **Start a first-90-days programme.** Give new customers a welcome call and check-ins at 30 and 60 days.
2. **Move monthly customers to annual plans.** Offer a discount, starting with Mass and Value customers.
3. **Clear the complaint backlog.** Treat customers with two or more open complaints as urgent, and train staff to solve issues on first contact.
4. **Contact high-risk, high-value customers personally.** Start with Enterprise and Premium accounts.
5. **Improve network quality and renewals.** Focus on areas with high dropped calls and churn, send renewal reminders earlier, and check contracts still marked Active after their due date.
6. **Test retention offers.** Campaign results are close (81.0% to 85.3% retained), so test which offers make a real difference.

## 13. Repository Structure

```
NexaTel-Customer-Churn-Analytics/
├── README.md
├── images/
│   ├── dashboard/
│   │   ├── 01_executive_overview.png
│   │   ├── 02_customer_segment_analysis.png
│   │   ├── 03_service_support_performance.png
│   │   ├── 04_network_quality_regional_churn.png
│   │   └── 05_retention_campaigns_revenue_impact.png
│   ├── eda/
│   │   ├── 01_overall_churn_rate.png
│   │   ├── 02_billing_cycle.png
│   │   ├── 03_tenure_band.png
│   │   ├── 04_unresolved_complaints.png
│   │   ├── 05_customer_segment.png
│   │   ├── 06_top_states_churn.png
│   │   ├── 07_average_data_usage.png
│   │   ├── 08_arpu_distribution.png
│   │   ├── 09_network_quality_vs_churn.png
│   │   └── 10_retention_campaign.png
│   └── kpi/
│       ├── 01_monthly_churn_rate.png
│       ├── 02_clv.png
│       ├── 03_monthly_revenue_lost.png
│       └── 04_cohort_retention.png
├── notebooks/
│   ├── NexaTel_Phase1_DataCleaning_Bindiya_Anand.ipynb
│   ├── NexaTel_Phase2_EDA_Bindiya_Anand.ipynb
│   └── NexaTel_Phase3_KPI_Bindiya_Anand.ipynb
├── power_bi_dashboard/
│   └── NexaTel_Phase4_Dashboard_Bindiya_Anand.pbit
└── reports/
    ├── NexaTel_Phase1_Data_Quality_Report_Bindiya_Anand.pdf
    ├── NexaTel_Phase2_EDA_Report_Bindiya_Anand.pdf
    ├── NexaTel_Phase3_KPI_Report_Bindiya_Anand.pdf
    └── NexaTel_Phase4_Management_Report_Bindiya_Anand.pdf
```

## 14. Viewing the Power BI Dashboard

- **Quick view:** open the screenshots in [Section 10](#10-power-bi-dashboard) or in `images/dashboard/`.
- **Interactive view:** download the `.pbit` file from `power_bi_dashboard/` and open it in the free [Power BI Desktop](https://www.microsoft.com/en-in/power-bi).

## 15. Limitations and Future Improvements

**Limitations**

- **Two churn measures.** 18.5% is cumulative (all churned ÷ all customers); 1.26% is the March 2026 monthly rate.
- **Segment lifetime value uses a different churn method** (churned customers ÷ total tenure months), so it is not directly comparable with the overall Rs.30,169.
- **Assumed margin.** Lifetime value uses a 40% gross margin because margin is not in the data.
- **Revenue lost differs by source.** KPI calculations show Rs.2.33 million and the dashboard shows Rs.2.44 million; the reason has not been checked.
- **Renewal rate may be understated.** 1,683 due contracts still show Active and count as not renewed.
- **Resolution time covers only 18,124 of 31,490 tickets.**
- **State figures are counts, not rates**, so larger states naturally rank higher.
- **Links are not proof of cause.**

**Potential improvements**

- Reconcile the revenue-lost figure between the notebook and dashboard.
- Calculate churn rate by state.
- Use one churn method for all lifetime value figures.
- Investigate differences from the official data quality log.
- Build a churn prediction model.

## 16. Skills Demonstrated

- **Data cleaning:** type conversion, missing-value and duplicate checks, outlier checks, referential-integrity validation
- **EDA:** segment, tenure, distribution, and comparison analysis
- **Business metrics:** KPI calculation, target comparison, cohort retention
- **Dashboarding:** multi-page Power BI dashboard
- **Communication:** turning analysis into findings and recommendations for management

## 17. Author

**Bindiya Anand**
Data Analyst Intern

- GitHub: https://github.com/Bindiya-Anand
- LinkedIn: https://www.linkedin.com/in/bindiya-anand/
