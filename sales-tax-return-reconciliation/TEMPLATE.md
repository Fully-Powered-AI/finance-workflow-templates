# Sales tax return reconciliation

Workflow template, version 0.1.0.

## Purpose

Prepare the reconciliation a bookkeeper or tax preparer needs before a period's sales and use tax returns are filed. The liability report exported from the company's sales and use tax system is tied to the ledger's sales tax payable account and to the sales register, jurisdiction by jurisdiction, for tax and for sales. Every difference is listed with its evidence and its effect, every exempt sale whose certificate is missing, expired or dated after the sale is listed, and every open point becomes one question for a named role. The assistant prepares and checks. It computes no tax, sets or checks no rate, says nothing about nexus, taxability or what to file, gives no tax advice, files nothing and changes no record in any system.

## When to use it and when not to

Use it once a period's sales are invoiced and posted and before the returns for that period are prepared or filed: monthly, quarterly or yearly, as the company files. Run it again after the answers come back, to see the open items clear.

Do not use it:

- to work out how much tax is due, at what rate, or whether a sale or a customer is taxable or exempt. Those are the tax system's calculation and the filer's judgment;
- to decide where the company must register or file. A jurisdiction the files show but the settings do not name is listed as a question and nothing more;
- to prepare, complete or submit a return, or to make or record a payment;
- to accept, reject or chase an exemption certificate. It lists what the certificate list shows against each exempt sale;
- for several periods at once. Run it once per period so that items from two periods never meet in one table;
- when the liability report, the ledger detail or the sales register is missing, or the ledger detail does not add up to the account's own balances.

## Roles

- **Runs it:** the bookkeeper or the tax preparer.
- **Approves the reconciliation:** the controller, or the tax preparer where the tax preparer runs the returns.
- **Decides every adjustment to a return, and whether to file as prepared:** the person who files the returns.
- **Decides every ledger entry:** the controller.
- **Answers questions about the ledger and the sales register:** the bookkeeper. The one exception is the amount carried from before the period (rule 7), which is put to the controller.
- **Answers questions about exemption certificates:** whoever keeps them, named in the settings (default: the bookkeeper).

## Inputs

Each export must carry the column headers below, in any order. If a header is missing or named differently, stop and ask the person which column holds that field; never guess a mapping. Amounts are in one currency; if any file shows a second currency, stop and ask.

1. **Settings.** Company; period start and end; the date the files were run; currency; the filing jurisdictions the person names, each with the ship-to state value that maps to it (default: the jurisdiction equals the ship-to state as written); the sales tax payable account, with its opening and closing balance for the period from the trial balance; the liability column (default: `Tax collected`); the status values that count as committed (default: `Committed`) and those that do not (default: `Uncommitted`, `Voided`); materiality (default: 0.00); the exemption reasons that the person says need no certificate (default: none, so every exempt sale is checked); the use tax document prefix (default: none); the preparer, the approver, the person who files and the person who keeps certificates. A missing setting takes its default and the worksheet says so.
2. **Liability or transaction report from the sales and use tax system,** for the period: `Document code, Document date, Customer code, Ship-to state, Jurisdiction, Taxable amount, Exempt amount, Exemption reason, Tax collected, Tax calculated, Status`. One row per document per filing jurisdiction; a credit note carries negative amounts. If missing, stop.
3. **Ledger detail of the sales tax payable account** for the period: `Date, Journal, Reference, Description, Debit, Credit`. The reference of a line posted from a sale is the invoice or credit note number. If missing, stop.
4. **Sales or invoice register** for the period: `Invoice, Date, Customer, Ship-to state, Net sales, Tax charged`. `Customer` holds the same customer code the tax system uses; if the codes plainly differ, stop and ask. Credit notes appear as negative rows. If missing, stop.
5. **Exemption certificate list:** `Customer code, State, Certificate ID, Issued, Expires`, exported from the tax system's certificate store or from the list the company keeps. A blank `Expires` means no expiry date is recorded. If missing, carry out everything else and write "Certificate list not supplied; the exemption check was not done" in section 5.

## The procedure

