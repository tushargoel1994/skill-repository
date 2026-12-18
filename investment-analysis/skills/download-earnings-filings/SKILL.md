---
name: download-earnings-filings
description: Download a company's last 12 quarters of earnings presentations, SEC filings, and analyst call transcripts, and its last 2 annual reports. Use when the user asks to download or collect earnings filings, financials, or transcripts for a company.
---

**Task**
Download the company's earnings documents and save them in one folder, with a manifest of what was downloaded.

**Inputs**
- Company name from the user (required).
- Output folder from the user (required).
- If either is missing, stop and return an error saying that the company name and output folder are required. Do not guess or ask follow-up questions.
- Ticker symbol: look it up via web search. Ask the user only if it is ambiguous.
- Write the company name, ticker, and output folder at the top of `manifest.md` so the later skills can read them.

**Rules**
- Use fiscal year and fiscal quarter, as the company labels them.
- Keep the original file format (HTML or PDF). Do not convert.
- Do not overwrite existing files.

**Process**
1. Create the folder `[TICKER]_filings` inside the output folder if it does not exist.
2. Download the last 12 quarters of each item below.

   | Document | Source | File name |
   |---|---|---|
   | Earnings presentation | Company investor relations (IR) site | `earning_presentation_[TICKER]_[FY]_[Q]` |
   | Earnings filing | SEC EDGAR | `earnings_[TICKER]_[FY]_[Q]` |
   | Analyst call transcript | Company IR site | `transcript_[TICKER]_[FY]_[Q]` |
   | Annual report (last 2 years) | Company IR site (or the annual filing) | `Annual_Report_[TICKER]_[FY]` |

   Earnings filing by company type:
   - US company: 10-Q for Q1–Q3, 10-K for Q4.
   - Foreign company: 6-K (quarterly results) for Q1–Q3, 20-F for Q4.

   Add the original extension to each file name. Example: `earning_presentation_NOW_2026_Q3.pdf`

3. How to download:
   - EDGAR: use the EDGAR API if possible.
   - Everything else, or if the API fails: open Chrome and download from the IR site.
   - If a download fails, retry once. If it fails again, mark it as failed and move on.
4. Write `[TICKER]_filings/manifest.md` with one row per document: file name, source URL, status (`downloaded`, `missing`, or `failed`).
   Update each row's status as you go.
5. Close any browser tab you opened.

**Response to user**
Keep it brief: what was downloaded, and what is missing or failed. Do not repeat the whole manifest.
