# Sales tax return reconciliation: an example

*Illustrative example with sample data.* The company, the people, the customers, the jurisdictions and every figure below are illustrative. Company K is an illustrative wholesale supplier of kitchen equipment that files its sales tax returns monthly. Its jurisdictions are given placeholder names, State A, State B and State C (SA, SB, SC), so that no figure reads as any real place's rate. Before October's returns are prepared, its bookkeeper wants the tax system's report tied to the books. First come the inputs the bookkeeper supplied, in full, then the worksheet the workflow template returned.

## The inputs

### 1. Settings

```
Company: Company K
Period start: 2026-10-01
Period end: 2026-10-31
Files run on: 2026-11-10
Currency: dollars (all amounts)
Filing jurisdictions: SA (ship-to state SA); SB (ship-to state SB)
Sales tax payable account: 2300 Sales tax payable
Opening balance 2026-10-01: 4180.00 credit
Closing balance 2026-10-31: 950.50 credit
Liability column: Tax collected
Committed status: Committed
Not counted: Uncommitted, Voided
Materiality: 0.00
Exemption reasons needing no certificate: none
Use tax document prefix: none
Preparer: Bookkeeper
Approver: Controller
Person who files: Tax preparer
Keeps exemption certificates: Bookkeeper
```

### 2. Liability or transaction report from the sales and use tax system

```
Document code,Document date,Customer code,Ship-to state,Jurisdiction,Taxable amount,Exempt amount,Exemption reason,Tax collected,Tax calculated,Status
INV-5101,2026-10-02,C-101,SA,SA,4000.00,0.00,,280.00,280.00,Committed
INV-5102,2026-10-05,C-102,SA,SA,0.00,2500.00,Resale,0.00,0.00,Committed
INV-5103,2026-10-07,C-201,SB,SB,3200.00,0.00,,192.00,192.00,Committed
INV-5104,2026-10-12,C-103,SA,SA,1800.00,0.00,,126.00,126.00,Uncommitted
INV-5105,2026-10-14,C-202,SB,SB,0.00,5000.00,Resale,0.00,0.00,Committed
INV-5106,2026-10-19,C-104,SA,SA,2200.00,0.00,,154.00,154.00,Committed
INV-5107,2026-10-21,C-203,SB,SB,1500.00,0.00,,90.00,90.00,Committed
INV-5108,2026-10-26,C-301,SC,SC,900.00,0.00,,54.00,54.00,Committed
INV-5109,2026-10-28,C-101,SA,SA,3000.00,0.00,,210.00,216.00,Committed
INV-5110,2026-10-28,C-105,SA,SA,600.00,0.00,,42.00,42.00,Voided
INV-5111,2026-10-29,C-204,SB,SB,0.00,1200.00,Resale,0.00,0.00,Committed
CN-0041,2026-10-30,C-201,SB,SB,-1000.00,0.00,,-60.00,-60.00,Committed
```

### 3. Ledger detail of 2300 Sales tax payable, October 2026

```
Date,Journal,Reference,Description,Debit,Credit
2026-10-02,J-3201,INV-5101,Sales invoice,,280.00
2026-10-07,J-3214,INV-5103,Sales invoice,,192.00
2026-10-12,J-3230,INV-5104,Sales invoice,,126.00
2026-10-19,J-3251,INV-5106,Sales invoice,,145.00
2026-10-20,J-3260,RET-SEP,September return payment,4180.00,
2026-10-26,J-3277,INV-5108,Sales invoice,,54.00
2026-10-28,J-3283,INV-5109,Sales invoice,,210.00
2026-10-30,J-3295,CN-0041,Credit note,60.00,
2026-10-31,J-3315,MJ-1031,Rounding adjustment,,3.50
```

### 4. Sales register, October 2026

```
Invoice,Date,Customer,Ship-to state,Net sales,Tax charged
INV-5101,2026-10-02,C-101,SA,4000.00,280.00
INV-5102,2026-10-05,C-102,SA,2500.00,0.00
INV-5103,2026-10-07,C-201,SB,3200.00,192.00
INV-5104,2026-10-12,C-103,SA,1800.00,126.00
INV-5105,2026-10-14,C-202,SB,5000.00,0.00
INV-5106,2026-10-19,C-104,SA,2200.00,154.00
INV-5107,2026-10-21,C-203,SB,1500.00,90.00
INV-5108,2026-10-26,C-301,SC,900.00,54.00
INV-5109,2026-10-28,C-101,SA,3000.00,210.00
INV-5111,2026-10-29,C-204,SB,1200.00,0.00
CN-0041,2026-10-30,C-201,SB,-1000.00,-60.00
```

### 5. Exemption certificate list

```
Customer code,State,Certificate ID,Issued,Expires
C-102,SA,EX-SA-0192,2024-03-01,2028-02-29
C-202,SB,EX-SB-0077,2022-06-15,2026-06-14
```

## The worksheet

