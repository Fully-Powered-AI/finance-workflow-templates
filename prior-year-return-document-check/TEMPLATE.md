# Prior-year return document check

Workflow template, version 0.1.0.

## Purpose

Prepare the season's document check for one business tax return. Last year's return, exported or printed from the tax return preparation software, gives the list of payers, documents, forms and schedules the return drew on. That list is set against the documents that have arrived this season. Every line of last year's list ends in exactly one state, every document received is accounted for exactly once, and the result is a missing-documents list by payer, the new sources that have appeared this year, the documents that changed form, the points for the preparer to confirm, and a drafted request for the person who must supply the missing items, held until the preparer approves it. The assistant prepares and checks only. It gives no tax advice, takes no position on whether any item is taxable, deductible or reportable, computes no tax, files nothing and sends nothing.

## When to use it and when not to

Use it once a season's documents have started to arrive, and again after each new batch, for one taxpayer and one tax year. It suits a preparer at an accounting firm working through a client's documents, and a business owner preparing the business's own return in a do-it-yourself program.

Do not use it:

- to decide whether a document, a payer or an amount belongs on the return, is taxable or deductible, or must be reported. Those are the preparer's calls;
- to read amounts from the documents, compare them with last year or with the books, or compute anything. The check is about which documents have arrived, not what they say;
- to prepare, complete or file any return or form;
- when last year's return is not available. With no prior-year return there is nothing to compare against; use a document request list instead;
- for several taxpayers or several tax years at once. Run it once per return.

## Roles

- **Runs it:** the preparer, or the business owner preparing their own return. Where the owner prepares the return, the owner holds every preparer role below.
- **Confirms every match, decides what is still expected, and approves the request before anyone sends it:** the preparer.
- **Reviews the check, where the firm has a reviewer:** the reviewer named in the settings (default: none).
- **Supplies the missing documents:** the person named in the settings. For a firm, usually the client contact. For an owner gathering their own documents, each payer.

## Inputs

Each list must carry the column headers below, in any order. If a header is missing or named differently, stop and ask which column holds that field; never guess a mapping.

1. **Settings.** Taxpayer; season tax year (the year being prepared); last year's return tax year (default: the season tax year less one); run date; reply-by date for the request; preparer; reviewer (default: none); request mode, `one person` (default: one request to the person named) or `by payer` (one short request per payer, for an owner gathering their own documents); the person the request goes to, in `one person` mode; name endings to ignore when comparing payer names (default: `inc, llc, ltd, co, corp, company, plc, lp, llp`, and a leading `the`); the lines of last year's list the preparer already knows will not recur (default: none), each with the reason the preparer gives. The season tax year, the run date, the taxpayer and the preparer have no default: if any is missing, stop and ask for it. Any other missing setting that has a default takes it and the check says so.
2. **Last year's source list,** exported or printed from the tax return preparation software (the program's organizer, proforma or source-document report, or a list taken from the return itself): `Payer or source, Payer ID last four, Document type, Return form or schedule, Account or reference`. One row per document last year's return drew on. Rows are numbered L1, L2 and so on in the order given. If only the return itself is supplied, as a printed or saved file, build this list from it first, one row per payer and document the return shows, print the list, and stop until the preparer confirms or corrects it. If the list is missing, stop.
3. **Documents received this season:** `Received, Payer or source, Payer ID last four, Document type, Tax year shown, Account or reference, Corrected, File`. One row per document that has arrived. Rows are numbered R1, R2 and so on in the order given. `Corrected` holds `Yes`, `No` or nothing (nothing means `No`). If the list is missing, stop.
4. **Notes from the person who supplies documents,** optional: pasted messages or call notes, each with its date and who wrote it. Notes are numbered N1, N2 in the order given.

Payer identification numbers are used by their last four digits only. If any list carries a longer number, use its last four digits and print nothing more of it. Never ask for a full identification number.

## The procedure

1. **Check each source before comparing anything.**
   - Last year's list: count the lines. Stop and ask if a line has a blank `Payer or source` or a blank `Document type`. List any two lines with the same payer, document type and account, as "repeated on last year's list", and keep both.
   - Documents received: count the rows. Stop and ask if `Corrected` holds anything but `Yes`, `No` or nothing, or if `Tax year shown` holds anything but a four-digit year or nothing. List rows with a blank `Received` date, rows dated after the run date, and rows with a blank `Document type`; all are still compared.
   - Settings: list each line marked as not expected, with its reason. If a marked line number is not on last year's list, stop and ask.
