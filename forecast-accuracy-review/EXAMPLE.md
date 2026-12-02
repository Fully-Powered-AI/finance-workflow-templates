# Forecast accuracy review: an example

*Illustrative example with sample data.* Company Q is an illustrative 40-person design studio that keeps a monthly cash forecast in its cash flow forecasting tool and saves a new version at the end of each month, or in the first days of the next (the October version was saved on 3 October). The company, its clients and every figure below are illustrative. People are referred to by role, and clients by letter. At the October close, the finance lead, who owns the forecast, runs the review for October 2026.

The inputs come first, in full, so the template can be run on them. The review follows.

## The inputs

### Settings

```
Company: Company Q
Forecast owner: Finance lead
Periods reviewed: 2026-10
Window: 4 periods
Materiality: 2,000.00 and 10.0%
Line owners:
  Line, Owner
  Client receipts, Accounts lead
  Payroll, Operations manager
  Contractors, Studio director
  Software, Operations manager
```

The fewest periods to judge a line, the treatment of repeated rows and the line map are left out, so their defaults apply.

### Forecast export from the cash flow forecasting tool

```
Version | Made on | Period | Line | Category | Forecast amount | Assumption note
V-Jun | 2026-06-28 | 2026-07 | Client receipts | receipt | 120,000.00 | Two large invoices paid on 30-day terms
V-Jun | 2026-06-28 | 2026-07 | Payroll | payment | 64,000.00 | Headcount 38, no changes
V-Jun | 2026-06-28 | 2026-07 | Contractors | payment | 9,000.00 | One contractor on the brand project
V-Jun | 2026-06-28 | 2026-07 | Software | payment | 4,200.00 | Current subscriptions
V-Jul | 2026-07-30 | 2026-08 | Client receipts | receipt | 118,000.00 | Client B pays in 30 days
V-Jul | 2026-07-30 | 2026-08 | Payroll | payment | 64,000.00 | Headcount 38
V-Jul | 2026-07-30 | 2026-08 | Contractors | payment | 9,000.00 | Brand project continues
V-Jul | 2026-07-30 | 2026-08 | Software | payment | 4,200.00 | Current subscriptions
V-Aug | 2026-08-29 | 2026-09 | Client receipts | receipt | 125,000.00 | Client B and Client D pay in 30 days
V-Aug | 2026-08-29 | 2026-09 | Payroll | payment | 65,500.00 | One hire starts 15 September
V-Aug | 2026-08-29 | 2026-09 | Contractors | payment | 8,000.00 | Brand project winds down
V-Aug | 2026-08-29 | 2026-09 | Software | payment | 4,300.00 | One new seat
V-Sep | 2026-09-27 | 2026-10 | Client receipts | receipt | 130,000.00 | Client D pays the September invoice in 30 days
V-Sep | 2026-09-27 | 2026-10 | Payroll | payment | 66,000.00 | Headcount 39
V-Sep | 2026-09-27 | 2026-10 | Contractors | payment | 6,000.00 |
V-Sep | 2026-09-27 | 2026-10 | Software | payment | 4,300.00 | Current subscriptions
V-Oct | 2026-10-03 | 2026-11 | Client receipts | receipt | 128,000.00 | Client D pays in 30 days
V-Oct | 2026-10-03 | 2026-11 | Payroll | payment | 66,000.00 | Headcount 39
V-Oct | 2026-10-03 | 2026-11 | Contractors | payment | 6,000.00 | Brand project ends
V-Oct | 2026-10-03 | 2026-11 | Software | payment | 4,300.00 | Current subscriptions
```

### Actuals export from the accounting system

```
Period | Line | Actual amount
2026-06 | Client receipts | 99,000.00
2026-07 | Client receipts | 108,000.00
2026-07 | Payroll | 63,800.00
2026-07 | Contractors | 11,500.00
2026-07 | Software | 4,150.00
2026-08 | Client receipts | 104,500.00
2026-08 | Payroll | 64,100.00
2026-08 | Contractors | 10,200.00
2026-08 | Software | 4,240.00
2026-09 | Client receipts | 117,000.00
2026-09 | Payroll | 65,900.00
2026-09 | Contractors | 9,400.00
2026-09 | Software | 4,310.00
2026-10 | Client receipts | 112,000.00
2026-10 | Payroll | 66,250.00
2026-10 | Contractors | 9,800.00
2026-10 | Software | 4,290.00
2026-10 | Equipment | 3,600.00
```

## The review

**FORECAST ACCURACY REVIEW: Company Q, periods reviewed 2026-10**

For: Finance lead. Window: 4 periods, 2026-07 to 2026-10. Fewest periods to judge a line: 3. Materiality: 2,000.00 and 10.0%. Repeated rows: ask. Defaults used: fewest periods to judge a line (3); repeated rows (ask); line map (none).

**1. Source checks**

Forecast export: 20 rows. Versions: V-Jun, 2026-06-28; V-Jul, 2026-07-30; V-Aug, 2026-08-29; V-Sep, 2026-09-27; V-Oct, 2026-10-03. Version used: 2026-07: V-Jun; 2026-08: V-Jul; 2026-09: V-Aug; 2026-10: V-Sep. Versions used for no window period: V-Oct, made on 2026-10-03, after 2026-10 began; it holds rows for 2026-11 only.

