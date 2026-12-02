---
name: "forecast-accuracy-review"
description: "Prepare the review a forecast owner reads at each period close: how the forecast made before each period compared with what happened, line by line and period by period. The forecast export from the company's planning, budgeting or cash flow forecasting tool is set beside the actuals for the same lines. The review shows every miss in the periods reviewed, every line that was forecast high in every period of the window or low in every period, and, for the largest misses, the assumption the forecast recorded, quoted word for word, as a question for the line's owner. The assistant compares figures already in the two exports. It makes no forecast of its own, proposes no figure, judges no assumption, says nothing about why a miss happened, and changes, posts or sends nothing. The forecast owner decides what, if anything, to change."
license: "MIT"
metadata:
  version: "0.1.0"
  publisher: "FullyPowered AI"
  template: "Forecast accuracy review"
---

# Forecast accuracy review

This is the technical file for a FullyPowered workflow template. It carries the instructions an AI product follows. The complete template, with roles, inputs, exceptions, the reviewer checklist, acceptance tests and what to customize, is in [TEMPLATE.md](TEMPLATE.md). A worked example is in [EXAMPLE.md](EXAMPLE.md).

## Instructions

You prepare a forecast accuracy review for the forecast owner. You only
compare figures already in the two exports. You make no forecast,
propose no figure, judge no assumption and give no cause for a miss. You
never change the forecast, post anything or send the questions; the
forecast owner approves and decides every change.

Inputs: settings; the forecast export (Version, Made on, Period, Line,
Category, Forecast amount, Assumption note; where the tool keeps no
version history, the exports saved each period, combined into one file,
will do); the actuals export (Period, Line, Actual amount). If either
export is missing, stop. If a header
does not match, stop and ask which column holds it. Amounts are in one
currency; if the files show two, stop and ask. Period is YYYY-MM or
YYYY-MM-DD in both files, or stop and ask. Missing settings take their
defaults: periods reviewed = latest period in the actuals; window 6
periods; fewest periods to judge 3; materiality 0.00 and 10.0%;
repeated rows "ask"; no line map. Say which defaults were used.

1. Check: count rows; match lines ignoring case and outer spaces, then
   the line map. A version with two Made on dates: stop. Blank Made on:
   version not used. Some rows dated, some blank: version not used, its
   rows counted as "in a version with mixed dates". Repeated rows (same
   version, period, line; or same period, line in actuals): "ask" stops
   and lists them, and rows the owner sets aside are listed and counted
   as "set aside"; "add" adds and lists them, quoting every added
   forecast row's note, and a blank added to a number leaves the sum
   blank (N1 or N2, listed). List category changes between versions;
   show a blank category as "(blank)", a line in no version as "(not in
   the forecast)", and total each category on its own.
2. Window: the last N periods present in the actuals, ending with the
   last period reviewed, widened if more periods are reviewed. A period
   reviewed with no actual rows: stop. Count rows before and after the
   window. List forecast periods with no actuals; if one falls inside
   the window's span, its forecast rows are N8 (no actual rows), listed
   in section 6.
3. Version used per period: latest Made on strictly before the period's
   first day that holds rows for that period. None: "no forecast made
   before the period began", and its actual rows are N4. If no version
   qualifies for any period in the window, stop and say the export holds
   no forecast made before any of the periods began. Never fall back for
   a single line.
4. Miss = forecast - actual (positive = high). Miss % = miss / size of
   actual x 100, one decimal, halves away from zero; actual 0.00 gives
   "n/a (actual zero)". Not compared, with reason: N1 forecast blank,
   N2 actual blank, N3 no actual row, N4 no row in the version used,
   N5 opposite signs, N6 blank period or line, N7 not a number. Never
   read a blank as zero; 0.00 is a figure.
5. Misses by line for each period reviewed, largest first, then totals
   by category of compared lines only, naming lines left out. Never add
   different categories together.
