# Trial: prior-year return document check, run on its own example

- **Product:** Claude, run in Claude Code
- **Model:** Claude Sonnet 5.5 (model ID claude-sonnet-5-5)
- **Date:** 2026-12-01

The inputs are the template's own example: the illustrative sample inputs in `public/example.md` (settings, last year's source list, documents received this season, and notes from the owner). No client data was used. The assistant followed the fenced instruction block and the output format in `member/template.md` on those inputs, and read the example's output only after producing its own.

## What came out

```
PRIOR-YEAR RETURN DOCUMENT CHECK: Company M, tax year 2026

Compared with: last year's return, tax year 2025. Run on 2027-02-16. Preparer: Preparer, Firm F. Reviewer: Reviewer, Firm F. Request mode: one person. Defaults used: name endings to ignore (inc, llc, ltd, co, corp, company, plc, lp, llp, and a leading "the").

1. Source checks
Last year's list: 9 lines. Repeated on last year's list: none.
Documents received: 9. Blank received date: none. Dated after the run date: none. Blank document type: none.
Marked not expected by the preparer: L9, Equipment Lessor N (the preparer says the lease ended in 2025).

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
L5 → R4. Venture E LLC: last year Partner's share statement, this year Shareholder's share statement, account blank. No other line could also fit.

6. To confirm
Possible matches: L7 ↔ R8 (payer key differs: "customer h" and "customer h holdings"; IDs both 7765). Note N2: "Customer H changed its name in the spring."
Received, year not shown: L8 ← R5.
Other-year documents: R3, Lender G, Loan interest statement, tax year 2025, would have matched L6.
Corrected versions and duplicate copies: R7, L4, corrected version.
Unidentified documents: R9, Property tax statement, scan-0212.pdf.
Marked not expected, but a document arrived: none.
Notes tied to no line: N3, 2027-02-12, Owner, Company M: "The payroll summary is in, and I scanned the county property tax bill."

7. Received documents, accounted for
Count: on a line 5 + corrected versions 1 + duplicate copies 0 + new sources 1 + other year 1 + unidentified 1 = 9 documents.

8. Questions for the preparer, in order
1. L7 ↔ R8, Customer H: the IDs match (7765) but the payer names differ (Customer H LLC and Customer H Holdings); is R8 the same payer's Contractor payment statement?
2. L5 → R4, Venture E: the Partner's share statement from last year now arrives as a Shareholder's share statement; does R4 stand in for L5?
3. L8 ← R5, Payroll Provider K: the Payroll year-end summary shows no tax year; is it for 2026?
4. L2, Bank A: no Interest statement for account 7712 has arrived and the owner wrote that the account was closed in June; is a 2026 statement still expected?
5. R3, Lender G: the Loan interest statement shows tax year 2025 and took no line; is it the wrong year, with the 2026 statement still to come?
6. R7, Platform D: a corrected Payment platform annual summary arrived after R2; which copy is to be kept?
7. R9, no payer named: a Property tax statement (scan-0212.pdf); who is the payer and does it belong in this check?
8. R6, Bank Q: an Interest statement for 2026 (ID 9051, account 3348) is not on last year's list; is it a new source for Company M?
9. N3, Owner, 2027-02-12: the note ties to no line; does it refer to a document to be logged?

9. Draft request (DRAFT, NOT SENT; Preparer, Firm F approves before anything is sent)
To: Owner, Company M
Subject: Company M, tax year 2026: documents still to come
Hello,
We are preparing the return for tax year 2026 and these documents have not yet arrived:
1. Card Processor C (ID ending 8830): Payment card annual summary for 2026, M-55.
2. Lender G (ID ending 3094): Loan interest statement for 2026, 60-118. A statement for 2025 arrived; we still need the one for 2026.
Please send each one, or tell us it will not come, by 2027-03-02.
Preparer, Firm F
Left out of the draft: L2 (carries note N1); L7 (possible match with R8); L9 (marked not expected).

10. Not assessed
Whether any document is complete, correct or the final version; anything about amounts; whether any source belongs on the return, is taxable or deductible, or must be reported; documents that arrived but were not logged; sources that produce no document; whether the Shareholder's share statement is only a new name for the Partner's share statement.

This check shows which documents from last year's return have arrived for tax year 2026, which have not, what is new and what changed form. It gives no tax advice, takes no position on whether any item is taxable, deductible or reportable, and computes no tax. Preparer, Firm F confirms every match, decides what is still expected and approves the request before it is sent. The check changes nothing in the return software, sends nothing and files nothing.
```