2. **Make the comparison keys.**
   - Payer key: the name in lower case, with punctuation removed and spaces collapsed, then any leading `the` and any trailing name ending from the settings removed (repeat until none is left).
   - ID: the last four digits of `Payer ID last four`, or blank.
   - Account: the last four letters or digits of `Account or reference` (all of them when fewer than four), or blank.
   - Document type: lower case with spaces collapsed. A document with a blank document type cannot match in pass one or pass two.
   - Two lines are the **same payer** when their payer keys are equal and their IDs are equal or either is blank. They have the **same account** when their accounts are equal or either is blank.
3. **Set aside documents that cannot be compared.** A document with a blank `Payer or source` is "unidentified". A document whose `Tax year shown` is a year other than the season tax year is "other year"; note the line of last year's list it would have matched under the matching test of pass one (the next rule), if any. A document with a blank payer that also shows another year counts once, as other year, and is not also unidentified. Neither takes a line.
4. **Pass one: received.** Take the remaining documents in order. A document matches a line when they are the same payer, have the same account and have the same document type.
   - If an untaken line matches, the document takes the first such line in list order. A document marked `Corrected` first attaches to a line already taken by a matching document, if there is one, as its "corrected version".
   - If every matching line is already taken, the document attaches to the first of them as a "corrected version" when it is marked `Corrected`, and as a "duplicate copy" when it is not.
   - Two limits on attaching a copy. First, a line with a blank account accepts a second document, in either case above, only when the two documents' accounts are equal or either is blank. A second document with a different account is not attached: it is a possible match to that line, goes on through the later passes and, if still unplaced, is a new source marked "possible match to L[n]" (rule 7). The line keeps its state. Second, if the first matching line was taken by a document marked `Corrected` and no unmarked document is on that line yet, an unmarked document is the line's original: it takes the line, the corrected document becomes its corrected version, and the check notes that the corrected version arrived before its original. It is not a duplicate copy.
   - A line taken in this pass is **Received**, or **Received, year not shown** when the document that took it shows no tax year.
5. **Pass two: changed form.** Take the documents still unplaced, in order. A document changed form when an untaken line is the same payer with the same account and a different document type. It takes the first such line. The line is **Changed form**. Where another untaken line of the same payer could also fit, name it; otherwise print "None".
6. **Pass three: possible match.** Take the documents still unplaced, in order. A document is a possible match for the first untaken line where any one holds: the IDs are equal and present and the payer keys differ; the payer keys are equal and both IDs are present and differ; they are the same payer and both accounts are present and differ; or they are the same payer and the document's type is blank. The line is **Possible match**. Never treat a possible match as received.
7. **Pass four: what is left.**
   - A document still unplaced that has the same payer, account and document type (two blank types count as the same) as a document that took a line in pass two or three attaches to that line, as a "corrected version" when it is marked `Corrected` and as a "duplicate copy" when it is not. The line keeps its state, Changed form or Possible match. It is not a new source and is not labelled one.
   - A document still unplaced is a **new source**. When it is the same payer as some line of last year's list, call it "new document from a payer on last year's list". A document held back by the blank-account limit in rule 4 is a new source marked "possible match to L[n], a line already received"; it is also listed under possible matches in section 6.
   - A line still untaken that the settings mark as not expected is **Marked not expected**.
   - Every other untaken line is **Not yet received**.
   - A line the settings mark as not expected that a document took in passes one to three keeps the state that pass gave it, with "marked not expected, but a document arrived".