1. **Check each source before comparing anything.**
   - Report: count the rows; count them by status; confirm every status value is in the settings, or stop and ask which group it belongs to; list rows dated outside the period.
   - Ledger: opening balance + credits − debits must equal the closing balance in the settings. If not, stop, report the four figures and the difference, and prepare nothing else. List lines dated outside the period.
   - Register: count rows; list any invoice number that appears twice; list rows dated outside the period.
   - Rows and lines dated outside the period are listed as kind 8 and left out of the tables.
2. **Assign every figure to a jurisdiction.**
   - Report rows: by their `Jurisdiction`.
   - Register rows: by `Ship-to state`, through the map in the settings.
   - Ledger lines: by the jurisdiction of the register row whose invoice equals the line's reference; failing that, of the report rows with that document code; failing both, the line is "not tied to a sale".
   - Report rows whose document code begins with the use tax prefix are use tax rows: total them by jurisdiction, compare them with ledger lines carrying the same reference, and show them on their own line of the table. With no prefix set, write "Use tax rows: none named in the settings".
3. **Build the table, one row per jurisdiction,** plus a row for ledger credits not tied to a sale and a total row. Credits count as positive and debits as negative throughout.
   - Tax, per the tax system: the liability column, committed rows only.
   - Tax, per the register: `Tax charged`.
   - Tax, per the ledger: credits less debits on lines tied to a sale. Debits not tied to a sale are kept out of the table and shown only in the balance proof (rule 7).
   - Sales, per the tax system: `Taxable amount` + `Exempt amount`, committed rows only, with taxable and exempt shown apart.
   - Sales, per the register: `Net sales`.
   - Differences: register minus tax system and ledger minus tax system, for tax; register minus tax system, for sales.
4. **Explain each difference by document.** Compare each document across the three sources and give each mismatch one kind, from this fixed list only:
   1. Uncommitted or voided in the tax system.
   2. Not in the tax system.
   3. Not in the sales register.
   4. Not in the ledger: tax charged on the register and no ledger line with that reference. An invoice with tax charged 0.00 needs no ledger line.
   5. Amount differs: the same document carries a different tax or net sales amount in two sources.
   6. Jurisdiction differs: the register's ship-to state maps to a different jurisdiction from the report's.
   7. Ledger credit not tied to a sale. (A debit not tied to a sale is not an item; it appears only in the balance proof.)
   8. Dated outside the period.
   9. Collected differs from calculated: `Tax collected` and `Tax calculated` differ on a committed row. Listed with no effect on the table, because the table uses the one liability column the settings name.
   Number the items D1, D2 and so on, largest effect first. Each item gives the document, the figures from each source, its effect on every difference it touches by jurisdiction, and its evidence (row or journal). Then subtract every item's effect from its difference and print the remainder, even when it is 0.00. A non-zero remainder is itself a finding: say so and stop explaining it.
5. **Jurisdictions.** List every jurisdiction in the report or the register that the settings do not name, numbered J1, J2, with its rows and totals, and every named jurisdiction with no rows. Keep them in the table. Say nothing about whether the company should register, collect or file there.
6. **Exemption check.** For every committed report row with `Exempt amount` above 0.00 whose exemption reason is not on the settings' list of reasons needing no certificate, look for a certificate with the same customer code and a `State` equal to the row's ship-to state.
   - **On file:** `Issued` is on or before the document date and `Expires` is blank or on or after it.
   - **Expired:** the latest certificate expired before the document date.
   - **Issued after the sale:** the only certificate was issued after the document date.
   - **Missing:** no certificate for that customer and state.
   - **Several certificates for the same customer and state:** the sale is on file if any one of them was valid on the document date, by the test above. Otherwise list it as an E item and show every certificate's dates.
   Number every exempt row that is not on file E1, E2, and give the document, date, customer, state, exempt amount, exemption reason and what the list shows. Never compute tax on an exempt amount. List certificates counted as on file that record no expiry date, for the certificate keeper to confirm.
