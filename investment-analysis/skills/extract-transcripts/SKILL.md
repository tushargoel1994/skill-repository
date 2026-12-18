---
name: extract-transcripts
description: Extract clear numbers and quantitative guidance from earnings call transcripts that are not already in the company's financials workbook into an Excel sheet. Use when the user asks for additional numbers or guidance from transcripts.
---

**Task**
Extract numbers that management states on earnings calls and that are not already in `[TICKER]_financials.xlsx`. Write them to the `transcripts` sheet of that workbook.

**Scope**
- Include only clearly stated numbers:
  - Quantitative guidance and outlook (metric, period, and range or value).
  - Quantified statements not in the filings (customer wins, deal sizes, growth by product, buyback or M&A amounts).
  - Numbers given in analyst Q&A answers.
- Exclude qualitative commentary and qualitative guidance.

**Process**
1. Check the inputs:
   - The company name and output folder are required. If either is missing, stop and return an error saying so.
   - `[TICKER]_filings/` or `manifest.md` missing: run **download-earnings-filings** with the same company name and output folder.
   - `[TICKER]_financials.xlsx` missing or `financials` sheet empty: run **extract-financials**.
   - `quarterly_information` sheet empty: run **extract-quarterly-details**.
   - Use only transcripts (`transcript_[TICKER]_[FY]_[Q].*`) marked `downloaded` in the manifest. List the rest as skipped. If none are `downloaded`, stop and report that no transcripts are available.
2. Read `financials` and `quarterly_information`. This is what is already present. Do not add it again.
3. Process one transcript at a time, oldest to newest. After each one, write its quarter to the sheet and save the workbook.
4. Write to `transcripts` (if it exists, add missing quarters and update existing columns if a value was restated; guidance changes are the exception, see Rules):
   - Items in rows, quarters in columns (oldest to newest), same layout as the other sheets.
   - Sections by type: guidance, revenue, costs, corporate actions, other.
   - For each item, include the speaker or transcript section as the source.
5. Rules:
   - Every value must be stated in the transcript. Never estimate or calculate; leave it blank.
   - Guidance: one row per guided metric and period. If a later call changes it, add a separate row labeled "updated guidance". Do not overwrite the earlier row.
   - Do not mix GAAP and non-GAAP. Label non-GAAP values.
   - Money in USD millions. Percentages stay as percentages.
6. Checks go in the `checks` sheet (the single checks sheet; create it if missing), in a section "transcripts", as Excel formulas. Layout: rows are line items (checks), columns are quarters (oldest to newest), same as the other sections:
   - A number in the transcript that also exists in `financials` or `quarterly_information` must match. Flag any difference. Do not overwrite the filing value.
   - If a check fails, re-read the transcript and fix the transcription. If it still fails, leave it flagged.

**Response**
Briefly state: quarters processed, quarters skipped, updated guidance found, and failed checks.