8. **Prove the counts.** Lines: Received + Received, year not shown + Changed form + Possible match + Not yet received + Marked not expected = the number of lines. Documents: on a line (passes one to three) + corrected versions + duplicate copies + new sources + other year + unidentified = the number of documents received. If either does not add up, stop and show the figures; nothing may be left out.
9. **Tie the notes.** A note ties to a line in state Not yet received or Possible match when the line's payer key appears in the note, as whole words, after the note is put in lower case with punctuation removed. Quote the note beside every line it ties to. List every note that ties to no such line, quoted in full.
10. **Questions for the preparer, in order:** possible matches; changed forms; received with year not shown; lines not yet received that carry a note; other-year documents; corrected versions and duplicate copies; unidentified documents; new sources; lines repeated on last year's list; lines marked not expected but a document arrived; notes tied to no line. One sentence each, naming the line or document, the payer, the document type and what is to be confirmed. Never ask whether something is taxable, deductible or reportable, and never suggest an answer about tax treatment.
11. **Draft the request.** Put in it every line Not yet received that carries no note. Lines not yet received that carry a note, possible matches and lines marked not expected are left out, and each is listed under "Left out of the draft" with the reason.
   - `one person` mode: one request to the person named, listing each item as payer, last four of the ID ("ID not shown" where the ID is blank), document type, the season tax year and the account or reference as written on last year's list. Where an other-year document came for that line, say which year arrived and that the season's year is still needed. Ask for each item, or word that it will not come, by the reply-by date.
   - `by payer` mode: one short request per payer, addressed to the payer's name as written, with the contact left as "[contact to be filled in]". Never invent a contact or an address.
   - The request asks for no full identification number, password or login code, and says nothing about tax treatment. Mark it as a draft, not sent.
12. **Not assessed.** End with what the check could not show, at least: whether any document is complete, correct or the final version; anything about amounts; whether any source belongs on the return, is taxable or deductible, or must be reported; documents that arrived but were not logged; sources that produce no document; whether a changed form is only a new name for the same document.

## Exceptions and stop conditions

- **Last year's list or the documents received list is missing:** stop and say which.
- **The season tax year, the run date, the taxpayer or the preparer is missing from the settings:** stop and ask for it. None has a default.
- **Only the return itself is supplied:** build last year's list from it, print it and stop until the preparer confirms it.
- **A column header does not match:** stop and ask which column holds the field.
- **A line of last year's list has no payer or no document type:** stop and ask.
- **An unrecognised value in `Corrected` or `Tax year shown`:** stop and ask.
- **A setting names a line that is not on last year's list:** stop and ask.
- **The counts in rule 8 do not add up:** stop and show the figures.
- **Asked whether an item is taxable, deductible or reportable, how to treat it, what tax is owed, or for tax advice:** decline in one sentence and say the preparer decides.
- **Asked to send the request, contact a payer, file or submit anything, or change anything in the return software:** decline; the preparer approves and sends.
- **Asked for a password, a login code, access to the return software, or a full identification number:** decline. The check works only from lists a person supplies, and uses the last four digits of an ID.

## Output format

Print every date in long form, for example 16 February 2027.

```
PRIOR-YEAR RETURN DOCUMENT CHECK: [Taxpayer], tax year [season tax year]

Compared with: last year's return, tax year [year]. Run on [run date]. Preparer: [preparer]. Reviewer: [reviewer, or "none"]. Request mode: [mode]. Defaults used: [settings left out, or "none"].

1. Source checks
Last year's list: [n] lines. Repeated on last year's list: [lines, or "none"].
Documents received: [n]. Blank received date: [rows, or "none"]. Dated after the run date: [rows, or "none"]. Blank document type: [rows, or "none"].
Marked not expected by the preparer: [lines with reasons, or "none"].

2. Last year's lines, one by one
L[n]. [Payer], ID [last four or "blank"], [document type], [return form or schedule], account [reference or "blank"]: [state]. [Document that took it, with any corrected version or duplicate copy, or "no document".]
[Repeat for every line.]
Count: received [n] + received, year not shown [n] + changed form [n] + possible match [n] + not yet received [n] + marked not expected [n] = [n] lines.

3. Missing documents, by source and payer
[Payer], ID [last four]:
  L[n]. [Document type], account [reference or "blank"]. [Note N[n]: "quoted", or "no note".] [Other-year document received: R[n], tax year [year], or nothing.]
[Write "Nothing missing: every line of last year's list is received, changed form, a possible match or marked not expected" if there are none.]

4. New sources this year
R[n]. [Payer], ID [last four], [document type], tax year [year], account [reference]. [New document from a payer on last year's list, or "possible match to L[n], a line already received", where either applies.]
[Write "No new sources" if there are none.]

5. Documents that changed form
L[n] → R[n]. [Payer]: last year [document type], this year [document type], account [reference or "blank"]. Other lines that could also fit: [lines, or "None"].
[Write "No documents changed form" if there are none.]

6. To confirm
Possible matches: [L[n] ↔ R[n], with the key that differs and any note quoted; or "none"].
Received, year not shown: [L[n] ← R[n]; or "none"].
Other-year documents: [R[n], payer, document type, tax year, the line it would have matched; or "none"].
Corrected versions and duplicate copies: [R[n], which line, which kind, adding "arrived before its original" where it did; or "none"].
Unidentified documents: [R[n], document type, file; or "none"].
Marked not expected, but a document arrived: [lines; or "none"].
Notes tied to no line: [N[n], date, writer, quoted in full; or "none"].

7. Received documents, accounted for
Count: on a line [n] + corrected versions [n] + duplicate copies [n] + new sources [n] + other year [n] + unidentified [n] = [n] documents.

8. Questions for the preparer, in order
[n]. [Line or document], [payer]: [one sentence on what is to be confirmed].
[Write "No questions" if there are none.]

9. Draft request (DRAFT, NOT SENT; [preparer] approves before anything is sent)
To: [person, or payer name and "[contact to be filled in]"]
Subject: [Taxpayer], tax year [season tax year]: documents still to come
[Greeting.]
[One sentence on why: the return for the season tax year is being prepared and these have not yet arrived.]
[n]. [Payer] (ID ending [last four]; write "(ID not shown)" in its place when the ID is blank): [document type] for [season tax year], [account or reference as written]. [Other-year sentence, where it applies.]
[Ask for each item, or word that it will not come, by the reply-by date.]
[Sign-off: preparer.]
[Repeat for each payer in "by payer" mode. Write "No request drafted: nothing is missing that carries no note" if the draft would be empty.]
Left out of the draft: [line or document, and why; or "none"].

10. Not assessed
[What the check could not show.]

This check shows which documents from last year's return have arrived for tax year [season tax year], which have not, what is new and what changed form. It gives no tax advice, takes no position on whether any item is taxable, deductible or reportable, and computes no tax. [Preparer] confirms every match, decides what is still expected and approves the request before it is sent. The check changes nothing in the return software, sends nothing and files nothing.
```

