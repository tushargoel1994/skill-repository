---
name: extract-financials
description: Extract income statement, balance sheet, and cash flow statement from downloaded SEC filings into an Excel workbook with checks. Use when the user asks to extract financial statements for a company.
---

**Task**
Extract the three financial statements from `[TICKER]_filings` into `[TICKER]_financials.xlsx`, saved in the same output folder as `[TICKER]_filings`.

**Process**
0. Inputs: the company name and output folder are required. If either is missing, stop and return an error saying so.
1. Read `[TICKER]_filings/manifest.md`. If the folder or manifest is missing, run the **download-earnings-filings** skill first with the same company name and output folder. Use only files marked `downloaded`; list the rest as skipped.
2. Read each earnings filing (`earnings_[TICKER]_[FY]_[Q].*`, HTML or PDF) and extract the three statements.
3. Convert to quarterly numbers:
   - Income statement: use the three-month column. Q4 = full year (10-K or 20-F) minus Q1–Q3.
   - Cash flow: quarterly filings are year-to-date. Quarter = current YTD minus prior YTD. Q4 = full year minus nine months.
   - Balance sheet: use period-end values as reported.
   - If a quarter is restated, use the restated figure. It appears in the prior-year comparative column of a later filing.
   - If a quarter cannot be derived because the earlier filings it needs are not downloaded, leave it blank and list it as skipped.
4. Write the workbook (if it exists, add missing quarters and update existing columns when a later filing restates a value):
   - `financials`: quarterly numbers only. Income statement, then cash flow, then balance sheet. Line items in rows, quarters in columns (oldest to newest). Same label for the same item in every quarter.
   - `cumulative`: year-to-date numbers as reported, labeled cumulative. Only if the filings report them.
   - `checks`: the single checks sheet for the whole workbook (see step 6). Layout: rows are line items (checks), columns are quarters (oldest to newest), same as `financials`. Each skill adds its own section on this sheet using the same layout.
5. Units and signs: USD millions. Expenses, tax, and cash outflows are negative.
6. In `checks`, create a section "financials" with Excel formulas (calculated minus reported) and a pass/fail flag per quarter:
   - Income statement: operating income and net income recalculated. Difference 0 (±1 rounding).
   - Balance sheet: current assets, total assets, current liabilities, total liabilities, and assets = liabilities + equity. Difference 0 (±1).
   - Cash flow: CFO + CFI + CFF (+ FX effect) = change in cash. Difference 0 (±1).
   - Ending cash on cash flow vs balance sheet: within 1%.
   - Net income on income statement = net income on cash flow.
7. If a check fails, re-read the source and fix the transcription. Never adjust numbers to pass a check. If it still fails, leave it flagged.

**Response**
Briefly state: quarters extracted, quarters skipped, and checks that failed.