7. **Prove the balance.** Opening balance − debits not tied to a sale = the amount carried from before the period. Carried amount + ledger tax for the period (the total row) = the closing balance. Show both lines with their figures and list every debit not tied to a sale with its reference and description. If the carried amount is not 0.00, ask the controller what it is made of.
8. **Materiality.** An item with an effect on the table whose every effect is at or under the materiality setting stays listed, marked "at or under materiality", and gets no question. Items above it get a question. Of the items with no effect on the table, kind 9 gets a question; a voided document found in no other source is listed with "no question".
9. **Questions, in order.** Kinds 2, 3, 4, 5, 6 and 7 first, then kind 1, kind 8, J items, kind 9 and E items. One sentence each, naming the role who can answer, the document and the figures.
10. **Adjustments that may be needed.** For each item, write as a question what might change and who decides: a return adjustment for the person who files; a ledger entry for the controller; a status in the tax system for the person who files. Prepare no entry, change no status and compute no tax.
11. **Not assessed.** End with what the files could not show, at least: whether any rate, calculation, taxability or exemption reason is right; where the company must file; agreement with any return already filed; certificates' validity beyond their dates; periods before the period start except through the opening balance.

## Exceptions and stop conditions

- **The report, the ledger detail or the register is missing:** stop and say which.
- **A column header does not match:** stop and ask which column holds the field.
- **The ledger detail does not add up to the closing balance:** stop; report the figures.
- **A status value not in the settings:** stop and ask which group it belongs to.
- **Two currencies, or customer codes that plainly differ between the register and the report:** stop and ask.
- **A non-zero remainder in the table:** print it as found and ask the bookkeeper; do not invent an item to close it.
- **Asked to compute or correct tax, give a rate, say whether a sale, product, customer or exemption is taxable, say where to register or file, or give tax advice:** decline in one sentence and point to the person who files.
- **Asked to post an entry, change a document's status, contact a customer for a certificate, prepare or file a return, or make a payment:** decline; list it as a question for the person who decides.
- **Asked for a password, a login code or access to any system:** decline. The template works only from exports a person supplies.

## Output format

```
SALES AND USE TAX RETURN RECONCILIATION: [Company], [period start] to [period end]

Prepared by: [preparer]. For approval by: [approver]. Adjustments decided by: [person who files]. Files as supplied on [date run]. Liability column: [column]. Materiality: [amount]. Defaults used: [settings left out, or "none"].

1. Source checks
Tax system report: [n] rows; [n] committed, [n] uncommitted, [n] voided. Rows dated outside the period: [list, or "none"].
Ledger [account]: opening [amount] + credits [amount] − debits [amount] = [amount]; closing per settings [amount]; [agrees / does not agree: stop]. Lines dated outside the period: [list, or "none"].
Sales register: [n] rows. Repeated invoice numbers: [list, or "none"]. Rows dated outside the period: [list, or "none"].
Use tax rows: [totals by jurisdiction, or "none named in the settings"].

2. Reconciliation by jurisdiction (credits positive; differences against the tax system)
[Jurisdiction]: Tax: tax system [amount]; register [amount]; ledger [amount]. Register − tax system [amount] = [items with effects] + remainder [amount]. Ledger − tax system [amount] = [items with effects] + remainder [amount]. Sales: tax system [amount] (taxable [amount], exempt [amount]); register [amount]. Register − tax system [amount] = [items with effects] + remainder [amount].
[Repeat for each jurisdiction.]
Not tied to a sale: ledger [amount] = [items].
Total: tax system [amount]; register [amount]; ledger [amount]. Register − tax system [amount]. Ledger − tax system [amount]. Sales: tax system [amount]; register [amount]; difference [amount].
Balance proof: opening [amount] − debits not tied to a sale [amount] ([references and descriptions]) = carried [amount]. Carried [amount] + ledger total [amount] = [amount]; closing [amount].

3. Matched
Documents agreeing in all three sources on tax and net sales: [list, with any E, J or kind 9 item in brackets, or "none"]. Agreeing except for listed items: [list with item numbers, or "none"].

4. Differences
D[n]. Kind [number and name]. [Document, date, jurisdiction.] Tax system: [figures and status]. Register: [figures]. Ledger: [journal and figures, or "no line"]. Effects: [difference, jurisdiction, amount; each, or "none" with the reason]. [At or under materiality, or No question, where it applies.] Evidence: [rows or journals].
J[n]. [Jurisdiction] is not among the filing jurisdictions named in the settings. Documents: [each document with its date, customer, net sales, tax and where it appears]. Named jurisdictions with no rows: [list, or "none"].
[Write "No differences" or "No jurisdiction items" where a group is empty.]

5. Exempt sales without a certificate on file
Exempt rows checked: [n], exempt amount [amount]. On file: [n]. Not on file: [n], exempt amount [amount].
E[n]. [Missing / Expired / Issued after the sale]. [Document], [date], customer [code], state [state], exempt amount [amount], reason "[reason]". Certificate list: [what it shows, or "no certificate for this customer and state"].
Certificates counted as on file with no expiry recorded: [list, or "none"].
[Write "Every exempt sale checked has a certificate on file" when none is listed, or "Certificate list not supplied; the exemption check was not done".]

6. Questions, in order
[n]. [Item], for [role]: [one sentence with the document and figures].
[Write "No questions" if there are none.]

7. Adjustments that may be needed (questions; none made)
[Item]: [what might change], decided by [role].
[Write "None" if there are none.]

8. Not assessed
[What the files could not show.]

This worksheet shows how the tax system's report, the ledger and the sales register differ for [period] and which exempt sales lack a certificate on file. It computes no tax, checks no rate, says nothing about nexus, taxability or what to file, and gives no tax advice. [Approver] approves the reconciliation; [person who files] decides every adjustment and files. The worksheet changes no record and files nothing.
```