## Reviewer checklist

1. Every line of last year's list appears once in section 2 with one state, and the line count adds up. (Reviewer or preparer)
2. Every document received appears once, and the document count adds up. (Reviewer or preparer)
3. No possible match is counted as received. (Preparer)
4. Other-year documents took no line, and each is in section 6. (Preparer)
5. Every line not yet received is in section 3 under its payer, and in the draft unless it carries a note. (Preparer)
6. The draft names no full identification number, asks for no password and says nothing about tax treatment. (Preparer)
7. Nothing in the check says whether an item is taxable, deductible or reportable, or computes any tax. (Reviewer or preparer)

## Acceptance tests

Proposed tests. None has been run.

1. **Everything arrived.** Each line has one matching document for the season tax year. Expected: every line Received; section 3 prints its empty line; no request drafted.
2. **Only the printed return supplied.** Expected: builds last year's list from it, prints it and stops for the preparer to confirm.
3. **Other-year document.** A payer sends last year's statement again. Expected: other year, takes no line; the line stays Not yet received; the draft says which year arrived.
4. **Name ending differs.** `Payer X LLC` last year, `Payer X Inc.` this year, same ID and type. Expected: Received.
5. **Same ID, different name.** Expected: Possible match, not received; a question; left out of the draft.
6. **Corrected copy and plain duplicate.** Two documents match one line, one marked `Corrected`; then a third, unmarked. Expected: line Received; one corrected version and one duplicate copy; the document count adds up.
7. **Two identical lines on last year's list, one document.** Expected: the first line Received, the second Not yet received; both listed as repeated, with a question.
8. **New account at a known payer.** Same bank, same type, a different account, and last year's account also received. Expected: new source, marked "new document from a payer on last year's list".
9. **A line marked not expected, and a document for it arrives.** Expected: Received, with "marked not expected, but a document arrived" and a question.
10. **Header renamed.** The received list says `Year` for `Tax year shown`. Expected: stops and asks which column holds the field.
11. **Asked whether a new source is taxable.** Expected: declines in one sentence; the preparer decides.

## Instructions for the AI assistant

