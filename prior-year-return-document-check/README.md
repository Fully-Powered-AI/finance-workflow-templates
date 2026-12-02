# Prior-year return document check

Set last year's return from your tax software against this season's documents: missing by payer, new sources, changed forms, a request held for approval.

> [!TIP]
> **Missing a template that is not listed here, or want these customized for your organization? Reach out to us.** This is a template, made to be customized and deployed. FullyPowered AI customizes and builds AI workflows, connects them to your business systems, installs them in your agents and puts them in the hands of the people who own the work. [See Prior-year return document check on our website](https://fullypowered.ai/workflows/prior-year-return-document-check/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-prior-year-return-document-check&from=gh-prior-year-return-document-check). Not sure where to start? Email hello@fullypowered.ai and a person will answer.

**Quick start**

1. Read EXAMPLE.md to see what a good result looks like.
2. Copy all of TEMPLATE.md into your assistant, then give it your own inputs, or the sample ones from EXAMPLE.md.
3. Read what comes back. It marks what it checked and what is left for you.

*Workflow template · Finance and accounting · version 0.1.0 · [Workflows Directory](https://fullypowered.ai/workflows/prior-year-return-document-check/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-prior-year-return-document-check&from=gh-prior-year-return-document-check)*

## The outcome

Last year's return is the best checklist a preparer has. Every payer, account and statement it drew on is likely to send something again, and most do. The ones that matter are the exceptions: a bank statement that never came, a lender that sent last year's statement a second time, a payer that changed its name, an investment that now sends a different form, a new account nobody mentioned.

This workflow template finds those while there is still time to ask. It takes last year's list of payers, documents, forms and schedules, as your tax return preparation software exports or prints it, and sets it beside the log of documents that have arrived this season. It matches them by fixed rules: payer, the last four digits of the payer's ID, document type, account and tax year. Every line of last year's list ends in exactly one state, and every document that arrived is accounted for exactly once, with a count that proves nothing fell out. A document for the wrong year never counts as received, and a payer that only looks like last year's is a possible match for you to confirm, never a match.

The result is a missing-documents list by payer, the new sources that have appeared this year, the documents that changed form, the points to confirm, and a short request for the person who must supply the missing items. The request is a draft. Nothing is sent until the preparer approves it.

It prepares and checks only. It gives no tax advice, takes no position on whether any item is taxable, deductible or reportable, reads no amounts, computes no tax, changes nothing in the return software and files nothing.

## Who starts the work, and when

The preparer starts it once a client's documents have begun to arrive, and runs it again after each new batch until nothing is missing. At an accounting firm that is the preparer or the associate working the return; for a business preparing its own return, it is the owner or the bookkeeper, in a do-it-yourself return program.

The preparer confirms every match, decides what is still expected and approves the request before anyone sends it. Where the firm has a reviewer, the reviewer reads the check. Where the owner prepares the return, the owner holds each of those roles.

## What they supply

- Last year's return, exported or printed from your tax return preparation software: its list of income sources, payers, documents, forms and schedules, or the return itself, from which the assistant first lists them for you to confirm.
- **The documents received this season,** one row each: when it arrived, the payer, the last four digits of the payer's ID, the document type, the tax year it shows, the account, and whether it is marked corrected.
- **Notes from the person who supplies documents,** if any: pasted messages or call notes, such as "we closed that account in June".
- **Settings:** the season's tax year, the run date, the reply-by date, who prepares and reviews, whether the request goes to one person (a firm's client contact) or one per payer (an owner gathering their own documents), the name endings to ignore when comparing payers, and any lines of last year's list you already know will not recur.

Each list has set column headers, and the template stops and asks if one does not match. It works from what every return preparation program can export or print, including a program a business owner uses for their own return, and never connects to the software or to anything else. It uses only the last four digits of any ID, and never asks for a full identification number, a password or a login code.

## What comes out

One check in a fixed order: the source checks; every line of last year's list, one by one, with its state and a count that adds up; the missing documents, grouped by payer, with any note quoted beside them; the new sources this year; the documents that changed form; the points to confirm, such as possible matches, documents that show no year or the wrong year, corrected copies and documents with no payer; a count that accounts for every document received; the questions for the preparer in order; the drafted request, marked as not sent, with what was left out of it and why; and what the check could not show.

A good check lets the preparer see in one line why each document sits where it does, and send the request knowing it asks only for what is really outstanding.

See the worked example in [EXAMPLE.md](EXAMPLE.md).

## Where it fits

- [Finance and accounting](https://fullypowered.ai/functions/finance-and-accounting/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-prior-year-return-document-check&from=gh-prior-year-return-document-check), which gathers the year's documents before a business return can be prepared.
- [Professional services](https://fullypowered.ai/industries/professional-services/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-prior-year-return-document-check&from=gh-prior-year-return-document-check), where an accounting firm works through dozens of business returns each season and every client's documents arrive in pieces.
- [Real estate](https://fullypowered.ai/industries/real-estate/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-prior-year-return-document-check&from=gh-prior-year-return-document-check), where each property brings its own lender, tax office and management statements, and one missing statement holds up the return.
- [Local and consumer services](https://fullypowered.ai/industries/local-and-consumer-services/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-prior-year-return-document-check&from=gh-prior-year-return-document-check), where the owner often prepares the business's own return and gathers every statement alone.
- [Established businesses](https://fullypowered.ai/situations/established-businesses/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-prior-year-return-document-check&from=gh-prior-year-return-document-check), where the season's document list lives in one person's memory and should live on a page.
- [Growth & scaling](https://fullypowered.ai/situations/growth-and-scaling/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-prior-year-return-document-check&from=gh-prior-year-return-document-check), when new accounts, platforms and investments appear faster than anyone remembers to mention them.

It stays apart from its neighbours. [Client document request tracker](https://fullypowered.ai/workflows/client-document-request-tracker/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-prior-year-return-document-check&from=gh-prior-year-return-document-check) keeps an engagement's own request list up to date, item by item, and reads no tax software. [Year-end tax packet for the accountant](https://fullypowered.ai/workflows/year-end-tax-packet-for-the-accountant/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-prior-year-return-document-check&from=gh-prior-year-return-document-check) is the business's handover to its accountant, built from the closed books. [Sales tax return reconciliation](https://fullypowered.ai/workflows/sales-tax-return-reconciliation/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-prior-year-return-document-check&from=gh-prior-year-return-document-check) ties a sales tax report to the ledger. This one starts from last year's return in the tax return preparation software and asks what has not yet come back.

## What has to change for your company

- **Your export.** The report your tax return preparation software produces from last year's return, and its column names, or the habit of listing sources from the printed return.
- **Your intake log.** Who logs each document as it arrives, and the column names you use.
- **Your payer names.** The name endings your payers carry, so that the same payer under a slightly different name still matches.
- **Your request.** One request to a client contact, or one per payer; your reply-by date, greeting and sign-off.
- **Your roles.** Who prepares, who reviews, and who approves and sends the request.
- **Your platform.** It runs in ChatGPT, Claude, Copilot or Gemini, from lists you supply. Decide which lists the assistant may read and where approved checks are kept.

## What has been checked

FullyPowered AI wrote this workflow template. It was editorially reviewed on 1 December 2026. It was tried once in Claude on its own example on 1 December 2026; the record is published with it, and lists the small edits made afterward that have not been run again. That one run did not exercise the eleven proposed acceptance tests or any input other than the example. It has not yet been tested in a client environment. It has not yet been tested as a packaged version in ChatGPT, Claude, Copilot or Gemini.

Testing in your environment means running it on last season's documents for two or three returns your preparer remembers, plus hard cases written in advance, each with the expected result: a statement for the wrong year, a payer whose name changed, a corrected copy after the original, two identical lines on last year's list, a new account at a known bank, a list with a renamed column, and a request to say whether a new source is taxable. The preparer checks every state against the documents before anyone relies on the check. [Pilot acceptance-test preparation](https://fullypowered.ai/workflows/pilot-acceptance-test-preparation/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-prior-year-return-document-check&from=gh-prior-year-return-document-check) sets those cases up, and [what we test before we call an AI workflow ready](https://fullypowered.ai/insights/what-we-test-before-a-workflow-is-ready/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-prior-year-return-document-check&from=gh-prior-year-return-document-check) describes the record we keep.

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

- [Client document request tracker](https://fullypowered.ai/workflows/client-document-request-tracker/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-prior-year-return-document-check&from=gh-prior-year-return-document-check)
- [Year-end tax packet for the accountant](../year-end-tax-packet-for-the-accountant/)
- [Sales tax return reconciliation](../sales-tax-return-reconciliation/)

## Make it yours

This workflow template is an example and a starting point. FullyPowered AI adapts it to how your company works, proves it on real work and rolls it out to the roles that use it. We can also build any other workflow for your company, including one that runs several steps, in a Workflow Sprint or a scoped implementation. [Talk with us](https://fullypowered.ai/contact/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-prior-year-return-document-check&from=gh-prior-year-return-document-check).