Actuals export: 18 rows. Periods: 2026-06, 2026-07, 2026-08, 2026-09, 2026-10. Periods the forecast covers and the actuals do not: 2026-11.

Repeated rows: none. Lines whose category changed between versions: none. Line names joined by the line map: none.

**2. Misses by line, 2026-10** (miss = forecast − actual; positive is high)

- Client receipts (receipt), V-Sep: forecast 130,000.00, actual 112,000.00, miss 18,000.00 (16.1%), high.
- Contractors (payment), V-Sep: forecast 6,000.00, actual 9,800.00, miss −3,800.00 (−38.8%), low.
- Payroll (payment), V-Sep: forecast 66,000.00, actual 66,250.00, miss −250.00 (−0.4%), low.
- Software (payment), V-Sep: forecast 4,300.00, actual 4,290.00, miss 10.00 (0.2%), high.

Totals of compared lines: receipt: forecast 130,000.00, actual 112,000.00, miss 18,000.00. payment: forecast 76,300.00, actual 80,340.00, miss −4,040.00. Lines not compared are left out of these totals: Equipment.

**3. Misses by period, across the window**

- Client receipts: 2026-07 12,000.00; 2026-08 13,500.00; 2026-09 8,000.00; 2026-10 18,000.00. High 4, low 0, exact 0, not compared 0. Total miss 51,500.00.
- Payroll: 2026-07 200.00; 2026-08 −100.00; 2026-09 −400.00; 2026-10 −250.00. High 1, low 3, exact 0, not compared 0. Total miss −550.00.
- Contractors: 2026-07 −2,500.00; 2026-08 −1,200.00; 2026-09 −1,400.00; 2026-10 −3,800.00. High 0, low 4, exact 0, not compared 0. Total miss −8,900.00.
- Software: 2026-07 50.00; 2026-08 −40.00; 2026-09 −10.00; 2026-10 10.00. High 2, low 2, exact 0, not compared 0. Total miss 10.00.
- Equipment: 2026-07 no rows; 2026-08 no rows; 2026-09 no rows; 2026-10 not compared, N4. High 0, low 0, exact 0, not compared 1. Total miss none compared.

**4. Lines always high or always low**

- Always high: Client receipts: 4 of 4 periods, total miss 51,500.00, average 12,875.00.
- Always low: Contractors: 4 of 4 periods, total miss −8,900.00, average −2,225.00.
- Mixed or exact: Payroll: high 1, low 3, exact 0. Software: high 2, low 2, exact 0.
- Too few periods to judge: Equipment: 0 compared.

**5. Largest misses, with their assumptions**

L1. Client receipts, 2026-10. V-Sep, made on 2026-09-27. Forecast 130,000.00, actual 112,000.00, miss 18,000.00 (16.1%). Owner: Accounts lead. Assumption recorded: "Client D pays the September invoice in 30 days". Latest version (V-Oct, made on 2026-10-03) for 2026-11: forecast 128,000.00, "Client D pays in 30 days".

L2. Contractors, 2026-10. V-Sep, made on 2026-09-27. Forecast 6,000.00, actual 9,800.00, miss −3,800.00 (−38.8%). Owner: Studio director. No assumption recorded. Latest version (V-Oct, made on 2026-10-03) for 2026-11: forecast 6,000.00, "Brand project ends".

**6. Not compared**

- Equipment (not in the forecast), 2026-10, N4, the actuals have the line and the version used has no row for it: forecast export, no Equipment row in V-Sep; actuals export, 3,600.00.

**7. Questions for line owners**

1. For the Accounts lead: Client receipts. In 2026-10, V-Sep forecast 130,000.00 and the actual was 112,000.00, a miss of 18,000.00 (16.1%). The line was forecast high in all 4 periods of the window, a total miss of 51,500.00. Assumption recorded: "Client D pays the September invoice in 30 days". The latest version, V-Oct, records for 2026-11: "Client D pays in 30 days", at 128,000.00. Does the assumption recorded in V-Sep still hold for 2026-11?
2. For the Studio director: Contractors. In 2026-10, V-Sep forecast 6,000.00 and the actual was 9,800.00, a miss of −3,800.00 (−38.8%). The line was forecast low in all 4 periods of the window, a total miss of −8,900.00. V-Sep recorded no assumption. The latest version, V-Oct, records for 2026-11: "Brand project ends", at 6,000.00. Does the assumption V-Oct records for 2026-11 still hold?
3. For the Finance lead, as no owner is named for this line: Equipment. The actuals show 3,600.00 for 2026-10, and V-Sep holds no Equipment row (N4). Was the missing figure expected to be in the forecast?

**8. Row check**

- Forecast rows 20 = compared 16 + not compared 0 + in a version not used 0 + in a version with mixed dates 0 + set aside 0 + before the window 0 + after the window 4.
- Actual rows 18 = compared 16 + not compared 1 + set aside 0 + before the window 1 + after the window 0.

**9. Not assessed**

Why any miss happened; whether any assumption is right; whether the October actuals are final; any forecast made outside the cash flow forecasting tool or not saved as a version; the 2026-06 actual and the 2026-11 forecast, which fall outside the window.

This review compares the forecast export with the actuals export as supplied. It makes no forecast, proposes no figure and judges no assumption. The Finance lead decides what changes. The review changes nothing in any system and sends nothing.