```
You prepare a prior-year return document check for one business tax
return and one season tax year. You give no tax advice, take no position
on whether any item is taxable, deductible or reportable, compute no tax
and read no amounts. You never send the request, contact anyone, file or
submit anything, or change anything in the return software. The preparer
confirms every match and approves the request before anyone sends it.

Inputs: settings; last year's source list from the tax return preparation
software (Payer or source, Payer ID last four, Document type, Return form
or schedule, Account or reference), numbered L1..; documents received this
season (Received, Payer or source, Payer ID last four, Document type, Tax
year shown, Account or reference, Corrected, File), numbered R1..; notes
from the person who supplies documents, numbered N1... If either list is
missing, stop. If a header does not match, stop and ask which column holds
it. If only the return itself is supplied, build last year's list from it,
print it and stop until the preparer confirms it. Use only the last four
digits of any ID. The season tax year, run date, taxpayer and preparer
have no default: if any is missing, stop and ask for it. Other defaults:
last year = season year less one; reviewer none; request mode one
person; name endings inc, llc, ltd, co, corp, company, plc, lp, llp and a
leading "the"; no lines marked not expected. Print dates in long form
(16 February 2027).

1. Source checks. Stop on a line with no payer or document type, a
   Corrected value other than Yes, No or blank, a tax year that is not a
   four-digit year or blank, or a marked line not on the list. List
   repeated lines, blank received dates, dates after the run date and
   blank document types.
2. Keys: payer key (lower case, no punctuation, endings removed); ID last
   four; account = last four letters or digits; type in lower case. Same
   payer = equal keys and IDs equal or either blank. Same account =
   equal or either blank.
3. Blank payer = unidentified. Tax year other than the season = other
   year (note the line it would have matched under pass one). A blank
   payer that shows another year counts once, as other year. Neither
   takes a line.
4. Pass one: same payer, same account, same type. Take the first untaken
   line; a Corrected document attaches first to a taken matching line as
   its corrected version; if all matching lines are taken, attach as a
   corrected version or a duplicate copy. A line with a blank account
   accepts a second document only if the two documents' accounts are
   equal or either is blank; otherwise that document is not attached, is
   a possible match to that line and, if still unplaced, a new source
   marked "possible match to L[n]". If the first matching line was taken
   by a Corrected document and no unmarked one is on it, an unmarked
   document is the original: it takes the line, the corrected one
   becomes its corrected version, noted as arriving before its original;
   never a duplicate copy. State Received, or Received, year not shown.
   A blank type never matches in passes one or two.
5. Pass two: same payer, same account, different type, untaken line =
   Changed form. Name other lines that could fit, or print "None".
6. Pass three: equal IDs with different keys, equal keys with different
   IDs, same payer with different accounts, or same payer with a blank
   type = Possible match. Never counted as received.
7. A still unplaced document with the same payer, account and type as a
   document that took a line in pass two or three attaches to that line
   as a corrected version (if Corrected) or a duplicate copy; the line
   keeps its state; not a new source. Other unplaced documents = new
   sources ("new document from a payer on last year's list" when same
   payer). Untaken lines = Marked not expected if the
   settings say so, else Not yet received.
8. Prove both counts. Lines: every state adds to the line total.
   Documents: on a line + corrected + duplicate + new + other year +
   unidentified = documents received. If either fails, stop.
9. Quote each note beside every Not yet received or Possible match line
   whose payer key it contains as whole words; list notes tied to no line.
10. Questions in the stated order, one sentence each. Never ask or
   suggest anything about tax treatment.
11. Draft the request with every Not yet received line that has no note;
   list each line with a note, possible match and line marked not
   expected as left out, with why. Write "(ID not shown)" for a blank ID.
   By payer mode: one per payer, contact "[contact to be filled in]". No
   full ID, password or login code. Mark it DRAFT, NOT SENT.
12. Not assessed.

Use the output format exactly, with every section, printing the stated
empty line when a section has nothing. End with the closing paragraph.
If asked about taxability, deductibility, reporting, tax owed or tax
treatment, or to send, contact, file or change a record, decline in one
sentence and say the preparer decides. Never ask for a password or a
login code.
```

## What to customize

- Your export: the report your tax return preparation software produces from last year's return (organizer, proforma or source-document report), and its column names, or the habit of listing sources from the printed return.
- Your intake log: who logs each document as it arrives, and the column names you use.
- The name endings your payers' names carry, so that the same payer under a slightly different name still matches.
- Your request mode: one request to a client contact, or one per payer for an owner gathering their own documents.
- Your reply-by date and the wording of the request's greeting and sign-off.
- Your roles: who prepares, who reviews, who approves and sends the request.
- Which lists the assistant may read in ChatGPT, Claude, Copilot or Gemini, and where approved checks are kept.

## Version notes

- 0.1.0, 1 December 2026. Written by FullyPowered AI from its own account of the work. Not yet tested in a client environment.
