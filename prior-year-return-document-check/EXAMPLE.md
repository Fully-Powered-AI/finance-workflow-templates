# Prior-year return document check: an example

*Illustrative example with sample data.* The business, the firm, the people, the payers and every detail below are illustrative. Company M is an illustrative catering business whose return is prepared by Firm F, an illustrative accounting firm. The payers are given letter names (Bank A, Platform D, Venture E and so on) so that none reads as a real organisation. In mid-February the preparer at Firm F exports last year's list of sources from the firm's tax return preparation software and sets it against the documents Company M has sent so far. First come the inputs the preparer supplied, in full, then the check the workflow template returned.

## The inputs

### 1. Settings

```
Taxpayer: Company M
Season tax year: 2026
Last year's return tax year: 2025
Run date: 2027-02-16
Reply-by date: 2027-03-02
Preparer: Preparer, Firm F
Reviewer: Reviewer, Firm F
Request mode: one person
Request to: Owner, Company M
Name endings to ignore: (not given)
Lines not expected: L9, Equipment Lessor N (the preparer says the lease ended in 2025)
```

### 2. Last year's source list, exported from the tax return preparation software

```
Payer or source,Payer ID last four,Document type,Return form or schedule,Account or reference
Bank A,4417,Interest statement,Interest income,2290
Bank A,4417,Interest statement,Interest income,7712
Card Processor C,8830,Payment card annual summary,Gross receipts,M-55
Platform D,1206,Payment platform annual summary,Gross receipts,
Venture E LLC,5521,Partner's share statement,Partnership income schedule,
Lender G,3094,Loan interest statement,Interest expense,60-118
Customer H LLC,7765,Contractor payment statement,Gross receipts,
Payroll Provider K,2203,Payroll year-end summary,Wages and payroll taxes,
Equipment Lessor N,6610,Lease statement,Rent expense,LS-40
```

### 3. Documents received this season

```
Received,Payer or source,Payer ID last four,Document type,Tax year shown,Account or reference,Corrected,File
2027-01-24,Bank A,4417,Interest statement,2026,xxxx2290,No,bank-a-2290.pdf
2027-02-02,Platform D,1206,Payment platform annual summary,2026,,No,platform-d.pdf
2027-02-05,Lender G,3094,Loan interest statement,2025,60-118,No,lender-g.pdf
2027-02-06,Venture E Inc.,5521,Shareholder's share statement,2026,,No,venture-e.pdf
2027-02-08,Payroll Provider K,2203,Payroll year-end summary,,,No,payroll-k.pdf
2027-02-09,Bank Q,9051,Interest statement,2026,3348,No,bank-q.pdf
2027-02-10,Platform D,1206,Payment platform annual summary,2026,,Yes,platform-d-corrected.pdf
2027-02-11,Customer H Holdings,7765,Contractor payment statement,2026,,No,customer-h.pdf
2027-02-12,,,Property tax statement,2026,,,scan-0212.pdf
```

### 4. Notes from the owner

```
N1. 2027-02-08, Owner, Company M: "We closed the Bank A savings account in June, so I am not sure anything is coming for it."
N2. 2027-02-11, Owner, Company M: "Customer H changed its name in the spring."
N3. 2027-02-12, Owner, Company M: "The payroll summary is in, and I scanned the county property tax bill."
```

## The check

