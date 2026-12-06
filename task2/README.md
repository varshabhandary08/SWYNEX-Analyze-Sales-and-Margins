# Task 02 - Analyze Sales and Margins

Simulated retail profitability project. The data is fictional practice data supplied with the task.
No credentials or personal information are used.

## Result
| Measure | Value |
|---|---|
| Clean rows used (from Task 01) | 483 (444 sold, 39 returned) |
| Net sales | 699,180.00 |
| Cost | 454,517.12 |
| Gross profit | 244,662.88 |
| Gross margin | 34.99% |
| Return rate | 8.07% (39 of 483) |

Check: net sales equals the Task 01 revenue total (699,180).

## Files
- data/clean_transactions.csv - input, the clean output of Task 01
- data/retail-sales-raw.csv and data/data-dictionary.csv - original supplied files
- analysis.ipynb - the full workflow
- output/sales_margin_analysis.xlsx - workbook: Analysis (month x region x category), By_Month, By_Category, Findings
- output/validation.csv - validation tests with expected, observed, pass/fail and evidence

## Tools
Python 3, pandas, numpy, openpyxl, VS Code with the Jupyter extension.

## Steps
1. Loaded the Task 01 clean file (483 rows) and checked the counts.
2. Created a month column from the date.
3. Calculated net sales (quantity x unit_price), cost (quantity x unit_cost) and gross profit (net sales - cost) for each row. Returned rows count as 0.
4. Grouped by month, region and category (79 groups) and added transaction and return counts.
5. Calculated margin % and return rate; margin is N/A when net sales is 0.
6. Built summaries by month and by category from the group sums.
7. Reconciled totals to Task 01.
8. Saved the workbook and ran three validation tests.

## Definitions (from the KPI sheet)
- Net sales = sum of quantity x unit_price for non-returned rows.
- Gross profit = net sales - sum of quantity x unit_cost for the same rows.
- Gross margin % = gross profit / net sales, N/A when net sales is 0.
- Return rate = returned transactions / all valid transactions. Both percentages are shown as 0-100.

## Assumptions and decisions
- Only the 483 clean rows from Task 01 are used. The 25 duplicates and 17 quarantined rows are excluded.
- Returned orders (returned = 1) are excluded from net sales and cost but are counted in the return rate.
- Summary percentages are recalculated from summed totals, not averaged.
- One group (2026-02, East, Accessories) has only returned orders, so its margin is N/A and its return rate is 100%.
- The month is taken from the date in YYYY-MM format. Only 79 of the 80 possible combinations have orders.

## Validation
Three tests are in output/validation.csv: T01 normal input, T02 empty or missing input,
T03 constraint violation (synthetic rows ORD-9001 to ORD-9003). All three passed.

## Limitations
- Revenue is understated because 17 rows were quarantined in Task 01.
- Gross profit ignores other costs such as rent, staff and tax; only unit_cost is available.
- Some groups are small, so small differences may be due to chance.
- Returns are a 0/1 flag, so partial refunds cannot be shown.
- The data covers January to May 2026 only and is synthetic, so the results show the method, not real business performance.

## How to reproduce
1. Put clean_transactions.csv in data/.
2. Install packages: `pip install pandas numpy openpyxl`
3. Open analysis.ipynb in VS Code and choose Kernel > Restart & Run All.
## Findings
1. March sold the most (150,400) but had the lowest margin (33.13%); February earned more gross profit on lower sales because its margin was 37.13%.
2. February had the most returns (11 of 94, 11.70%) yet the second-highest gross profit (51,457.25).
3. January had the lowest net sales (122,380) despite more orders than February or March, because each sold order was worth less on average (about 1,391 vs 1,749 in March).