# virtualworks-task2-churn-analysis

Task 2: Customer Churn Analysis
Overview
This repository contains the completed Task 2 (Customer Churn Analysis) submission for the VirtualWorks Data Analytics Internship (December 2026) using Microsoft Excel (Customer_Churn_Analysis_Task2.xlsx).
Files Included
- Customer_Churn_Analysis_Task2.xlsx — Excel workbook containing Churn_Data, Churn_Analysis, and Methodology_Notes worksheets
- README.md / README.txt — Churn definition, analytical approach, key findings, and retention recommendations
Churn Definition & Analytical Approach
- Consistent Churn Definition: A customer is defined as churned when Churn_Status = "Yes" (captured consistently across all formulas and breakdowns via Churn_Flag = IF(Churn_Status="Yes", 1, 0)).
- Behavioral & Engagement Signals Evaluated:
  1. Tenure (Tenure_Months / Tenure_Group): Grouped into 0-3 Months, 4-12 Months, and 13+ Months to measure early-stage onboarding drop-off vs. long-term retention.
  2. Inactivity & Login Frequency (Days_Since_Last_Login, Logins_Last_30d): Flagged accounts inactive for 14+ days (Inactivity_Risk) to identify disengagement prior to cancellation.
  3. Customer Support Friction (Support_Tickets_90d): Compared recent support ticket volume between churned and retained users to spot product or service pain points.
  4. Subscription Plan (Plan_Tier, Monthly_Price_USD): Evaluated churn rate and Monthly Recurring Revenue (MRR) exposure across Basic, Standard, and Premium tiers.
- Data Integrity & Leakage Safeguards: Ensured only pre-cancellation historical features are used to evaluate churn patterns and verified no private or sensitive personal data is included in this public repository.
Key Insights & Retention Recommendations
1. Early-Tenure Drop-Off (0-3 Months): New subscribers exhibit higher churn than established cohorts. Action: Introduce structured onboarding milestones and check-ins during the first 30–90 days.
2. Inactivity Trigger (14+ Days Since Last Login): Extended inactivity strongly aligns with subscription cancellation. Action: Trigger automated re-engagement nudges and feature-value reminders at day 10–14 of inactivity.
3. High Support Ticket Friction: Customers logging multiple support tickets within 90 days churn at elevated rates. Action: Escalate accounts with 2+ recent support tickets for proactive customer success follow-up.
