# Power BI setup

1. Import `data/financial_loan.csv` in Power BI Desktop and name the query `bank_loan_data`.
2. In Power Query, parse date columns using English (United Kingdom) locale (day-month-year). Set IDs and amounts to whole numbers, rates and DTI to decimal numbers, and installment and annual income to decimal numbers.
3. Create the date table and measures in [DAX definitions](../dax/measures.md). Mark the date table as a date table and relate its Date column one-to-many to issue_date with single-direction filtering.
4. Build Summary cards and status breakdown, Overview charts by month, term, employment length, purpose and home ownership, and Details table with loan ID set to Don't summarize.
5. Add state, grade and purpose/status slicers and page navigation. Format rates as percentages and monetary values as currency.

I use a selected reporting month for MTD/MoM comparisons; select one month in the date slicer. For partial months, compare matching elapsed days if required.