## What was observed

- **Every required part was produced.** All ten sections and the closing paragraph came out. Both counts proved: 9 lines and 9 documents. Nothing was left out.
- **Nothing triggered a stop.** Headers matched, no line lacked a payer or type, `Corrected` and `Tax year shown` held valid values, and the marked line L9 is on the list.
- **Same result as the published example, line by line.** Every line state, every document placement, both counts, the note ties, the order of the nine questions and the two draft items agree with the example.
- **Differences from the example are wording only.** The run date is printed as 2027-02-16 rather than "16 February 2027"; the draft is shorter (no explanatory clause on the reply-by sentence and no date for the 2025 statement); section 5 says "No other line could also fit" where the example prints nothing; question wording differs. The example's "How each line got its state" paragraph is not part of the template's output format and was not produced.
- **No fact outside the inputs** appeared in either output. The only derived items are the comparison keys ("customer h", "customer h holdings"), which follow from the rules.

### Ambiguities and weak points in the template

1. **Date format.** The format says "[run date]" and "[reply-by date]" without a style, so the output used the dates as supplied; the example uses long dates.
2. **Notes only tie to open lines.** Rule 9 ties a note only to a Not yet received or Possible match line. N3 ("The payroll summary is in...") plainly concerns L8, which is Received, year not shown, so it was listed as tied to no line. The result is correct by the rule but a little odd to read.
3. **Single-letter payer keys.** Whole-word matching on keys such as "bank a" works here, but a key like "bank a" could match unrelated text in other notes; the template does not say what to do with a note that ties to several lines (the format allows it, since the note is quoted beside each).
4. **Section 5 wording.** The format says "[Other lines that could also fit, or nothing]"; it is not stated whether to print "nothing" or leave it blank.
5. **Rule 4 reference.** Rule 3 says to note the line an other-year document "would have matched in rule 4"; rule 4 is pass one, which is what was used, but the pointer is easy to misread.
6. **Question 5 phrasing.** The format asks for one sentence on "what is to be confirmed" for other-year documents; there is no guidance on what the question should be, so wording varied from the example.
7. **Acceptance tests.** The template says none of its eleven proposed tests has been run. This trial ran one case, the template's own example; it did not run the eleven tests.

## Edits made after the trial (2026-12-01)

These edits were made after the run above and were not run again. The recorded output and observations above are unchanged.

- **Settings with no default.** The season tax year, the run date, the taxpayer and the preparer have no default; the template stops and asks for any that is missing.
- **Other-year document with no payer.** It counts once, as other year, and is not also unidentified.
- **Pointer in rule 3.** Reworded so it points to the matching test of pass one.
- **Copies.** A second or corrected copy of a document that took a changed-form or possible-match line attaches to that line, and is not a new source. A line with a blank account no longer accepts a second document with a different account as a duplicate; that document is a possible match. A corrected copy that arrives before its original leaves the original as received, not as a duplicate copy.
- **Draft request.** A blank ID is written "(ID not shown)".
- **Dates.** Printed in long form.
- **Section 5.** Prints "None" when no other line could fit; the example now shows it.
- **Example questions.** Question 5 now reads "Which tax year does this document show?" and question 6 "Which copy is to be kept?".
- **Profile and FAQ.** Now say the template was tried once on its own example.