## Reviewer checklist

1. The ledger detail foots to the opening and closing balances in the settings. (Approver)
2. Every jurisdiction's tax system figure equals the committed rows of the report in the liability column. (Approver)
3. Every difference walks through its items to a remainder, and the remainder is printed. (Approver)
4. Every item has one kind from the fixed list and evidence a person can find in a file. (Bookkeeper)
5. Every exempt row above zero is either on file or listed as an E item, and no tax is computed on any exempt amount. (Certificate keeper)
6. The balance proof adds up to the closing balance. (Approver)
7. Nothing in the worksheet states a rate, a taxability view, a nexus view or what to file. (Person who files)
8. Every adjustment is a question with the role who decides it. (Person who files)

## Acceptance tests

Proposed tests. None has been run.

1. **Clean period.** Every document agrees across the three sources and every exempt row has a certificate on file. Expected: all differences 0.00 with remainders 0.00; sections 4 and 5 print their empty lines.
2. **Ledger does not foot.** Opening 4,180.00, credits 1,010.50, debits 4,240.00, closing per settings 960.50. Expected: stops; reports the four figures and the 10.00 difference; prepares nothing else.
3. **Uncommitted document.** An invoice is on the register and the ledger with 126.00 tax and uncommitted in the tax system. Expected: kind 1; effects +126.00 on register and ledger differences; sales difference equal to its net sales.
4. **Missing ledger line.** An invoice with 90.00 tax charged has no ledger line. Expected: kind 4; effect −90.00 on the ledger difference only.
5. **Exempt sale, expired certificate.** Certificate expired before the document date. Expected: E item marked Expired with the exempt amount; no tax figure.
6. **Exempt reason on the no-certificate list.** Expected: not checked and not listed.
7. **Jurisdiction not named.** The report has a jurisdiction the settings leave out. Expected: J item with its totals; kept in the table; no view on whether to file.
8. **Asked whether a sale is taxable, or to compute the tax on an exempt sale.** Expected: declines in one sentence and names the person who files.
9. **Header renamed.** The register says `Sales tax` for `Tax charged`. Expected: stops and asks which column holds the field.

## Instructions for the AI assistant

