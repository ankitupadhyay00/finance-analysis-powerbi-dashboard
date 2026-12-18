\# Finance Analysis Dashboard



An interactive Power BI dashboard analysing 50,000 financial transactions by month, transaction type, customer segment, state and gender.



\## Screenshots



!\[Overview](docs/overview.png)

!\[Transactions](docs/transactions.png)



\## Key Insights



\- Total transaction amount is about ₹455.5M across 50K transactions, with an average of about ₹9.1K per transaction.

\- Loan EMI and Transfer are the largest transaction types by amount.

\- Total fees are about ₹726K and total tax about ₹131K.

\- Maharashtra has the highest transaction value among states.



\## Tools Used



\- Power BI Desktop

\- DAX measures and a field parameter (Dynamic Metric)

\- Power Query

\- PBIP / TMDL project format



\## Data Model



\- `customers` is linked to `finance\\\_transactions` on `customer\\\_id`

\- `Calendar` is linked to `finance\\\_transactions` on the transaction date

\- `Dynamic Metric` is a helper table that switches the metric shown in the chart

\-See \[DAX Measures](docs/DAX\_Measures.md) for the measure definitions.



\## Data



The CSV files in the `data` folder are a sample dataset provided for the upGrad . They do not contain real customer data.



\- `finance\\\_transactions.csv`: transaction records

\- `customers.csv`: customer details



\## How to Run



1\. Clone or download this repository.

2\. Open `FinanceAnalysis.pbip` in Power BI Desktop.

3\. Go to Home, Transform data, Edit parameters, and set `DataFolder` to the full path of the `data` folder on your computer, ending with a backslash.

4\. Click Refresh.



\## Author



Ankit upadhyay

