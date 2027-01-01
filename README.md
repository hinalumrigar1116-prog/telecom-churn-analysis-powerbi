# Telecom Customer Churn Analysis (Power BI)

Multi-page **Power BI** customer churn analytics and retention risk dashboard analyzing **7,043 telecom subscribers**, historical attrition drivers, and pre-scored **churn probability / risk segments**.

## Project Highlights

| Metric | Value |
| :--- | ---: |
| **Total Customers** | 7,043 |
| **Churned Customers** | 1,869 (26.54%) |
| **Retained Customers** | 5,174 (73.46%) |
| **Average Monthly Charges** | $64.76 |
| **Total Historical Charges** | $16,056,168.70 |
| **Average Churn Probability** | 33.49% |
| **Month-to-Month Churn Rate** | 42.71% |
| **High & Very High Risk Customers** | 1,376 |

## Repository Structure

```text
├── 2-churn-rate-analysis-power-bi-project.pbix   # Main Power BI dashboard (5 pages)
├── DASH.pbix                                     # Alternate 5-page dashboard version
├── Practice.pbix                                 # Practice 4-page dashboard file
├── 2-Telco-Customer-Churn-prob.csv               # Source dataset with Churn_Prob & Risk (7,043 rows)
├── Telecom Retention - Business Understanding (1).pdf  # Business framing & churn strategy guide
├── Telecom Customer Churn Analysis.pptx          # Executive presentation deck (8 slides)
├── PROJECT_REPORT.pdf                            # Detailed analytical project report
└── README.md                                     # Project overview and usage guide
```

## Dashboard Pages (`2-churn-rate-analysis-power-bi-project.pbix`)

1. **EDA:** Gender-wise customer counts & churn rate, total vs. churned contracts, contract type by gender, and area trend analysis.
2. **Dashboard:** Service and contract breakdown across `Partner`, `PhoneService`, `OnlineSecurity`, `TechSupport`, `InternetService`, `Contract`, and `PaymentMethod`.
3. **Customers:** Individual customer lookup profile with slicer + 13 KPI cards (`Churn Probability`, `Risk Level`, `Total Charges`, `Tenure`, `Senior Citizen`, service flags, and billing details).
4. **Churn Analysis:** Portfolio risk segmentation (`Customer By Risk Group`, `Total Charges by Risk Group`, `Total Risky Customers`, `Average Risk Score`).
5. **Quick Questions:** Interactive **Power BI Q&A** visual for natural-language queries.

## How to Use

1. Clone or download this repository.
2. Open `2-churn-rate-analysis-power-bi-project.pbix` in **Power BI Desktop** (also check `DASH.pbix` and `Practice.pbix`).
3. If prompted to refresh data, point the CSV source path to your local `2-Telco-Customer-Churn-prob.csv`.
4. Read `PROJECT_REPORT.pdf` and `Telecom Customer Churn Analysis.pptx` for full churn insights and retention strategies.

## Tools & Technologies

- Microsoft Power BI Desktop (Interactive Navigation, Slicers, Q&A Visual)
- CSV Dataset with Churn Probability & Risk Tier Scoring
- Microsoft PowerPoint & PDF Business Understanding Deck
