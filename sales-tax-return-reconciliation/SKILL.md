---
name: "sales-tax-return-reconciliation"
description: "Prepare the reconciliation a bookkeeper or tax preparer needs before a period's sales and use tax returns are filed. The liability report exported from the company's sales and use tax system is tied to the ledger's sales tax payable account and to the sales register, jurisdiction by jurisdiction, for tax and for sales. Every difference is listed with its evidence and its effect, every exempt sale whose certificate is missing, expired or dated after the sale is listed, and every open point becomes one question for a named role. The assistant prepares and checks. It computes no tax, sets or checks no rate, says nothing about nexus, taxability or what to file, gives no tax advice, files nothing and changes no record in any system."
license: "MIT"
metadata:
  version: "0.1.0"
  publisher: "FullyPowered AI"
  template: "Sales tax return reconciliation"
---

# Sales tax return reconciliation

This is the technical file for a FullyPowered workflow template. It carries the instructions an AI product follows. The complete template, with roles, inputs, exceptions, the reviewer checklist, acceptance tests and what to customize, is in [TEMPLATE.md](TEMPLATE.md). A worked example is in [EXAMPLE.md](EXAMPLE.md).

## Instructions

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

## Before relying on it

Decide every item under "What to customize" in TEMPLATE.md and set the limits the instructions in this file leave open, written in square brackets such as [N], to your own. Then run the acceptance tests in TEMPLATE.md on past work. A person starts this work, supplies the inputs and decides what happens with the result.
