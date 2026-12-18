# DAX Measures

All measures live in `finance_transactions`. Previous-year logic uses `SAMEPERIODLASTYEAR` on the `Calendar` table.


## Amount

**Total Amount**
```dax
Total Amount = SUM('finance_transactions'[amount])
```

**Previous Year Amount**
```dax
Previous Year Amount = CALCULATE(
[Total Amount],
SAMEPERIODLASTYEAR('Calendar'[Date])
)
```

**YoY Amount**
```dax
YoY Amount = [Total Amount] - [Previous Year Amount]
```

**YoY Amount %**
```dax
YoY Amount % = DIVIDE([YoY Amount], [Previous Year Amount])
```


## Transactions

**Total Transactions**
```dax
Total Transactions = DISTINCTCOUNT('finance_transactions'[transaction_id])
```

**Previous Year Transactions**
```dax
Previous Year Transactions = CALCULATE(
[Total Transactions],
SAMEPERIODLASTYEAR('Calendar'[Date])
)
```

**YoY Transactions**
```dax
YoY Transactions = [Total Transactions] - [Previous Year Transactions]
```

**YoY Transactions %**
```dax
YoY Transactions % = DIVIDE([YoY Transactions], [Previous Year Transactions])
```


## Avg Transaction

**Average Transaction Value**
```dax
Average Transaction Value = AVERAGE('finance_transactions'[amount])
```

**Previous Year Avg Transaction**
```dax
Previous Year Avg Transaction = CALCULATE(
[Average Transaction Value],
SAMEPERIODLASTYEAR('Calendar'[Date])
)
```

**YoY Avg Transaction**
```dax
YoY Avg Transaction = [Average Transaction Value] - [Previous Year Avg Transaction]
```

**YoY Avg Transaction %**
```dax
YoY Avg Transaction % = DIVIDE([YoY Avg Transaction], [Previous Year Avg Transaction])
```


## Fees

**Total Fees**
```dax
Total Fees = SUM('finance_transactions'[fee_amount])
```

**Previous Year Fees**
```dax
Previous Year Fees = CALCULATE(
[Total Fees],
SAMEPERIODLASTYEAR('Calendar'[Date])
)
```

**YoY Fees**
```dax
YoY Fees = [Total Fees] - [Previous Year Fees]
```

**YoY Fees %**
```dax
YoY Fees % = DIVIDE([YoY Fees], [Previous Year Fees])
```


## Tax

**Total Tax**
```dax
Total Tax = SUM('finance_transactions'[tax_amount])
```

**Previous Year Tax**
```dax
Previous Year Tax = CALCULATE(
[Total Tax],
SAMEPERIODLASTYEAR('Calendar'[Date])
)
```

**YoY Tax**
```dax
YoY Tax = [Total Tax] - [Previous Year Tax]
```

**YoY Tax %**
```dax
YoY Tax % = DIVIDE([YoY Tax], [Previous Year Tax])
```


## Header

**Dashboard Title**
```dax
Dashboard Title = "Finance Analysis"
```

**Selected Year**
```dax
Selected Year = SELECTEDVALUE('Calendar'[Year])
```

## Calculated table, columns and field parameter

```dax
Calendar = CALENDAR(MIN('finance_transactions'[transaction_date]), MAX('finance_transactions'[transaction_date]))
Year = YEAR('Calendar'[Date])
Month = FORMAT('Calendar'[Date], "mmm")          -- Sort by column: Month Number
Month Number = MONTH('Calendar'[Date])

Dynamic Metric = { ("Total Amount", NAMEOF('finance_transactions'[Total Amount]), 0),
                   ("Total Fees", NAMEOF('finance_transactions'[Total Fees]), 1),
                   ("Total Tax", NAMEOF('finance_transactions'[Total Tax]), 2),
                   ("Total Transactions", NAMEOF('finance_transactions'[Total Transactions]), 3) }

Dynamic Item = SWITCH('Dynamic Metric'[Dynamic Metric Order], 0,"Total Amount", 1,"Total Fees", 2,"Total Tax", 3,"Total Transactions", "Other")
```
