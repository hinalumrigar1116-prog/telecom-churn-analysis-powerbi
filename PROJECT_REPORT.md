# Project Report: Telecom Customer Churn Analysis

## 1. Executive Summary

Acquiring a new telecom subscriber costs up to **5× more** than retaining an existing customer. This project analyzes **7,043 telecom customers** using historical churn labels alongside scored **churn probability (`Churn_Prob`)** and **risk tiers (`Risk`)**.

Overall, **1,869 customers churned (26.54%)**, while **5,174 remained active (73.46%)**. Total cumulative billing across the base equals **$16.06M** (avg. **$64.76/month**). Churn is heavily concentrated among **Month-to-month contracts (42.71%)**, **Electronic check users (45.29%)**, **Fiber optic subscribers (41.89%)**, and **customers without partners (32.96%)**.

## 2. Business Objectives

Grounded in `Telecom Retention - Business Understanding (1).pdf`:
- Quantify macro-level churn and micro-level subscriber profiles.
- Identify key service, contract, demographic, and payment drivers behind customer attrition.
- Segment active and at-risk subscribers using `Churn_Prob` and `Risk` groups to quantify revenue at risk.
- Support proactive, analytics-led retention campaigns instead of reactive win-back offers.

## 3. Dataset Description

- **File:** `2-Telco-Customer-Churn-prob.csv`
- **Size:** 7,043 rows × 23 columns
- **Demographics:** `customerID`, `gender`, `SeniorCitizen`, `Partner`, `Dependents`, `tenure`
- **Services:** `PhoneService`, `MultipleLines`, `InternetService`, `OnlineSecurity`, `OnlineBackup`, `DeviceProtection`, `TechSupport`, `StreamingTV`, `StreamingMovies`
- **Account & Billing:** `Contract`, `PaperlessBilling`, `PaymentMethod`, `MonthlyCharges`, `TotalCharges`
- **Targets & Risk Scores:** `Churn`, `Churn_Prob` (avg. **0.3349**), `Risk`

## 4. Key Findings

### Churn Rate by Contract Type

| Contract Type | Churn Rate |
| :--- | ---: |
| Month-to-month | **42.71%** |
| One year | 11.27% |
| Two year | 2.83% |

### Churn Rate by Internet Service

| Internet Service | Churn Rate |
| :--- | ---: |
| Fiber optic | **41.89%** |
| DSL | 18.96% |
| No internet service | 7.40% |

### Churn Rate by Payment Method

| Payment Method | Churn Rate |
| :--- | ---: |
| Electronic check | **45.29%** |
| Mailed check | 19.11% |
| Bank transfer (automatic) | 16.71% |
| Credit card (automatic) | 15.24% |

### Churn Rate by Partner Status

| Has Partner | Churn Rate |
| :--- | ---: |
| No | **32.96%** |
| Yes | 19.66% |

### Portfolio Risk Tier Segmentation

| Risk Group | Customers | % of Base | Total Charges |
| :--- | ---: | ---: | ---: |
| No Risk | 2,656 | 37.7% | $6,026,356.90 |
| Low Risk | 1,487 | 21.1% | $3,415,036.55 |
| Risky | 1,524 | 21.6% | $3,444,585.40 |
| High Risky | 1,222 | 17.4% | $2,829,280.80 |
| Very High Risky | 154 | 2.2% | $340,909.05 |
| **Total** | **7,043** | **100.0%** | **$16,056,168.70** |

**Revenue at Risk:** Combining `Risky`, `High Risky`, and `Very High Risky` identifies **2,900 customers (41.2% of base)** representing **$6.61M in historical charges**, including **1,376 High / Very High Risk customers** (**$3.17M**).

## 5. Dashboard Architecture (5 Pages)

- **EDA:** Macro overview of gender, contracts, and churn totals.
- **Dashboard:** Multi-dimensional visual comparison across 7 service/billing drivers.
- **Customers:** Drill-down single-subscriber lookup card with risk score, tenure, charges, and services.
- **Churn Analysis:** Risk-group counts, charges at risk, and average risk score.
- **Quick Questions:** Self-service Power BI Q&A visual.

## 6. Retention Recommendations

1. **Migrate Month-to-Month Subscribers to Annual Plans:** Offer targeted loyalty discounts or bill credits to convert short-tenure month-to-month customers (42.71% churn) onto 1-year (11.27%) or 2-year (2.83%) contracts.
2. **Bundle Security & Tech Support into Fiber Plans:** Address the **41.89%** Fiber optic churn rate by packaging `OnlineSecurity` and `TechSupport` add-ons with proactive onboarding.
3. **Incentivize Auto-Pay Migration:** Electronic check customers churn at **45.29%**—nearly **3×** the rate of automatic credit card payers (15.24%). Offer modest bill credits to switch to automatic bank/card billing.
4. **Prioritize High & Very High Risk Outreach:** Focus retention campaigns first on the **1,376 `High Risky` / `Very High Risky` accounts** ($3.17M in charges), using the **Customers** dashboard page to tailor offers per subscriber.
5. **Target Single-User Segments:** Run personalized bundle and loyalty offers for customers without partners (32.96% churn vs. 19.66%).

## 7. Deliverables

- `2-churn-rate-analysis-power-bi-project.pbix` — Main 5-page Power BI report
- `DASH.pbix` — Alternate 5-page dashboard version
- `Practice.pbix` — Practice 4-page dashboard file
- `2-Telco-Customer-Churn-prob.csv` — Scored subscriber dataset
- `Telecom Retention - Business Understanding (1).pdf` — Business context deck
- `Telecom Customer Churn Analysis.pptx` — Executive presentation (8 slides)
