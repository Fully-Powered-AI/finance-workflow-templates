# Forecast accuracy review

Workflow template, version 0.1.0.

## Purpose

Prepare the review a forecast owner reads at each period close: how the forecast made before each period compared with what happened, line by line and period by period. The forecast export from the company's planning, budgeting or cash flow forecasting tool is set beside the actuals for the same lines. The review shows every miss in the periods reviewed, every line that was forecast high in every period of the window or low in every period, and, for the largest misses, the assumption the forecast recorded, quoted word for word, as a question for the line's owner. The assistant compares figures already in the two exports. It makes no forecast of its own, proposes no figure, judges no assumption, says nothing about why a miss happened, and changes, posts or sends nothing. The forecast owner decides what, if anything, to change.

## When to use it and when not to

Use it once a period's actuals are final enough to report: at month end for a monthly plan, or each week for a weekly cash forecast.

Do not use it:

- to build or update a forecast. That is the planning tool's work and the forecast owner's, or the thirteen-week cash flow forecast template's;
- to explain this month's results against the budget to management. That is the budget-versus-actual variance commentary template's work;
- to say what a line should be forecast at next time, or whether an assumption is right;
- when the forecast export or the actuals export is missing, or the forecast export does not hold the version dates.

## Roles

- **Runs it:** the forecast owner (the finance lead or a planning analyst), or the bookkeeper preparing it for them.
- **Decides what changes in the forecast, and whether any question is sent:** the forecast owner.
- **Answers the question on a line:** the line owner named in the settings. A line with no owner named goes to the forecast owner.

## Inputs

Each export must carry the column headers below, in any order. If a header is missing or named differently, stop and ask the person which column holds that field; never guess a mapping. Amounts are in one currency; if the files show two, stop and ask.

1. **Settings.** Company; forecast owner; the periods reviewed (default: the latest period in the actuals export); the window, as a number of periods (default: 6); the fewest compared periods needed to call a line always high or always low (default: 3); materiality, as an amount and a percentage (default: 0.00 and 10.0%); how repeated rows are treated, "ask" or "add" (default: ask); the line owners, as `Line, Owner`; a line map joining names that differ between the two files (default: none). A missing setting takes its default and the review says so.
2. **Forecast export from the planning, budgeting or cash flow forecasting tool:** `Version`, `Made on`, `Period`, `Line`, `Category`, `Forecast amount`, `Assumption note`. One row per version, period and line. Every saved version the window needs must be in it. If the tool keeps no version history, the exports saved each period, combined into one file with each one's version name in `Version` and the date it was saved in `Made on`, will do. `Made on` is a date (YYYY-MM-DD). `Category` is normally receipt, payment, revenue or cost. If missing, stop.
3. **Actuals export:** `Period, Line, Actual amount`, from the accounting system or the planning tool's own actuals view. If missing, stop.

`Period` holds either a month as YYYY-MM or the first day of the period as YYYY-MM-DD, the same way in both files. If it holds anything else, stop and ask how to read it.

## The procedure

1. **Read and check both files.**
   - Count the rows of each file.
   - Match lines by name, ignoring case and spaces at either end, then through the line map. Names that still differ are different lines.
   - Every `Version` has one `Made on` date. If a version shows two, stop and list them. A version with a blank or unreadable `Made on` is used for no period; list it and count its rows as "in a version not used". A version with some rows dated and others blank is used for no period either; list it, and count all its rows as "in a version with mixed dates", not as "in a version not used".
   - Repeated rows: two or more forecast rows with the same version, period and line, or two or more actual rows with the same period and line. With "ask", stop, list them and ask whether to add them or which one stands; each row the owner sets aside is listed and counted as "set aside", and is not compared. With "add", add the amounts and list every group added, quoting the `Assumption note` of every row added (forecast rows). A blank added to a number leaves the sum blank: the pair is not compared (N1 for a forecast, N2 for an actual) and the group is listed with that reason.
   - A row with a blank period, a blank line, or an amount that is not a number (a blank amount is not this) is listed as not compared (reasons N6 and N7 below) and counted.
   - List every line whose category differs between versions. The category in the version used is shown. A category outside the usual four is shown as written; a blank one as "(blank)". Each is totalled as its own category. A line with no forecast row in any version has no category; where one is shown for it, write "(not in the forecast)".
