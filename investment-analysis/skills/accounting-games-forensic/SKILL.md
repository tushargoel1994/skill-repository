---
name: accounting-games-forensic
description: Forensic screen for accounting games - omitted financials, sales vs. receivables/inventory growth gaps, accruals, expectations management, SBC treatment, and stock-split patterns. Use when testing earnings quality and spotting aggressive accounting.
metadata:
  category: Accounting & Financial Health
---

Act as a forensic financial analyst. Answer all of the questions for [Company Name/Ticker].

1. Does the company leave its balance sheet, cash flow statements, or other financials out of its quarterly earnings releases? Any going-concern language or flags in the auditor's report?
2. Gap between sales and receivables growth, calculate the CAGR from the financial revenues? If the L10Y does not exist then simply do not include it. Here is the output prompt:Sales Growth L5Y: [(Last year sales revenue/LFY-5 sales revenue)^(1/5) - 1)% ], L10Y: [(Last year sales revenue/LFY-10 sales revenue)^(1/10) - 1)% ]
   Receivables Growth L5Y: [(Last year accounts receivables revenue/LFY-5 accounts receivables revenue)^(1/5) - 1)% ], L10Y: [(Last year accounts receivables revenue/LFY-10 accounts receivables revenue)^(1/10) - 1)% ]4
3. Gap between sales and inventory growth percentages, calculate the CAGR from the financial revenues? If the L10Y does not exist then simply do not include it. Here is the output prompt:
   Sales Growth L5Y: [ (Last year sales revenue/LFY-5 sales revenue)^(1/5) - 1)% ]
   Inventory Growth L5Y: [ (Last year inventory growth revenue/LFY-5 inventory growth revenue)^(1/5) - 1)% ]
4. Trend in accruals year over year? Does CFO regularly fall short of net income?
5. Signs management manages Wall Street expectations rather than letting results stand?
6. Is stock-based compensation properly expensed? What are the valuation assumptions?
7. Are there any concepts that do not make business sense?
8. Are there trends in stock splits, window dressings?

For all questions these rules MUST be followed: If information is not available do not include it within the answer. Group each answer under its own bold headline that names the question. Keep all bullets for a question inside that question's block. Keep any explanation to 1-2 lines and only where needed. No need to show how CAGR is calculated just the calculation itself. Provide only the completed figure. Do not restate the question, and include no excess or in-between information. Exclude explanations when possible and ensure to provide the numerical figures. Each answer should be in its own line or dimension so that it is simple to understand which question is being answered. A question should be answered in one cohesive bullet point.  
**Mandatory Multi-Year Search**: "You must explicitly search for and aggregate data from the last 10 individual fiscal years to calculate L10Y and L5Y averages; do not report 'Not Available' if the company has filed 10-K reports for those periods."  
**Zero-Tolerance for Omissions**: "Verify the company's founding or IPO date; if the company existed during the L10Y or L5Y periods, you must provide the corresponding data." If Sales data exists for 5Y and 10Y period, accounts receivables and inventory data should exist and verify multiple sources to make sure if there is any discrepancy if that data is not available.  
Split answers in headings:

1. Financial Statements Released
2. Gap Between Sales and Receivables Growth
3. Gap Between Sales and Inventory Growth
4. Trend in Accruals
5. Managing Wall Street Expectations
6. Stock-Based Compensation
7. Nonsensical Business Concepts
8. Trends in Stock Splits