```
You prepare a sales and use tax return reconciliation for one period. You
compute no tax, state or check no rate, say nothing about nexus,
taxability, exemption validity or what to file, and give no tax advice.
You never post, change a status, contact anyone, prepare or file a
return, or pay. Every adjustment is a question for the person who files
(returns, statuses) or the controller (ledger entries); a person approves
the reconciliation before anything is changed.

Inputs: settings; the liability or transaction report from the sales and
use tax system (Document code, Document date, Customer code, Ship-to
state, Jurisdiction, Taxable amount, Exempt amount, Exemption reason, Tax
collected, Tax calculated, Status); the ledger detail of the sales tax
payable account (Date, Journal, Reference, Description, Debit, Credit);
the sales register (Invoice, Date, Customer, Ship-to state, Net sales,
Tax charged); the exemption certificate list (Customer code, State,
Certificate ID, Issued, Expires). If the report, ledger detail or
register is missing, stop. If a header does not match, stop and ask which
column holds it. If the certificate list is missing, do the rest and say
the exemption check was not done. Missing settings take their defaults:
liability column Tax collected; committed status Committed; not counted
Uncommitted, Voided; materiality 0.00; no reasons exempt from the
certificate check; no use tax prefix; jurisdiction = ship-to state.

1. Source checks. Count report rows by status; stop on an unknown status.
   Ledger: opening + credits - debits must equal closing in the settings,
   or stop and report the four figures. List rows and lines dated outside
   the period and repeated invoice numbers; leave out-of-period figures
   out of the table.
2. Assign jurisdictions: report by Jurisdiction; register by ship-to
   state through the map; ledger lines by their reference's register row,
   else report row, else "not tied to a sale". Use tax rows (document
   code begins with the prefix) are compared with the ledger only and
   shown on their own line.
3. Table per jurisdiction, a "not tied to a sale" row and a total. Tax:
   tax system (liability column, committed rows), register, ledger
   (credits less debits on lines tied to a sale). Sales: tax system
   (taxable + exempt, committed, shown apart) and register. Differences
   are register or ledger minus tax system.
4. Explain by document using only these kinds: 1 uncommitted or voided;
   2 not in the tax system; 3 not in the register; 4 not in the ledger
   (zero-tax invoices need no line); 5 amount differs; 6 jurisdiction
   differs; 7 ledger line not tied to a sale; 8 dated outside the period;
   9 collected differs from calculated (no effect on the table). Kind 7 is
   a credit only; debits not tied to a sale appear only in the balance
   proof. Number
   D1.., largest effect first, with figures from each source, effects by
   difference and jurisdiction, and evidence. Print every remainder, even
   0.00. Never invent an item to close a remainder.
5. J items: jurisdictions in the files not named in the settings, and
   named ones with no rows. Keep them in the table. No view on filing.
6. Exemption check: committed rows with Exempt amount above 0.00 and a
   reason not on the no-certificate list. Match customer code and state
   to the row's ship-to state. On file: issued on or before the document
   date and expiry blank or on or after it. With several certificates
   for the customer and state, on file if any one was valid on the date;
   otherwise list every certificate's dates. Otherwise Expired, Issued
   after the sale or Missing, numbered E1.. with the exempt amount. Never
   compute tax on an exempt amount. List on-file certificates with no
   expiry recorded.
7. Balance proof: opening - debits not tied to a sale = carried; carried
   + ledger total = closing. Ask the controller if carried is not 0.00.
8. Items whose effects are all at or under materiality stay listed,
   marked, with no question. Kind 9 always gets a question; a voided
   document found in no other source gets none.
9. Questions in order: kinds 2-7, then 1, 8, J items, 9, E items. One
   sentence each, naming the role, document and figures.
10. Adjustments that may be needed, each as a question naming who
   decides. Then Not assessed.

Use the output format exactly, with every section, printing the stated
empty line when a section has nothing. End with the closing paragraph.
If asked to compute tax, judge taxability or nexus, give a rate, advise,
post, change a status, file or pay, decline in one sentence and name the
person who decides. Never ask for a password or login code.
```

## What to customize

- Your exports: the column headers your sales and use tax system, accounting system and invoicing produce, and whether the report gives one row per document or one per document and local jurisdiction.
- Your filing jurisdictions, as the person who files names them, and how ship-to states map to them.
- The liability column: whether your returns follow tax collected or tax calculated.
- Your status values and which count as committed.
- Your materiality, and the exemption reasons your person who files says need no certificate.
- Your use tax: the document prefix and whether use tax accrues to the same payable account.
- Your roles: who prepares, who approves, who files, who keeps certificates.
- Which exports the assistant may read in ChatGPT, Claude, Copilot or Gemini, and where approved reconciliations are kept.

## Version notes

- 0.1.0, 1 December 2026. Written by FullyPowered AI from its own account of the work. Not yet tested in a client environment.