```
SALES AND USE TAX RETURN RECONCILIATION: Company K, 1 October 2026 to 31 October 2026

Prepared by: Bookkeeper. For approval by: Controller. Adjustments decided by: Tax preparer. Files as supplied on 10 November 2026. Liability column: Tax collected. Materiality: 0.00. Defaults used: none.

1. Source checks
Tax system report: 12 rows; 10 committed, 1 uncommitted (INV-5104), 1 voided (INV-5110). Rows dated outside the period: none.
Ledger 2300 Sales tax payable: opening 4,180.00 + credits 1,010.50 − debits 4,240.00 = 950.50; closing per settings 950.50; agrees. Lines dated outside the period: none.
Sales register: 11 rows. Repeated invoice numbers: none. Rows dated outside the period: none.
Use tax rows: none named in the settings.

2. Reconciliation by jurisdiction (credits positive; differences against the tax system)
SA: Tax: tax system 644.00; register 770.00; ledger 761.00. Register − tax system 126.00 = D1 126.00 + remainder 0.00. Ledger − tax system 117.00 = D1 126.00 + D3 −9.00 + remainder 0.00. Sales: tax system 11,700.00 (taxable 9,200.00, exempt 2,500.00); register 13,500.00. Register − tax system 1,800.00 = D1 1,800.00 + remainder 0.00.
SB: Tax: tax system 222.00; register 222.00; ledger 132.00. Register − tax system 0.00 = remainder 0.00. Ledger − tax system −90.00 = D2 −90.00 + remainder 0.00. Sales: tax system 9,900.00 (taxable 3,700.00, exempt 6,200.00); register 9,900.00. Register − tax system 0.00 = remainder 0.00.
SC (J1): Tax: tax system 54.00; register 54.00; ledger 54.00. Register − tax system 0.00 = remainder 0.00. Ledger − tax system 0.00 = remainder 0.00. Sales: tax system 900.00 (taxable 900.00, exempt 0.00); register 900.00. Register − tax system 0.00 = remainder 0.00.
Not tied to a sale: ledger 3.50 = D4 3.50.
Total: tax system 920.00; register 1,046.00; ledger 950.50. Register − tax system 126.00. Ledger − tax system 30.50. Sales: tax system 22,500.00; register 24,300.00; difference 1,800.00.
Balance proof: opening 4,180.00 − debits not tied to a sale 4,180.00 (J-3260, RET-SEP, "September return payment") = carried 0.00. Carried 0.00 + ledger total 950.50 = 950.50; closing 950.50.

3. Matched
Documents agreeing in all three sources on tax and net sales: INV-5101, INV-5102, INV-5103, INV-5105 (E1), INV-5108 (J1), INV-5109 (D6), INV-5111 (E2), CN-0041. Agreeing except for listed items: INV-5104 (D1), INV-5106 (D3), INV-5107 (D2).

4. Differences
D1. Kind 1, uncommitted or voided in the tax system. INV-5104, 12 October 2026, SA. Tax system: Uncommitted, taxable 1,800.00, tax collected 126.00. Register: net sales 1,800.00, tax charged 126.00. Ledger: J-3230, credit 126.00. Effects: register − tax system, SA, tax 126.00 and sales 1,800.00; ledger − tax system, SA, 126.00. Evidence: report row INV-5104; register row INV-5104; J-3230.
D2. Kind 4, not in the ledger. INV-5107, 21 October 2026, SB. Tax system: Committed, taxable 1,500.00, tax collected 90.00. Register: net sales 1,500.00, tax charged 90.00. Ledger: no line. Effects: ledger − tax system, SB, −90.00. Evidence: report row INV-5107; register row INV-5107; no ledger line with reference INV-5107.
D3. Kind 5, amount differs. INV-5106, 19 October 2026, SA. Tax system: Committed, taxable 2,200.00, tax collected 154.00. Register: net sales 2,200.00, tax charged 154.00. Ledger: J-3251, credit 145.00. Effects: ledger − tax system, SA, −9.00. Evidence: report row INV-5106; register row INV-5106; J-3251.
D4. Kind 7, ledger line not tied to a sale. MJ-1031, 31 October 2026. Tax system: no document. Register: no invoice. Ledger: J-3315, "Rounding adjustment", credit 3.50. Effects: ledger − tax system, not tied to a sale, 3.50. Evidence: J-3315.
D5. Kind 1, uncommitted or voided in the tax system. INV-5110, 28 October 2026, SA. Tax system: Voided, taxable 600.00, tax collected 42.00. Register: no invoice. Ledger: no line. Effects: none; voided rows are not counted and the document is in no other source. No question. Evidence: report row INV-5110.
D6. Kind 9, collected differs from calculated. INV-5109, 28 October 2026, SA. Tax system: Committed, taxable 3,000.00, tax collected 210.00, tax calculated 216.00. Register: net sales 3,000.00, tax charged 210.00. Ledger: J-3283, credit 210.00. Effects: none on the table, which uses Tax collected. Evidence: report row INV-5109.
J1. SC is not among the filing jurisdictions named in the settings. Documents: INV-5108, 26 October 2026, customer C-301, net sales 900.00, tax charged 54.00, committed in the tax system and posted as J-3277. Named jurisdictions with no rows: none.

5. Exempt sales without a certificate on file
Exempt rows checked: 3, exempt amount 8,700.00. On file: 1. Not on file: 2, exempt amount 6,200.00.
E1. Expired. INV-5105, 14 October 2026, customer C-202, state SB, exempt amount 5,000.00, reason "Resale". Certificate list: EX-SB-0077, issued 15 June 2022, expired 14 June 2026.
E2. Missing. INV-5111, 29 October 2026, customer C-204, state SB, exempt amount 1,200.00, reason "Resale". Certificate list: no certificate for this customer and state.
Certificates counted as on file with no expiry recorded: none.

6. Questions, in order
1. D2, for the bookkeeper: INV-5107, 21 October 2026, SB, tax charged 90.00 on the register and committed at 90.00 in the tax system, has no line in 2300 Sales tax payable; was it posted, and under what reference?
2. D3, for the bookkeeper: J-3251 credits 145.00 to 2300 for INV-5106, while the register and the tax system both show 154.00; which figure is on the invoice?
3. D4, for the controller: what supports MJ-1031, J-3315 of 31 October 2026, "Rounding adjustment", credit 3.50, and which jurisdiction does it belong to?
4. D1, for the tax preparer: INV-5104, 12 October 2026, SA, net sales 1,800.00 and tax charged 126.00, is on the register and in the ledger but uncommitted in the tax system; why is it uncommitted, and does it belong in October's report?
5. J1, for the tax preparer: the files show INV-5108, SC, net sales 900.00 and tax charged 54.00, and the settings name no SC jurisdiction; how is SC to be treated for October?
6. D6, for the tax preparer: INV-5109 shows tax collected 210.00 and tax calculated 216.00, and the register and the ledger carry 210.00; which figure does the return take?
7. E1, for the bookkeeper: for INV-5105, customer C-202, SB, exempt amount 5,000.00, the only certificate on the list, EX-SB-0077, expired on 14 June 2026; is a current certificate held?
8. E2, for the bookkeeper: for INV-5111, customer C-204, SB, exempt amount 1,200.00, the list holds no certificate; is one held?

7. Adjustments that may be needed (questions; none made)
D2: should a ledger line record 90.00 for INV-5107 (credit 2300), decided by the controller.
D3: should J-3251 be corrected by 9.00 to agree with INV-5106 (credit 2300), decided by the controller.
D4: not known from the files; it depends on the support for MJ-1031, decided by the controller.
D1: should INV-5104 be committed in the tax system and included in October's SA return, decided by the tax preparer.
D5: none.
J1: how SC is treated for October, decided by the tax preparer.
D6: whether the return takes 210.00 or 216.00 for INV-5109, decided by the tax preparer.
E1 and E2: whether these sales stay as reported once the bookkeeper answers, decided by the tax preparer.

8. Not assessed
Whether any rate, tax calculation, taxability or exemption reason in the report is right. Where Company K must register or file, including SC. Agreement with the September return or any return already filed. Whether EX-SA-0192 or any certificate is valid beyond its dates. Periods before 1 October 2026, except through the opening balance.

This worksheet shows how the tax system's report, the ledger and the sales register differ for 1 October 2026 to 31 October 2026 and which exempt sales lack a certificate on file. It computes no tax, checks no rate, says nothing about nexus, taxability or what to file, and gives no tax advice. Controller approves the reconciliation; Tax preparer decides every adjustment and files. The worksheet changes no record and files nothing.
```

Every figure traces to the five inputs above. In the report's committed rows, SA's tax collected is 280.00 + 0.00 + 154.00 + 210.00 = 644.00 and its sales are 4,000.00 + 2,500.00 + 2,200.00 + 3,000.00 = 11,700.00; SB's tax is 192.00 + 0.00 + 90.00 + 0.00 − 60.00 = 222.00 and its sales are 3,200.00 + 5,000.00 + 1,500.00 + 1,200.00 − 1,000.00 = 9,900.00. INV-5104 (uncommitted) and INV-5110 (voided) are left out of these totals by rule. On the register, SA's tax charged is 280.00 + 0.00 + 126.00 + 154.00 + 210.00 = 770.00 on net sales of 13,500.00. In the ledger, credits are 280.00 + 192.00 + 126.00 + 145.00 + 54.00 + 210.00 + 3.50 = 1,010.50 and debits 4,180.00 + 60.00 = 4,240.00; SA's lines tied to a sale come to 280.00 + 126.00 + 145.00 + 210.00 = 761.00 and SB's to 192.00 − 60.00 = 132.00. The exempt rows checked are INV-5102, INV-5105 and INV-5111: 2,500.00 + 5,000.00 + 1,200.00 = 8,700.00.