```
PRIOR-YEAR RETURN DOCUMENT CHECK: Company M, tax year 2026

Compared with: last year's return, tax year 2025. Run on 16 February 2027. Preparer: Preparer, Firm F. Reviewer: Reviewer, Firm F. Request mode: one person. Defaults used: name endings to ignore (inc, llc, ltd, co, corp, company, plc, lp, llp, and a leading "the").

1. Source checks
Last year's list: 9 lines. Repeated on last year's list: none.
Documents received: 9. Blank received date: none. Dated after the run date: none. Blank document type: none.
Marked not expected by the preparer: L9, Equipment Lessor N, Lease statement (the preparer says the lease ended in 2025).

2. Last year's lines, one by one
L1. Bank A, ID 4417, Interest statement, Interest income, account 2290: Received. R1.
L2. Bank A, ID 4417, Interest statement, Interest income, account 7712: Not yet received. No document.
L3. Card Processor C, ID 8830, Payment card annual summary, Gross receipts, account M-55: Not yet received. No document.
L4. Platform D, ID 1206, Payment platform annual summary, Gross receipts, account blank: Received. R2, with corrected version R7.
L5. Venture E LLC, ID 5521, Partner's share statement, Partnership income schedule, account blank: Changed form. R4.
L6. Lender G, ID 3094, Loan interest statement, Interest expense, account 60-118: Not yet received. No document.
L7. Customer H LLC, ID 7765, Contractor payment statement, Gross receipts, account blank: Possible match. R8.
L8. Payroll Provider K, ID 2203, Payroll year-end summary, Wages and payroll taxes, account blank: Received, year not shown. R5.
L9. Equipment Lessor N, ID 6610, Lease statement, Rent expense, account LS-40: Marked not expected. No document.
Count: received 2 + received, year not shown 1 + changed form 1 + possible match 1 + not yet received 3 + marked not expected 1 = 9 lines.

3. Missing documents, by source and payer
Bank A, ID 4417:
  L2. Interest statement, account 7712. Note N1: "We closed the Bank A savings account in June, so I am not sure anything is coming for it."
Card Processor C, ID 8830:
  L3. Payment card annual summary, account M-55. No note.
Lender G, ID 3094:
  L6. Loan interest statement, account 60-118. No note. Other-year document received: R3, tax year 2025.

4. New sources this year
R6. Bank Q, ID 9051, Interest statement, tax year 2026, account 3348.

5. Documents that changed form
L5 → R4. Venture E LLC, now Venture E Inc.: last year Partner's share statement, this year Shareholder's share statement, account blank. Other lines that could also fit: None.

6. To confirm
Possible matches: L7 ↔ R8. Customer H LLC and Customer H Holdings both carry ID 7765; the payer names differ. Note N2: "Customer H changed its name in the spring."
Received, year not shown: L8 ← R5, Payroll Provider K, Payroll year-end summary.
Other-year documents: R3, Lender G, Loan interest statement, tax year 2025; it would have matched L6.
Corrected versions and duplicate copies: R7, Platform D, corrected version on L4, after R2.
Unidentified documents: R9, Property tax statement, scan-0212.pdf.
Marked not expected, but a document arrived: none.
Notes tied to no line: N3, 12 February 2027, Owner, Company M: "The payroll summary is in, and I scanned the county property tax bill."

7. Received documents, accounted for
Count: on a line 5 + corrected versions 1 + duplicate copies 0 + new sources 1 + other year 1 + unidentified 1 = 9 documents.

8. Questions for the preparer, in order
1. L7 and R8, Customer H: last year's Customer H LLC and this year's Customer H Holdings both carry ID 7765, and the owner wrote "Customer H changed its name in the spring."; is R8 the same payer's Contractor payment statement?
2. L5 and R4, Venture E: last year's Partner's share statement came from Venture E LLC and this year's Shareholder's share statement from Venture E Inc., both with ID 5521; does R4 take the place of last year's document?
3. L8 and R5, Payroll Provider K: the Payroll year-end summary shows no tax year; is it for 2026?
4. L2, Bank A: no Interest statement has arrived for account 7712, and the owner wrote "We closed the Bank A savings account in June, so I am not sure anything is coming for it."; is a 2026 statement still expected? It is not in the draft.
5. R3, Lender G: the Loan interest statement received on 5 February 2027 shows tax year 2025, so it took no line; L6 stays not yet received and is in the draft. Which tax year does this document show?
6. R7, Platform D: a corrected Payment platform annual summary arrived on 10 February 2027 after R2 of 2 February 2027; which copy is to be kept?
7. R9: scan-0212.pdf, a Property tax statement for 2026, names no payer in the log; who issued it, and is it Company M's?
8. R6, Bank Q: an Interest statement for 2026, ID 9051, account 3348, is not on last year's return; is it Company M's account?
9. N3, Owner, 12 February 2027: "The payroll summary is in, and I scanned the county property tax bill." ties to no line; does it refer to a document to add to the received list?

9. Draft request (DRAFT, NOT SENT; Preparer, Firm F approves before anything is sent)
To: Owner, Company M
Subject: Company M, tax year 2026: documents still to come
Hello,
We are preparing Company M's return for tax year 2026, and these documents from last year's return have not yet arrived:
1. Card Processor C (ID ending 8830): Payment card annual summary for 2026, M-55.
2. Lender G (ID ending 3094): Loan interest statement for 2026, 60-118. The statement we received on 5 February 2027 is for 2025; we still need the one for 2026.
Please send each one, or let us know if one will not come, by 2 March 2027.
Thank you,
Preparer, Firm F
Left out of the draft: L2, Bank A, Interest statement, account 7712 (it carries note N1; the preparer decides whether it is still expected). L7, Customer H LLC, Contractor payment statement (possible match R8, to confirm). L9, Equipment Lessor N, Lease statement (marked not expected by the preparer).

10. Not assessed
Whether any document is complete, correct or the final version, including R2 and R7. Anything about amounts. Whether Bank Q's statement, Venture E's statement or any other source belongs on the return, is taxable or deductible, or must be reported. Documents that arrived but were not logged. Sources that produce no document. Whether Venture E's Shareholder's share statement is only a new name for last year's document.

This check shows which documents from last year's return have arrived for tax year 2026, which have not, what is new and what changed form. It gives no tax advice, takes no position on whether any item is taxable, deductible or reportable, and computes no tax. Preparer, Firm F confirms every match, decides what is still expected and approves the request before it is sent. The check changes nothing in the return software, sends nothing and files nothing.
```

How each line got its state. R1 matches L1 on payer, ID, document type and the last four characters of the account (xxxx2290 and 2290), so L2, the other Bank A line, stays not yet received. Venture E LLC and Venture E Inc. become the same payer once the name endings are removed, so R4 is a changed form of L5. Customer H LLC becomes "customer h" while Customer H Holdings stays "customer h holdings", so R8 shares only the ID with L7 and is a possible match, never counted as received. R3 shows tax year 2025, not 2026, so it takes no line. R7 is marked Corrected and matches L4, which R2 had already taken, so it is L4's corrected version. R9 has no payer and is unidentified. N1 names Bank A and ties to L2, the only Bank A line not yet received; N2 names Customer H and ties to L7; N3 names no payer on a line that is open. Lines: 2 + 1 + 1 + 1 + 3 + 1 = 9. Documents: R1, R2, R4, R5 and R8 on a line (5), R7 corrected (1), R6 new (1), R3 other year (1), R9 unidentified (1) = 9.
