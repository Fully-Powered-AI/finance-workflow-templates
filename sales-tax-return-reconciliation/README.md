# Sales tax return reconciliation

Tie the sales tax system's liability report to the ledger and sales register by jurisdiction, and list exempt sales with no certificate. Files nothing.

> [!TIP]
> **Missing a template that is not listed here, or want these customized for your organization? Reach out to us.** This is a template, made to be customized and deployed. FullyPowered AI customizes and builds AI workflows, connects them to your business systems, installs them in your agents and puts them in the hands of the people who own the work. [See Sales tax return reconciliation on our website](https://fullypowered.ai/workflows/sales-tax-return-reconciliation/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-sales-tax-return-reconciliation&from=gh-sales-tax-return-reconciliation). Not sure where to start? Email hello@fullypowered.ai and a person will answer.

**Quick start**

1. Read EXAMPLE.md to see what a good result looks like.
2. Copy all of TEMPLATE.md into your assistant, then give it your own inputs, or the sample ones from EXAMPLE.md.
3. Read what comes back. It marks what it checked and what is left for you.

*Workflow template · Finance and accounting · version 0.1.0 · [Workflows Directory](https://fullypowered.ai/workflows/sales-tax-return-reconciliation/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-sales-tax-return-reconciliation&from=gh-sales-tax-return-reconciliation)*

## The outcome

A sales and use tax system calculates tax on every invoice and produces the liability report the returns are prepared from. The books keep their own record of the same sales: the sales register and the sales tax payable account. Most months the three agree. The months they do not are the ones that matter: an invoice left uncommitted in the tax system, a posting keyed a few dollars short, a manual journal on the payable account with no sale behind it, an exempt sale whose certificate expired last spring.

This workflow template finds those before the return goes in. It first checks that the ledger detail adds up to the account's own balances, then sets the tax system, the register and the ledger side by side for each jurisdiction, for tax and for sales. Every difference is traced to the document that causes it, given one kind from a fixed list, and walked down to a remainder that is printed even when it is zero. Every exempt sale is checked against the certificate list by customer, state and date, and each one without a certificate on file is listed with its exempt amount. Every open point becomes one plain question for the person who can answer it.

It prepares and checks only. It computes no tax, sets or checks no rate, and says nothing about nexus, taxability or what to file. It gives no tax advice, posts nothing, changes no status in the tax system and files nothing. The controller, or the tax preparer, approves the reconciliation, and the person who files decides every adjustment.

## Who starts the work, and when

The bookkeeper or the tax preparer starts it once the period's sales are invoiced and posted, and before the returns for that period are prepared: monthly, quarterly or yearly, as the company files. It runs again after the answers come back, to see the open items clear.

The controller, or the tax preparer where they run the returns, approves the reconciliation. The person who files the returns decides every adjustment to a return; the controller decides every ledger entry. Whoever keeps exemption certificates answers the certificate questions.

## What they supply

- The liability or transaction report exported from your sales and use tax system for the period, one row per document and jurisdiction, with its taxable, exempt and tax amounts, exemption reason and status.
- **The ledger detail of the sales tax payable account,** for the period.
- **The sales or invoice register** for the period, with net sales and tax charged on each invoice and credit note.
- **The exemption certificate list,** from the tax system's certificate store or the list you keep: customer, state, certificate, issued and expiry dates.
- **Settings:** the period, the filing jurisdictions the person who files names, the payable account's opening and closing balances, whether returns follow tax collected or tax calculated, which statuses count as committed, a materiality figure, any exemption reasons your filer says need no certificate, and who prepares, approves, files and keeps certificates.

Each file has set column headers, and the template stops and asks if one does not match. It works from exports a person takes out of each system and never connects to the tax system, the accounting system or anything else. It never asks for a password or a login code.

## What comes out

One worksheet in a fixed order: the checks on each source; the reconciliation by jurisdiction, tax and sales, with every difference walked to its remainder; a proof that the payable account's closing balance is explained; what matched; the differences, each with its kind, its figures from every source and its evidence; jurisdictions in the files that the settings do not name; the exempt sales without a certificate on file; the questions in order; the adjustments that may be needed, written as questions with who decides each; and what the files could not show.

A good worksheet lets the approver follow every figure to a row in one of the files, and see in one line why each item sits where it does.

See the worked example in [EXAMPLE.md](EXAMPLE.md).

## Where it fits

- [Finance and accounting](https://fullypowered.ai/functions/finance-and-accounting/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-sales-tax-return-reconciliation&from=gh-sales-tax-return-reconciliation), which owns the sales tax payable account and the close the returns follow.
- [E-commerce and retail](https://fullypowered.ai/industries/ecommerce-and-retail/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-sales-tax-return-reconciliation&from=gh-sales-tax-return-reconciliation), where many small orders ship to many places and a few uncommitted or refunded orders are easy to miss.
- [Logistics and trade](https://fullypowered.ai/industries/logistics-and-trade/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-sales-tax-return-reconciliation&from=gh-sales-tax-return-reconciliation), where wholesale sales for resale lean on exemption certificates that expire on their own schedule.
- [Manufacturing](https://fullypowered.ai/industries/manufacturing/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-sales-tax-return-reconciliation&from=gh-sales-tax-return-reconciliation), where sales to distributors are often recorded as exempt and a missing certificate only surfaces at audit.
- [Consumer brands](https://fullypowered.ai/industries/consumer-brands/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-sales-tax-return-reconciliation&from=gh-sales-tax-return-reconciliation), where direct orders and wholesale accounts run through the same tax system and the same payable account.
- [Growth & scaling](https://fullypowered.ai/situations/growth-and-scaling/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-sales-tax-return-reconciliation&from=gh-sales-tax-return-reconciliation), when sales start reaching more jurisdictions and the returns multiply.
- [Established businesses](https://fullypowered.ai/situations/established-businesses/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-sales-tax-return-reconciliation&from=gh-sales-tax-return-reconciliation), where one person has always tied the returns by eye and the method should be on paper.

It stays apart from its neighbours. [Payroll register to ledger reconciliation](https://fullypowered.ai/workflows/payroll-register-to-ledger-reconciliation/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-sales-tax-return-reconciliation&from=gh-sales-tax-return-reconciliation) is the same kind of proof for payroll. [Client schedule to ledger reconciliation](https://fullypowered.ai/workflows/client-schedule-to-ledger-reconciliation/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-sales-tax-return-reconciliation&from=gh-sales-tax-return-reconciliation) ties a general subledger schedule to the trial balance, with no jurisdictions, tax system report or certificates. [Year-end tax packet for the accountant](https://fullypowered.ai/workflows/year-end-tax-packet-for-the-accountant/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-sales-tax-return-reconciliation&from=gh-sales-tax-return-reconciliation) gathers the year's income tax papers for the accountant and reads no tax system. This one ties a period's sales tax liability report to the books before the returns are filed.

## What has to change for your company

- **Your exports.** The column headers your sales and use tax system, accounting system and invoicing produce, and whether the tax report gives one row per document or one per local jurisdiction.
- **Your jurisdictions.** The filing jurisdictions your person who files names, and how ship-to states map to them.
- **Your liability column** and **your statuses:** whether returns follow tax collected or tax calculated, and which statuses count as committed.
- **Your materiality** and the exemption reasons your filer says need no certificate.
- **Your use tax:** whether use tax on purchases runs through the same report and payable account.
- **Your roles:** who prepares, who approves, who files and who keeps certificates.
- **Your platform.** It runs in ChatGPT, Claude, Copilot or Gemini, from files you supply. Decide which exports the assistant may read and where approved reconciliations are kept.

## What has been checked

FullyPowered AI wrote this workflow template. It was editorially reviewed on 1 December 2026. It was tried once on its example in Claude on 1 December 2026; the record is published with it. That run did not exercise the stop conditions, the decline rules, use tax rows, a customer with several certificates or the acceptance tests. Small edits were made after the run and were not run again. It has not yet been tested in a client environment. It has not yet been tested as a packaged version in ChatGPT, Claude, Copilot or Gemini.

Testing in your environment means running it on two or three past periods your approver has already tied by hand, plus hard cases written in advance, each with the expected result: an uncommitted invoice, an invoice missing from the ledger, a posting keyed short, a manual journal on the payable account, an exempt sale with an expired certificate, a jurisdiction the settings do not name. The approver compares every figure with the signed reconciliation before anyone relies on it. [Pilot acceptance-test preparation](https://fullypowered.ai/workflows/pilot-acceptance-test-preparation/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-sales-tax-return-reconciliation&from=gh-sales-tax-return-reconciliation) sets those cases up, and [what we test before we call an AI workflow ready](https://fullypowered.ai/insights/what-we-test-before-a-workflow-is-ready/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-sales-tax-return-reconciliation&from=gh-sales-tax-return-reconciliation) describes the record we keep.

- Written by FullyPowered AI.
- Sources and rights reviewed.
- Editorially reviewed on 1 December 2026.
- Package format checked by script on every release.
- Tried once on its example in Claude on 1 December 2026. The record is in [TRIAL.md](TRIAL.md).
- Not yet tested in a client environment.

## What is in this folder

- [TEMPLATE.md](TEMPLATE.md): the complete workflow template. Roles, inputs, the procedure, exceptions and stop conditions, the output format, a reviewer checklist, acceptance tests, the instructions for an AI assistant and what to customize.
- [EXAMPLE.md](EXAMPLE.md): a worked example.
- [TRIAL.md](TRIAL.md): what came out when the template was tried on its example.
- [SKILL.md](SKILL.md): the technical file, for AI products that load packaged instructions from a folder.
- [SOURCES.md](SOURCES.md): what the workflow template drew on, with licences.
- [LICENSE](LICENSE): MIT. Use it, change it, make it yours.

## Start using it

1. Read [EXAMPLE.md](EXAMPLE.md) to see what a good result looks like.
2. Open [TEMPLATE.md](TEMPLATE.md) and set every item under "What to customize" to your own rules, roles and limits.
3. Give your AI assistant the instruction block and the output format from the template, with your own limits in place of the ones the instructions leave open in square brackets. Paste them in as custom instructions in ChatGPT, Claude, Copilot or Gemini, or copy this whole folder into a product that loads `SKILL.md` packages. This folder stands alone; you do not need the rest of the repository.
4. Run it on past work first, using the reviewer checklist and acceptance tests in the template, before anyone relies on it.

## Related workflow templates

- [Payroll register to ledger reconciliation](../payroll-register-to-ledger-reconciliation/)
- [Client schedule to ledger reconciliation](https://fullypowered.ai/workflows/client-schedule-to-ledger-reconciliation/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-sales-tax-return-reconciliation&from=gh-sales-tax-return-reconciliation)
- [Year-end tax packet for the accountant](../year-end-tax-packet-for-the-accountant/)

## Make it yours

This workflow template is an example and a starting point. FullyPowered AI adapts it to how your company works, proves it on real work and rolls it out to the roles that use it. We can also build any other workflow for your company, including one that runs several steps, in a Workflow Sprint or a scoped implementation. [Talk with us](https://fullypowered.ai/contact/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-sales-tax-return-reconciliation&from=gh-sales-tax-return-reconciliation).
