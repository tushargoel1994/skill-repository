---
name: extract-quarterly-details
description: Extract business and operating metrics (segment results, customers, KPIs) that are not in the three financial statements from downloaded earnings filings and presentations into an Excel sheet. Use when the user asks for business details beyond the financial statements.
---

**Task**
Extract business and operating metrics from `[TICKER]_filings` into the `quarterly_information` sheet of `[TICKER]_financials.xlsx`.

**Scope**
- Include: segment results (revenue and any reported segment profit or cost), revenue by product/geography, customer counts and distribution, retention, ARR/bookings/backlog, headcount, and other KPIs the company reports.
- Exclude: the income statement, balance sheet, cash flow statement, and their notes (already in `financials`).

**Process**
0. Inputs: the company name and output folder are required. If either is missing, stop and return an error saying so.
1. Read `[TICKER]_filings/manifest.md`. If the folder or manifest is missing, run **download-earnings-filings** with the same company name and output folder. If `[TICKER]_financials.xlsx` is missing or its `financials` sheet is empty, run **extract-financials** first. Use only files marked `downloaded`; list the rest as skipped.
2. For each quarter, read in this order:
   - `earning_presentation_[TICKER]_[FY]_[Q].*` (main source for KPIs)
   - `earnings_[TICKER]_[FY]_[Q].*` (HTML or PDF filing: key metrics and segment disclosures)
3. Write to `quarterly_information` (if it exists, add missing quarters and update existing columns when a later filing restates a value):
   - Metrics in rows, quarters in columns (oldest to newest), same layout as `financials`.
   - Group related metrics together (for example, all segment results in one section, all customer metrics in another).
   - Put the source file in each quarter's column header.
4. Rules:
   - Every value must be verifiable in a source file. Never estimate or calculate a missing value; leave it blank.
   - Quarterly values only. For Q4, use only quarterly figures reported in the Q4 presentation or filing. Do not derive them from annual figures.
   - If a later filing restates a value, use the restated value. It appears in the prior-year comparative column of that filing.
   - Do not mix GAAP and non-GAAP. Label non-GAAP metrics as such.
   - Trailing metrics go in separate rows, labeled with the period (for example, "trailing 12 months").
   - Chart values: write them only if the numbers are printed on the chart. Do not read values off the chart's scale.
   - If a metric is no longer reported, stop filling it. It is fine for rows to differ across quarters.
5. Units: money in USD millions; large volumes in millions, written as plain numbers; percentages stay as percentages.
6. Checks go in the `checks` sheet (the single checks sheet; create it if missing), in a section "quarterly_information", as Excel formulas. Layout: rows are line items (checks), columns are quarters (oldest to newest), same as the other sections:
   - Segment, product, and geography revenue sums to total revenue in `financials` (±1 rounding). Include eliminations or "other" lines before flagging a failure. Skip this check for Q4 quarters.
   - A reported percentage that can be recomputed from reported numbers matches (±0.1 pt).
   - If a check fails, re-read the source and fix the transcription. Do not adjust numbers to pass. If it still fails, leave it flagged.

**Response**
Briefly state: quarters extracted, quarters skipped, and failed checks.