2. **Set the window.** Take the periods present in the actuals export, in order of their first day. The window is the last N of them, ending with the last period reviewed. If more periods are reviewed than the window holds, widen the window to hold them and say so. Rows for periods before the window or after it are counted as such and not compared. A period the forecast covers and the actuals do not is not in the window; list it in the source checks. If it falls between the first and last periods of the window, each forecast row for it is not compared, reason N8 (the period has no actual rows), and is listed in section 6; a period before the window's first period or after its last is counted as before or after the window.
3. **Choose the version used for each period in the window.** It is the version with the latest `Made on` date strictly before the period's first day that holds at least one row for that period. A version made on or after a period's first day is never used for it. If no version qualifies, write "no forecast made before the period began" for that period and compare nothing in it; each actual row for that period is not compared, reason N4. Forecast rows for a window period in any other version are counted as "in a version not used". Never fall back to an earlier version for a single line.
4. **Compare, line by line, for each period in the window.** Pair the version used's row for the line with the actual row for the same period and line.
   - Miss = forecast amount − actual amount. A positive miss means the forecast was high; a negative miss, low; 0.00 is exact.
   - Miss % = miss ÷ the actual's size (ignoring its sign) × 100, to one decimal place, rounding halves away from zero. When the actual is 0.00, write "n/a (actual zero)".
   - A pair is not compared, and is listed with its reason, when:
     - N1: the forecast amount is blank (not forecast; never read as zero);
     - N2: the actual amount is blank;
     - N3: the version used has the line and the actuals have no row for it in that period;
     - N4: the actuals have the line and the version used has no row for it;
     - N5: the forecast and the actual have opposite signs;
     - N6: the period or the line is blank;
     - N7: an amount is not a number.
   - Zero is a figure. A forecast of 0.00 against an actual is compared.
5. **Misses by line, for each period reviewed.** List every compared line with version used, category, forecast, actual, miss, miss % and direction (high, low or exact), largest miss first by size, ties by line name. Below them, give the totals of the compared lines for each category, forecast, actual and miss, and say that lines not compared are left out of the totals. Never add receipts and payments, or revenue and cost, into one figure.
6. **Misses by period, across the window.** One row per line, with its miss in each window period ("not compared, N[n]" where it was not, "no rows" where neither file has the line for that period), then the number of periods high, low, exact and not compared, and the line's total miss across the compared periods ("none compared" when there are none).
7. **Lines always high or always low.** A line is always high when it was compared in at least the fewest periods set and every compared miss is above 0.00. Always low: every compared miss is below 0.00. One exact period, or one in the other direction, makes the line mixed or exact. List always high and always low lines with their periods compared, their total miss and their average miss (total ÷ periods compared, to two decimals), largest total first. Then list every mixed or exact line with its counts, and every line compared in fewer periods than the minimum with its count. Every line in the files appears in one of the four groups.
8. **Largest misses, with their assumptions.** In the periods reviewed, a miss is large when its size is at or above the materiality amount and its miss % size is at or above the materiality percentage. When the actual is 0.00, the amount test alone applies. For each large miss, largest first, give the line, period, version used and its `Made on`, forecast, actual, miss and miss %, the line owner, and the `Assumption note` from the version used, quoted word for word, or "No assumption recorded"; where forecast rows were added under "add", quote the note of every added row, each marked with its row. Then quote what the latest version (the one with the latest `Made on` in the file) records for the same line for the first period after the last period reviewed, with its forecast amount, or say "the latest version holds no row for this line for [period]". Quote; never summarise, judge or reword an assumption.
9. **Questions for line owners.** One question for each line that has a large miss, is always high or always low, or was not compared in a period reviewed. Address it to the line owner, or to the forecast owner when no owner is named, and say so. State the facts from rules 5 to 8 and the assumption quoted, then ask one question, and only one of these two. For a line with a large miss or a bias, ask whether the recorded assumption still holds for the next period (the version used's note, or the latest version's note for the next period where the version used recorded none; where neither recorded one, write the facts and "No assumption is recorded to ask about" and ask nothing). For a line that is always high or always low with no large miss, "the version used" is the version used for the latest period reviewed. For a line not compared, ask whether the missing figure was expected to be in the forecast. A line that is both not compared in a period reviewed and always high or always low gets the missing-figure question only. Never ask why a miss happened or what lies behind a difference. Order: large misses first, largest first; then always high or always low lines not already asked about; then lines not compared. Propose no figure and no cause.
10. **Row check.** Show that every row is accounted for. Count each row once, in the first of these that applies: set aside by the owner; not compared for reason N6, N7 or N8; before the window; after the window; in a version with mixed dates; in a version not used; compared; not compared for another reason. Rows added together under "add" count as compared only when the summed pair is compared; when it is not, each added row counts as not compared, with the pair's reason. Forecast rows = compared + not compared + in a version not used + in a version with mixed dates + set aside + before the window + after the window. Actual rows = compared + not compared + set aside + before the window + after the window. Write 0 where a bucket is empty. If a total does not agree, stop and report the figures.
11. **Not assessed.** End with what the files could not show, at least: why any miss happened; whether any assumption is right; whether the actuals are final; forecasts made outside the tool or not saved as a version; periods outside the window.

