# DAX definitions

I use these equivalent definitions to recreate the lending metrics. Create each measure separately.

```dax
Date Table = CALENDAR(MIN(bank_loan_data[issue_date]), MAX(bank_loan_data[issue_date]))
```

```dax
Good vs Bad Loan = SWITCH(bank_loan_data[loan_status], "Charged Off", "Bad Loan", "Fully Paid", "Good Loan", "Current", "Good Loan", "Unknown")
```

```dax
Total Loan Applications = DISTINCTCOUNT(bank_loan_data[id])
Total Funded Amount = SUM(bank_loan_data[loan_amount])
Total Amount Received = SUM(bank_loan_data[total_payment])
Average Interest Rate = AVERAGE(bank_loan_data[int_rate])
Average DTI = AVERAGE(bank_loan_data[dti])
Good Loan Applications = CALCULATE([Total Loan Applications], bank_loan_data[Good vs Bad Loan] = "Good Loan")
Bad Loan Applications = CALCULATE([Total Loan Applications], bank_loan_data[Good vs Bad Loan] = "Bad Loan")
Good Loan % = DIVIDE([Good Loan Applications], [Total Loan Applications])
Bad Loan % = DIVIDE([Bad Loan Applications], [Total Loan Applications])
```

For each base KPI, use the following pattern (example for applications):

```dax
MTD Loan Applications = CALCULATE([Total Loan Applications], DATESMTD('Date Table'[Date]))
Previous Month Applications = CALCULATE([Total Loan Applications], PREVIOUSMONTH('Date Table'[Date]))
MoM Loan Applications = DIVIDE([MTD Loan Applications] - [Previous Month Applications], [Previous Month Applications])
```

MoM is relative change, not percentage-point change. Compare complete months for this pattern.
