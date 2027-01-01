---
name: "monthly-report"
description: Build a one-page monthly expense report from an expenses file (total, category table, odd rows, one suggestion). Use this whenever the user asks for a monthly report or a spending summary, or asks where their money went, even if they don't describe the format.
---

# Monthly report

Turn an expenses file (usually CSV with date, description, category, amount) into a report under one page.

If no file or figures are available, ask for them. If the month is unclear from the dates, ask which month.

## Calculate
Use code for every total and share; do not add by hand. First set aside rows with a missing amount, a missing date, or a date outside the report month, and leave them out of all totals, counts and shares. Count every other row as it appears in the file. Do not otherwise remove, merge or recategorize rows unless the user confirms. The report month is the one most dated rows fall in, unless the user names another.

## Layout, in this order
1. **Left out**: before any total, a table of row, amount and reason (missing amount, missing date, or outside the month). If none, say so.
2. **Total**: amount and number of rows counted.
3. **Category table**: category, amount, share; biggest first.
4. **Odd rows**: a table of row, amount and a short reason, for counted rows only.
5. **One suggestion**: a single action tied to something found in this month's data.

Use US dollars unless the user says otherwise.

Show every amount with two decimal places.
Use the layout in references/report-template.md.

## Odd rows: always check
- **Same charge twice**: same description and amount, on the same day or again within the month. Call it a possible duplicate, since it may be two real purchases or two subscriptions.
- **Wrong category**: a merchant filed differently from its other rows, or a category that clearly doesn't fit.
- **Unusual amount**: far larger than the other rows, or very different from the same merchant's usual price.

If nothing turns up, say so.

## Output
Make an editable document if the tools allow, otherwise reply in chat. Check the page count when possible and trim explanations first if it runs over. Keep the reply to a line or two.