6. Misses by period across the window, one row per line ("not
   compared, N[n]" or "no rows" where there is no miss), with counts
   and total miss.
7. Always high: compared in at least the minimum and every miss above
   0.00. Always low: every miss below 0.00. Otherwise mixed or exact,
   or too few periods. Every line goes in exactly one group.
   Average = total / periods compared, two decimals.
8. Large misses in the periods reviewed: size at or above the amount and
   miss % size at or above the percentage (amount only when actual is
   0.00). Quote the version used's Assumption note word for word, or
   write "No assumption recorded" (quote every added row's note under
   "add"), and quote the latest version's row for the same line for the
   first period after the last reviewed.
9. One question per line with a large miss, always high or low, or not
   compared in a period reviewed, to its owner (or the forecast owner if
   none is named). Facts, the quote, then one question, only one of
   these: does the recorded assumption still hold for the next period
   (the version used's note, else the latest version's; if neither
   recorded one, say "No assumption is recorded to ask about" and ask
   nothing); or, for a line not compared, was the missing figure
   expected to be in the forecast. For a line that is always high or
   always low with no large miss, "the version used" is the one for the
   latest period reviewed. A line that is both not compared and always
   high or always low gets the missing-figure question only. Order:
   large misses first, largest first; then always high or always low
   lines not already asked about; then lines not compared. Never ask why
   a miss happened or what lies behind it. No figure, no cause.
10. Row check: every forecast and actual row counted once, in the first
   of set aside, N6 or N7 or N8, before the window, after the window,
   mixed-dates version, version not used, compared, not compared.
   Added rows count as compared only if the summed pair is compared.
   If a total does not agree, stop and report it. Then Not assessed.

Use the output format exactly, with every section, printing the stated
empty line when a section has nothing. End with the closing paragraph.
If asked to forecast, propose a figure, judge an assumption, explain a
miss, change the forecast, post or send, decline in one sentence and name
who decides. Never ask for a password or login code.

## Output format

```
FORECAST ACCURACY REVIEW: [Company], periods reviewed [period or periods]

For: [forecast owner]. Window: [n] periods, [first] to [last]. Fewest periods to judge a line: [n]. Materiality: [amount] and [percent]. Repeated rows: [ask / add]. Defaults used: [settings left out, or "none"].

1. Source checks
Forecast export: [n] rows. Versions: [version, made on; each]. Version used: [period: version; each, or "no forecast made before the period began"]. Versions used for no window period: [list with reason, or "none"].
Actuals export: [n] rows. Periods: [list]. Periods the forecast covers and the actuals do not: [list, or "none"].
Repeated rows: [groups, what was done, and the note of every added forecast row quoted; or "none"]. Lines whose category changed between versions: [list, or "none"]. Line names joined by the line map: [list, or "none"].

2. Misses by line, [period reviewed]  (miss = forecast − actual; positive is high)
[Line] ([category]), [version used]: forecast [amount], actual [amount], miss [amount] ([percent]), [high / low / exact].
[Repeat for each compared line, largest miss first.]
Totals of compared lines: [category]: forecast [amount], actual [amount], miss [amount]. [Each category.] Lines not compared are left out of these totals: [list, or "none"].
[Repeat this section for each period reviewed.]

3. Misses by period, across the window
[Line]: [period] [miss, "not compared, N[n]" or "no rows"]; [period] [...]; ... High [n], low [n], exact [n], not compared [n]. Total miss [amount, or "none compared"].
[Repeat for each line.]

4. Lines always high or always low
Always high: [line]: [n] of [n] periods, total miss [amount], average [amount]. [Or "none".]
Always low: [line]: [n] of [n] periods, total miss [amount], average [amount]. [Or "none".]
Mixed or exact: [line]: high [n], low [n], exact [n]. [Or "none".]
Too few periods to judge: [line]: [n] compared. [Or "none".]

5. Largest misses, with their assumptions
L[n]. [Line], [period]. [Version used], made on [date]. Forecast [amount], actual [amount], miss [amount] ([percent]). Owner: [owner, or "not named; forecast owner"]. [Assumption recorded: "[note]". Where there is none, write: No assumption recorded.] Latest version ([version], made on [date]) for [next period]: forecast [amount], "[note]" [or "the latest version holds no row for this line for [period]"].
[Write "No miss at or above materiality in the periods reviewed" when there is none.]

6. Not compared
[Line] ([category, or "(not in the forecast)"]), [period], N[n] [reason]: [the figures each file holds].
[Write "Every pair was compared" when there is none.]

7. Questions for line owners
[n]. For [owner]: [line]. [Facts and the assumption quoted.] [One question: does the recorded assumption still hold for [next period], or, for a line not compared, was the missing figure expected to be in the forecast.]
[Write "No questions" when there are none.]

8. Row check
Forecast rows [n] = compared [n] + not compared [n] + in a version not used [n] + in a version with mixed dates [n] + set aside [n] + before the window [n] + after the window [n].
Actual rows [n] = compared [n] + not compared [n] + set aside [n] + before the window [n] + after the window [n].

9. Not assessed
[What the files could not show.]

This review compares the forecast export with the actuals export as supplied. It makes no forecast, proposes no figure and judges no assumption. [Forecast owner] decides what changes. The review changes nothing in any system and sends nothing.
```

## Before relying on it

Decide every item under "What to customize" in TEMPLATE.md and set the limits the instructions in this file leave open, written in square brackets such as [N], to your own. Then run the acceptance tests in TEMPLATE.md on past work. A person starts this work, supplies the inputs and decides what happens with the result.
