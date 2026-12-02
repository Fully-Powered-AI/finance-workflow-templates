# Forecast accuracy review

Compare saved forecasts with actuals at each close: misses by line and period, lines always high or low, and assumptions recorded on the largest.

> [!TIP]
> **Missing a template that is not listed here, or want these customized for your organization? Reach out to us.** This is a template, made to be customized and deployed. FullyPowered AI customizes and builds AI workflows, connects them to your business systems, installs them in your agents and puts them in the hands of the people who own the work. [See Forecast accuracy review on our website](https://fullypowered.ai/workflows/forecast-accuracy-review/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-forecast-accuracy-review&from=gh-finance-forecast-accuracy-review). Not sure where to start? Email hello@fullypowered.ai and a person will answer.

**Quick start**

1. Read EXAMPLE.md to see what a good result looks like.
2. Copy all of TEMPLATE.md into your assistant, then give it your own inputs, or the sample ones from EXAMPLE.md.
3. Read what comes back. It marks what it checked and what is left for you.

*Workflow template · Finance and accounting · version 0.1.0 · [Workflows Directory](https://fullypowered.ai/workflows/forecast-accuracy-review/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-forecast-accuracy-review&from=gh-finance-forecast-accuracy-review)*

## The outcome

Every forecast rests on assumptions: a client pays in thirty days, a project winds down, headcount holds. Once a period closes, those recorded assumptions are rarely set beside what actually happened. A line can come in high month after month without anyone putting its misses side by side.

This workflow template closes that loop. At each period close it sets the forecast you saved before the period began beside what actually happened, line by line, and shows the miss on every line. Across the last several periods it picks out the lines that were forecast high every time, or low every time. For each of the largest misses it quotes the assumption the forecast recorded, word for word, beside what the newest version still says, and turns it into one plain question for the person who owns that line.

It compares figures already in the two exports and nothing more. It makes no forecast of its own, proposes no figure, judges no assumption and says nothing about why a miss happened. It changes nothing in the planning tool, posts nothing and sends nothing. The forecast owner decides what, if anything, changes in the next version.

## Who starts the work, and when

The forecast owner, usually the finance lead or a planning analyst, starts it once a period's actuals are final enough to report: at month end for a monthly plan, or each week for a weekly cash forecast. A bookkeeper can prepare it for them.

The forecast owner reads the review, decides which questions go to which line owners, and decides every change to the forecast. Each line owner answers for their own line.

## What they supply

- **The forecast export** from your planning, budgeting or cash flow forecasting tool: every saved version the review needs, one row per version, period and line, with the date the version was made, the category, the forecast amount and the assumption note. If your tool keeps no version history, the exports you saved each period, combined into one file with each one's version name and the date it was saved, will do.
- **The actuals export** for the same lines and periods, from your accounting system or the forecasting tool's own actuals view.
- **Settings:** the periods reviewed, how many periods make the window, the materiality amount and percentage, who owns each line, and a line map where the forecast and the books name a line differently.

Each file has set column headers, and the template stops and asks if one does not match. It works from exports a person takes out of each system and never connects to the planning tool, the accounting system or anything else. It never asks for a password or a login code.

## What comes out

One review in a fixed order: the checks on both files and which version was used for each period; the misses by line for each period reviewed, with totals by category; the misses by period across the window; the lines always high, always low, mixed or exact, or with too few periods to judge; the largest misses, each with its recorded assumption and what the newest version says; every pair that could not be compared and why; the questions for line owners; and a row check showing every row of both files accounted for.

A blank figure is never read as zero, and a version made after a period began is never used to judge it. A good review lets the forecast owner trace every miss to one row in each file, or, where repeated rows were added together, to the rows that were added.

See the worked example in [EXAMPLE.md](EXAMPLE.md).

## Where it fits

- [Finance and accounting](https://fullypowered.ai/functions/finance-and-accounting/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-forecast-accuracy-review&from=gh-finance-forecast-accuracy-review), which owns the forecast and the close it is checked against.
- [Analytics and reporting](https://fullypowered.ai/functions/analytics-and-reporting/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-forecast-accuracy-review&from=gh-finance-forecast-accuracy-review), where the monthly management pack reports how the forecast compared with what happened.
- [Professional services](https://fullypowered.ai/industries/professional-services/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-forecast-accuracy-review&from=gh-finance-forecast-accuracy-review), where the review sets each client's forecast receipts against what was received, period by period, beside the payment terms recorded for that client.
- [Manufacturing](https://fullypowered.ai/industries/manufacturing/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-forecast-accuracy-review&from=gh-finance-forecast-accuracy-review), where the review shows how far each material and overtime cost line missed in each period, with the line's owner and the assumption recorded for it.
- [Construction](https://fullypowered.ai/industries/construction/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-forecast-accuracy-review&from=gh-finance-forecast-accuracy-review), where the review sets each large job's forecast receipts against what arrived, period by period, beside the timing assumption recorded for each job.
- [E-commerce and retail](https://fullypowered.ai/industries/ecommerce-and-retail/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-forecast-accuracy-review&from=gh-finance-forecast-accuracy-review), where the review shows which sales and stock purchase lines missed in the same direction across the window, by how much, and the assumption each version recorded for them.
- [Growth & scaling](https://fullypowered.ai/situations/growth-and-scaling/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-forecast-accuracy-review&from=gh-finance-forecast-accuracy-review), when the forecast starts backing hiring and spending decisions.
- [Private equity & portfolios](https://fullypowered.ai/situations/private-equity-and-portfolios/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-forecast-accuracy-review&from=gh-finance-forecast-accuracy-review), where a portfolio company's owners ask how reliable its forecast has been.

It stays apart from its neighbours. [Budget-versus-actual variance commentary](https://fullypowered.ai/workflows/budget-versus-actual-variance-commentary/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-forecast-accuracy-review&from=gh-finance-forecast-accuracy-review) explains one period's results against the budget to management, with each budget owner's explanation; it compares with the budget, not with forecast versions, and looks at one period. [Thirteen-week cash flow forecast](https://fullypowered.ai/workflows/thirteen-week-cash-flow-forecast/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-forecast-accuracy-review&from=gh-finance-forecast-accuracy-review) builds a forecast from invoices, bills and payments; this one builds none and compares the forecasts you already saved, across several versions. [Annual operating budget](https://fullypowered.ai/workflows/annual-operating-budget/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-forecast-accuracy-review&from=gh-finance-forecast-accuracy-review) sets the year's plan in the first place.

## What has to change for your company

- **Your exports.** The column headers your planning, budgeting or cash flow forecasting tool and your accounting system produce, and how each writes the period.
- **Your periods.** Monthly or weekly, which periods you review at each close, and how many periods make the window.
- **Your materiality.** The amount and percentage that make a miss worth asking about, and how many periods a line needs before it is called always high or always low.
- **Your line owners,** and a line map where the forecast and the books name a line differently.
- **Your versions.** The versions saved before each period began, and the assumption notes recorded in them; the review can quote only what was recorded.
- **Your platform.** It runs in ChatGPT, Claude, Copilot or Gemini, from files you supply. Decide which exports the assistant may read and where approved reviews are kept.

## What has been checked

FullyPowered AI wrote this workflow template. It was editorially reviewed on 1 December 2026. It was tried once in Claude (Claude Sonnet 5.5) on its own example, using sample inputs, on 1 December 2026, as the trial record states. That run did not exercise repeated rows, a blank or unreadable made-on date, blank amounts, opposite signs, an actual of zero, renamed headers, two currencies, window widening or the decline rules, and the template was edited after it; those edits were not run again. It has not yet been tested in a client environment. It has not yet been tested as a packaged version in ChatGPT, Claude, Copilot or Gemini.

Testing in your environment means running it on two or three past closes your forecast owner already knows, plus hard cases written in advance, each with the expected result: a version made on the first day of a period, a blank forecast amount, an actual with no forecast line, repeated rows, a line exact in one period and high in the rest, an actual of zero. The forecast owner checks every miss against the two exports before anyone relies on the review. [Pilot acceptance-test preparation](https://fullypowered.ai/workflows/pilot-acceptance-test-preparation/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-forecast-accuracy-review&from=gh-finance-forecast-accuracy-review) sets those cases up, and [what we test before we call an AI workflow ready](https://fullypowered.ai/insights/what-we-test-before-a-workflow-is-ready/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-forecast-accuracy-review&from=gh-finance-forecast-accuracy-review) describes the record we keep.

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

- [Budget-versus-actual variance commentary](../budget-versus-actual-variance-commentary/)
- [Thirteen-week cash flow forecast](../thirteen-week-cash-flow-forecast/)
- [Annual operating budget](../annual-operating-budget/)

## Make it yours

This workflow template is an example and a starting point. FullyPowered AI adapts it to how your company works, proves it on real work and rolls it out to the roles that use it. We can also build any other workflow for your company, including one that runs several steps, in a Workflow Sprint or a scoped implementation. [Talk with us](https://fullypowered.ai/contact/?utm_source=github&utm_medium=referral&utm_campaign=workflow-collections&utm_content=finance-forecast-accuracy-review&from=gh-finance-forecast-accuracy-review).
