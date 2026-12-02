# Sales tax return reconciliation: tried once on its own example

- **Product:** Claude, run in Claude Code
- **Model:** Claude Sonnet 5.5 (model ID `claude-sonnet-5-5`)
- **Date:** 2026-12-01

The inputs are the template's own example: illustrative sample inputs for Company K, October 2026. No client data was used.

## Inputs used

The five inputs in `public/example.md`, under "The inputs": the settings, the tax system report (12 rows), the ledger detail of 2300 Sales tax payable (9 lines), the sales register (11 rows) and the exemption certificate list (2 certificates). The example's output was not read until after the worksheet below was produced.

## What came out

The worksheet was produced in full, with all eight sections and the closing paragraph. No stop condition was met: the ledger foots (4,180.00 + 1,010.50 − 4,240.00 = 950.50, equal to the closing balance), every status value is in the settings, headers all matched, and there was one currency.

Substantial parts of the output:

- **Source checks.** Report: 12 rows, 10 committed, 1 uncommitted (INV-5104), 1 voided (INV-5110). No rows or lines outside the period, no repeated invoice numbers. Use tax rows: none named in the settings.
- **Table.** Tax per tax system, register and ledger: SA 644.00, 770.00, 761.00; SB 222.00, 222.00, 132.00; SC 54.00, 54.00, 54.00; ledger credits not tied to a sale 3.50. Total 920.00, 1,046.00, 950.50. Sales per tax system 22,500.00 (taxable 13,800.00, exempt 8,700.00), register 24,300.00, difference 1,800.00.
- **Balance proof.** Opening 4,180.00 − debits not tied to a sale 4,180.00 (J-3260, September return payment) = carried 0.00. Carried 0.00 + ledger total 950.50 = 950.50, which equals the closing balance.
- **Differences.** INV-5104 uncommitted, effects +126.00 tax and +1,800.00 sales on the register and +126.00 on the ledger, SA. INV-5107 not in the ledger, −90.00, SB. INV-5106 ledger 145.00 against 154.00, −9.00, SA. MJ-1031 rounding adjustment, ledger line not tied to a sale, +3.50. INV-5109 collected 210.00 against calculated 216.00, no effect on the table. INV-5110 voided, in no other source, no question. All remainders printed as 0.00.
- **Jurisdiction item.** J1: SC is not among the named filing jurisdictions; kept in the table; no view on filing.
- **Exempt sales.** 3 rows checked, 8,700.00. INV-5102 on file. E1 INV-5105 Expired (certificate expired 14 June 2026). E2 INV-5111 Missing. No on-file certificate lacks an expiry date.
- **Questions and adjustments.** Eight questions in the stated order, each naming a role. Adjustments written as questions only, none made. Carried amount was 0.00, so no question to the controller on it.

## What was observed

Compared with the published example, the figures, the jurisdiction table, the remainders, the balance proof, the kinds assigned, the E items and the J item all agree. No figure in either output is absent from the inputs; the example's closing paragraph of arithmetic traces to the inputs. Every item in the reviewer checklist was met.

Differences from the published example, all matters of choice the template leaves open:

1. **Order of the no-effect items.** I numbered the kind 9 item (INV-5109) D5 and the voided document (INV-5110) D6. The example has them the other way round. The template says "largest effect first" but does not say how to order items with no effect.
2. **Who is asked about D4 (MJ-1031) and D1 (INV-5104).** I addressed the unsupported rounding line to the bookkeeper, who "answers questions about the ledger", and the uncommitted invoice to the bookkeeper first. The example asks the controller and the tax preparer. The roles list supports either reading.
3. **The 4,180.00 debit (RET-SEP).** It is a ledger line not tied to a sale, so kind 7 could apply, but the procedure says such debits are shown only in the balance proof. I did not number it as a D item, as in the example. The template does not say outright whether it is one.
4. **Ordering "largest effect first".** It is unclear whether size is measured on tax or on sales. INV-5104 comes first either way here.
5. **Wording of questions and adjustments.** Mine differ in words from the example's, as expected.

Ambiguities and weak points in the template:

- The three points above (items with no effect, the kind of a debit not tied to a sale, and the measure for "largest effect").
- Section 3 asks for "Agreeing except for listed items". It does not say whether a document that matches in all three sources but carries a kind 9 item (INV-5109) is listed as agreeing in all three sources or as agreeing except for listed items. I put it in the first list, in brackets, which the format's note allows.
- The format's Section 2 line reads "[items with effects] + remainder", but does not say how to write the not-tied-to-a-sale line when a jurisdiction is also a J item. I wrote "SC (J1)".
- Only one instruction block's rule on whom to ask about a status question is given ("the person who files decides"), but not who answers questions about why a document is uncommitted. This is the cause of difference 2.

Nothing in the template made me stop. I was not asked to compute tax or judge taxability, so the decline rules were not exercised, and the acceptance tests were not run.

## Note added 2026-12-01, after the run

After this run, an independent review led to small edits: the example no longer names the certificate in the "On file" line of section 5; kind 7 is narrowed to credits not tied to a sale; a rule was added for a customer with several certificates; the roles list and rule 7 now agree that the controller is asked about the carried amount; and wording in the profile and facts was corrected. These edits were made afterwards and were not run again. The recorded output and observations above are unchanged.
