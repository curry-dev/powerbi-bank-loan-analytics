# Bank Loan Analytics | Power BI

![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=flat-square) ![DAX](https://img.shields.io/badge/DAX-475569?style=flat-square) ![Power Query](https://img.shields.io/badge/Power_Query-217346?style=flat-square)

I built a three-page lending dashboard to explore loan applications, funding, repayments and borrower characteristics. I separated summary KPIs from trend analysis and individual loan details so users can move from portfolio-level metrics to specific records.

## Architecture

```mermaid
flowchart LR
 A[Loan CSV] --> B[Power Query]
 B --> C[Loan table]
 D[Date table] --> C
 C --> E[DAX measures]
 E --> F[Summary]
 E --> G[Overview]
 E --> H[Details]
```

## Report design

| Page | Analysis |
| --- | --- |
| Summary | Applications, funded and received amounts, average interest and DTI, MTD and MoM, loan status |
| Overview | Monthly applications, term, employment length, purpose and home ownership |
| Details | Loan-level records with grade, purpose and borrower attributes |

I use loan status to distinguish fully paid and current loans from charged-off loans. This is a descriptive classification, not a predictive credit-risk model. Amount received includes repayments and is not a measure of profit.

## Dashboard screenshots

These screenshots show my report using 38,576 loan records.

### Summary

![Summary dashboard](screenshots/summary.webp)

### Overview

![Overview dashboard](screenshots/overview.webp)

### Details

![Details dashboard](screenshots/details.webp)

## Reproduce the report

Open [the Power BI report](report/bank-loan.pbix) in Power BI Desktop. The original dataset is in `data/financial_loan.csv`. Update the Power Query source path before refreshing. The [setup guide](docs/setup.md) and [DAX definitions](dax/measures.md) describe how to recreate the report. The report has not been retested in Desktop.

## Improvements

I would use a proper date dimension for consistent time intelligence and display loan IDs without aggregation in the details table. I would also add explicit data-quality checks for missing or inconsistent dates.
