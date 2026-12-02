# Forecast accuracy review: a trial on its own example

- **Product:** Claude, run in Claude Code
- **Model:** Claude Sonnet 5.5 (model ID claude-sonnet-5-5)
- **Date:** 2026-12-01

The inputs were the template's own example: the settings, the forecast export and the actuals export in `public/example.md` (section "The inputs"). They are illustrative sample inputs. No client data was used.

The assistant read the template and only those inputs. It ran the instruction block and the output format once, then compared the result with the published example's review and the reviewer checklist.

## What came out

The review had all nine sections and the closing paragraph. In substance:

- **Source checks.** 20 forecast rows and 18 actual rows. The version used was V-Jun for 2026-07, V-Jul for 2026-08, V-Aug for 2026-09 and V-Sep for 2026-10. V-Oct (made 2026-10-03) was used for no window period, because it holds rows for 2026-11 only. The forecast covers 2026-11, which the actuals do not. No repeated rows, no category changes, no line map.
- **Misses, 2026-10.** Client receipts 18,000.00 (16.1%) high. Contractors -3,800.00 (-38.8%) low. Payroll -250.00 (-0.4%) low. Software 10.00 (0.2%) high. Totals: receipt miss 18,000.00; payment forecast 76,300.00, actual 80,340.00, miss -4,040.00. Equipment was left out of the totals.
- **By period.** Client receipts high in all four window periods (total 51,500.00). Contractors low in all four (total -8,900.00). Payroll one high, three low (total -550.00). Software two high, two low (total 10.00). Equipment had no rows in 2026-07 to 2026-09 and was not compared in 2026-10 (N4).
- **Bias groups.** Always high: Client receipts, 4 of 4, average 12,875.00. Always low: Contractors, 4 of 4, average -2,225.00. Mixed: Payroll, Software. Too few periods: Equipment, 0 compared.
- **Largest misses.** Two met both materiality tests: Client receipts (assumption quoted: "Client D pays the September invoice in 30 days") and Contractors ("no assumption recorded"). For each, V-Oct's 2026-11 row was quoted: 128,000.00, "Client D pays in 30 days"; and 6,000.00, "Brand project ends".
- **Questions.** Three: to the Accounts lead (Client receipts), to the Studio director (Contractors), and to the Finance lead for Equipment, since no owner is named for it. Each ends in one open question and proposes no figure or cause.
- **Row check.** Forecast rows 20 = compared 16 + not compared 0 + in a version not used 0 + before the window 0 + after the window 4. Actual rows 18 = compared 16 + not compared 1 + before the window 1 + after the window 0. Both agree.
- **Not assessed.** Why any miss happened, whether any assumption is right, whether October's actuals are final, forecasts made outside the tool or not saved as a version, and the 2026-06 actual and 2026-11 forecast, which fall outside the window.

## What was observed

- **Every required part was produced.** No stop condition was met on these inputs, and nothing in the run needed a guess about a figure.
- **Same figures as the published example.** Every miss, percentage, total, count, average, quotation, owner and row count matched. The checklist items (version used, arithmetic to one decimal, one bias group per line, word-for-word quotations, no blank read as zero, both row checks, no proposed figure or cause) all held.
- **Differences from the example are in layout only.**
  - The example prints positive misses without a sign and negative ones with a minus sign, and uses bold headings and bullets. The template's format specifies neither, so the run followed the template's plain lines.
  - The example's L2 line reads "Assumption recorded: no assumption recorded." The template's format puts the quote in quotation marks or writes "no assumption recorded", so the "Assumption recorded:" label in front of the second form reads awkwardly. The run followed the example's wording.
  - In the example, section 6's heading follows section 5 with no blank line. This is cosmetic.
- **Facts not in the inputs.** None in either output. The statement that V-Oct was made "after 2026-10 began" is derived from its date.
- **Where the instructions needed interpretation, none changed a result:**
  - Equipment has no forecast row anywhere, so it has no category. The template does not say how to show a line's category in that case. It only appears in sections 3, 4, 6 and 7, where no category is needed, so nothing went wrong.
  - Equipment is "not compared" in 2026-10 but appears in "Too few periods" with 0 compared. The rules allow this (every line goes in one of four groups), but a reader may find a line with zero compared periods an odd fit for "too few to judge".
  - V-Oct is listed under "versions not used", yet its four rows are counted as "after the window", not as "in a version not used". The row-check rule resolves this, but a first-time reader could count them in the wrong place.
  - V-Oct was made on 2026-10-03, after 2026-10 began, but holds no 2026-10 rows. So the "made on or after the first day" rule was not actually tested here. Acceptance test 2 covers that case, and this example does not.
- **Not exercised by this example.** Repeated rows, blank or unreadable `Made on`, blank amounts, opposite signs, zero actuals, renamed headers, two currencies, window widening and the decline rules. The acceptance tests in the template are proposed and none was run in this trial.
- **One run, one model.** This is a single run on sample inputs. It shows the template can be followed to the published result by this model. It does not show how the template behaves on a real company's exports.

## Note, 2026-12-01: edits made after this trial

After the run above, the template, example, profile and listing facts were edited following a review. The questions now ask only whether the recorded assumption still holds for the next period, or whether a missing figure was expected to be in the forecast, and never why a miss happened. The edits also added a reason code N8 for a forecast-only period inside the window, new row-check buckets ("set aside" and "in a version with mixed dates"), rules for the "add" mode, a renamed source-check label ("Versions used for no window period"), the category "(not in the forecast)" for Equipment, and layout and wording fixes. The example's questions, row check and section 6 changed accordingly. These edits were not run again, and the record above is as it was.

## Note, 2026-12-02: wording edits made after this trial

After a second review, the profile, listing facts and template were edited so that no sentence gives a cause for a miss, judges an assumption or recommends a change: the four industry lines now say what the review shows for each kind of business, and the profile's opening problem statement and two other profile lines were reworded. The forecast export may now come from a planning, budgeting or cash flow forecasting tool, and where the tool keeps no version history, the exports saved each period, combined into one file, will do. The "No assumption recorded" wording in the procedure and checklist now matches the output format. The procedure, output format and example's figures did not change. These edits were not run again, and the record above is as it was.

## Note, 2026-12-02: edits made after this trial

After a third review, the profile and template were edited: one profile word was changed ("compares" for "grades"); the line about running the review again after line owners answer was removed from the profile and template; and the template's procedure and instruction block now say how a line that is always high or always low with no large miss takes its assumption (from the version used for the latest period reviewed), that a line both not compared and biased gets the missing-figure question only, and the order of the questions. The instruction block also now carries the two-currency stop and the stop when no version qualifies for any period. These edits were not run again, and the record above is as it was.