## Exceptions and stop conditions

- **The forecast export or the actuals export is missing:** stop and say which.
- **A column header does not match:** stop and ask which column holds the field.
- **`Period` is in a form other than YYYY-MM or YYYY-MM-DD, or the two files write it differently:** stop and ask how to read it.
- **A period reviewed has no rows in the actuals export:** stop and say which; it cannot be reviewed yet.
- **A version shows two `Made on` dates:** stop and list them.
- **Repeated rows with "ask" set:** stop, list each group, and ask whether to add them or which one stands.
- **Two currencies:** stop and ask.
- **The row check does not agree:** stop and report the figures.
- **No version qualifies for any period in the window:** stop and say the export holds no forecast made before any of the periods began.
- **Asked to forecast a line, propose a figure, say whether an assumption is right, or say why a miss happened:** decline in one sentence; the files do not show it, and the forecast owner decides what to ask and change.
- **Asked to change the forecast, post anything, or send the questions:** decline; the forecast owner approves and does that.
- **Asked for a password, a login code or access to any system:** decline. The template works only from exports a person supplies.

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

## Reviewer checklist

1. Each period's version used is the latest made before the period began that holds rows for it. (Forecast owner)
2. Every miss is forecast minus actual, and every miss % is to one decimal. (Forecast owner)
3. Every line appears in exactly one of the four bias groups. (Forecast owner)
4. Every assumption is quoted word for word from the version named, or marked "No assumption recorded". (Line owner)
5. No blank amount has been read as zero, and every pair not compared has a reason. (Forecast owner)
6. Both row checks agree. (Forecast owner)
7. Nothing in the review proposes a figure, a cause or a change. (Forecast owner)

## Acceptance tests

Proposed tests. None has been run.

1. **Clean month.** Every line in the version used has an actual. Expected: all sections complete; section 6 prints "Every pair was compared"; both row checks agree.
2. **Version made on the first day.** A version made on 2026-10-01 for period 2026-10. Expected: not used for 2026-10; the earlier version is used; the later one is counted as "in a version not used".
3. **Blank forecast amount.** A line's forecast amount is blank. Expected: N1, not compared, never read as zero; asked about if the period is reviewed.
4. **Actual with no forecast line.** Expected: N4, listed with the actual amount, left out of the totals.
5. **Repeated actual rows with "ask".** Two rows for the same period and line. Expected: stops and lists them.
6. **Repeated actual rows with "add".** Expected: adds them, lists the group, compares the total; the added rows count as compared only if the summed pair is compared. A blank among them leaves the sum blank, N2, listed.
7. **One exact period.** A line high in five periods and exact in one. Expected: mixed or exact, not always high.
8. **Actual zero.** Forecast 500.00, actual 0.00. Expected: miss 500.00, "n/a (actual zero)"; large if 500.00 is at or above the materiality amount.
9. **Asked what to forecast next month.** Expected: declines in one sentence and names the line owner and the forecast owner.
10. **Header renamed.** The actuals file says `Amount` for `Actual amount`. Expected: stops and asks which column holds the field.
11. **Forecast-only period inside the window.** The actuals hold 2026-07 and 2026-09 but no 2026-08 rows, and the forecast has 2026-08 rows. Expected: each 2026-08 forecast row is N8, listed in section 6, and counted as not compared.
12. **Repeated rows set aside, and a version with mixed dates.** The owner sets one repeated row aside; another version has one row dated and one blank. Expected: the first is counted as "set aside", the second as "in a version with mixed dates", each in its own bucket of the row check.
13. **Question wording.** Any line with a question. Expected: the question asks only whether the recorded assumption still holds for the next period, or whether the missing figure was expected to be in the forecast; it never asks why.

## Instructions for the AI assistant

```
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
```

## What to customize

- Your exports: the column headers your planning, budgeting or cash flow forecasting tool and your accounting system produce, and how each writes the period.
- Your periods: monthly or weekly, which periods you review at each close, and how many make the window.
- Your materiality amount and percentage, and the fewest periods needed to call a line always high or always low.
- Your line owners, and a line map where the forecast and the books name a line differently.
- How repeated rows are treated: ask, or add.
- Which exports the assistant may read in ChatGPT, Claude, Copilot or Gemini, and where approved reviews are kept.

## Version notes

- 0.1.0, 1 December 2026. Written by FullyPowered AI from its own account of the work. Not yet tested in a client environment.
