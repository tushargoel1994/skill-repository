
## List of Common Financial Ratios for all companies

Calculate the following ratios for every company the user gives, except where the Financial Companies exception applies. A ratio that cannot be calculated must still be listed, marked as described in the Calculation Rules.

### Financial Companies Exception
For banks, insurers and lenders, mark the following as "N/A (financial company)":
- Gross Profit Margin, Operating Margin, (EBT - Non-operating Income) / Revenue, EBITDA Margin, Incremental Operating Margin
- All Balance Sheet ratios except Goodwill (+ Intangibles) / Total Assets
- CFO / Net Profit, SBC / CFO, all Capex ratios, all FCF ratios, (Dividends + Buybacks) / FCF, Acquisition Spend / CFO
- DSO, DIO, DPO, Cash Conversion Cycle, Receivables and Inventory growth gaps, Accrual Ratio
- EBIT / Interest Expense, Net Debt, Net Debt / EBITDA, ROIC, ROIC excluding Goodwill, Asset Turnover

For diversified companies with a large lending or insurance arm, calculate the ratios and state that the financial arm distorts them.

---

## Calculation Rules

### Periods
- **Quarter (Q):** a single 3-month period.
- **TTM (trailing twelve months):** sum of the last 4 single quarters. Applies to Income Statement and Cashflow Statement items only. Balance Sheet items are never summed.
- **YoY:** a quarter compared with the same quarter of the previous year.
- **QoQ:** a quarter compared with the immediately preceding quarter.
- **Year-to-date data:** first check whether the figures provided are single-quarter or year-to-date (10-Q cashflow statements are usually year-to-date). If year-to-date, Single Quarter = Current YTD - Previous YTD within the same fiscal year. Q1 needs no adjustment.
- **Q4:** if not provided, Q4 = Full Fiscal Year - 9-month YTD. Do not derive Q4 EPS or Q4 share count by subtraction. Use the reported figure, else mark "Not reported".
- **Annual data only:** use fiscal year figures in place of TTM, skip QoQ ratios, and state this in the output.

### Which period to use
- **Income Statement margins and expense %:** single quarter.
- **Balance Sheet ratios:** quarter-end balances.
- **Ratios using both a flow (Income Statement or Cashflow) and a balance:** TTM flow with the average balance.
- **Cashflow ratios:** TTM.

### Average Balance
Average of the 5 quarter-end balances covering the TTM period (opening balance + 4 quarter-ends). If all 5 are not available, use (Opening Balance + Closing Balance) / 2, where Opening is the balance 4 quarters earlier. If the opening balance is not available, mark the ratio "Not reported".

### Growth
Growth % = (Current Value - Prior Value) / Prior Value
- If the prior value is zero or negative, show "N/M" and report the two absolute values.

### Labels for values that cannot be shown
- **N/M (not meaningful):** the data exists, but a zero, negative or very small denominator makes the result misleading. State the reason.
- **Not reported:** the required data is missing. Never assume it is zero.
- **N/A:** the item does not apply to the business (e.g. DIO for a company that holds no inventory).
- A negative result with a positive denominator (e.g. negative margin, negative ROA) is meaningful. Show it.

---

## Standard Definitions

Use these definitions in every formula below. Count each balance sheet item only once.

| Term | How to calculate |
|---|---|
| Cash & STI | Cash and cash equivalents + short-term marketable securities. Exclude restricted cash and long-term investments. |
| Short-Term Debt | Short-term borrowings + commercial paper + current portion of long-term debt + current finance lease liabilities |
| Total Debt | Short-Term Debt + long-term debt + non-current finance lease liabilities |
| Leases | US GAAP: operating lease liabilities are not part of debt. IFRS 16: include all lease liabilities in Short-Term Debt and Total Debt. State which treatment was used. |
| Net Debt | Total Debt - Cash & STI. A negative value is reported as "Net Cash". |
| EBIT | Operating Income as reported |
| D&A | Depreciation + amortization of property, equipment, software and intangibles (from the Cashflow Statement). Exclude amortization of debt costs and deferred contract costs where shown separately. |
| EBITDA | EBIT + D&A. Do not add back stock-based compensation or "one-off" items. |
| SBC | Stock-based compensation (from the Cashflow Statement) |
| Capex | Purchases of property and equipment + capitalized software and development costs + purchases of intangible assets. Count each once. Exclude business acquisitions. Do not deduct proceeds from asset sales. |
| Free Cash Flow (FCF) | CFO - Capex. Do not deduct expensed R&D, because CFO already includes it. |
| Diluted Shares | Weighted average diluted shares outstanding. For TTM, use the average of the 4 quarters. Restate all periods for stock splits. |

---

## Income Statement

Single quarter unless stated otherwise.

### Growth
| Ratio | Formula | Notes |
|---|---|---|
| QoQ Revenue Growth | (Revenue Q - Revenue Previous Q) / Revenue Previous Q | Affected by seasonality. Never interpret it without YoY growth. |
| YoY Revenue Growth (across quarters) | (Revenue Q - Revenue same Q last year) / Revenue same Q last year | |
| 3-Year Revenue CAGR | (TTM Revenue now / TTM Revenue 3 years ago)^(1/3) - 1 | Needs 16 quarters. Otherwise use the latest fiscal year and the one 3 years before it. |
| YoY Gross Profit Growth | Growth in Gross Profit vs same Q last year | |
| YoY Operating Income Growth | Growth in EBIT vs same Q last year | |
| YoY Diluted EPS Growth | Growth in Diluted EPS vs same Q last year | N/M if prior EPS is zero or negative. |
| YoY Diluted Share Count Growth | Growth in Diluted Shares vs same Q last year | Positive means dilution. In loss periods, diluted shares usually exclude options and unvested stock, so flag periods where the company moves between profit and loss. |

### Margins and Expenses
| Ratio | Formula | Notes |
|---|---|---|
| Gross Profit Margin | (Revenue - Cost of Revenue) / Revenue | If Cost of Revenue is not disclosed, mark "Not reported". |
| R&D % Revenue | R&D Expense / Revenue | N/A if the company has no R&D. |
| Selling & Marketing % Revenue | Selling & Marketing Expense / Revenue | If only SG&A is reported, show SG&A % Revenue instead of splitting it. |
| General & Admin % Revenue | G&A Expense / Revenue | Same SG&A rule as above. |
| SBC % Revenue | SBC / Revenue | SBC is usually already included in the expense lines above. Do not add it again. |
| Operating Margin | EBIT / Revenue | |
| EBITDA Margin | EBITDA / Revenue | |
| Incremental Operating Margin | (EBIT Q - EBIT same Q last year) / (Revenue Q - Revenue same Q last year) | N/M if revenue fell, or grew by less than 2%. |
| (EBT - Non-operating Income) / Revenue | Adjusted EBT / Revenue, where Adjusted EBT = EBT - net non-operating items other than interest expense | Non-operating items include interest income, investment gains and losses, FX gains and losses and other income or expense. Remove both gains and losses. Interest expense stays deducted. If interest expense is only reported net of interest income, state this. |
| Net Profit Margin | Net Profit / Revenue | |
| Effective Tax Rate | Income Tax Expense / EBT | N/M if EBT is zero or negative. Flag large changes and look for one-off tax items. |

### Debt Servicing
| Ratio | Formula | Notes |
|---|---|---|
| Interest Coverage (EBIT / Interest Expense) | TTM EBIT / TTM Interest Expense | If there is no interest expense, show "N/M (no interest expense)". If only net interest is reported, state this. |

---

## Balance Sheet

Quarter-end balances.

| Ratio | Formula | Notes |
|---|---|---|
| Quick Ratio | (Cash & STI + Accounts Receivable) / Current Liabilities | Below 1 is not automatically bad if the company collects from customers before paying suppliers. |
| Current Ratio | Current Assets / Current Liabilities | Same note as Quick Ratio. |
| Cash & STI / Total Assets | Cash & STI / Total Assets | |
| Working Capital / Total Assets | (Operating Current Assets - Operating Current Liabilities) / Total Assets | Operating Current Assets = Current Assets - Cash & STI. Operating Current Liabilities = Current Liabilities - Short-Term Debt - current operating lease liabilities (under IFRS 16, lease liabilities are already in Short-Term Debt). Negative can be favourable if driven by deferred revenue or supplier credit. |
| Goodwill (+ Intangibles) / Total Assets | (Goodwill + Intangible Assets) / Total Assets | |
| Short-Term Debt / Cash & STI | Short-Term Debt / Cash & STI | Above 1 means liquid assets do not cover debt classed as short-term. |
| Short-Term Debt / Total Debt | Short-Term Debt / Total Debt | Show "N/M (no debt)" if Total Debt is zero. Read together with Short-Term Debt / Cash & STI. |
| Net Debt | Total Debt - Cash & STI | Absolute value, not a ratio. |
| Debt / Equity | Total Debt / Shareholders' Equity | N/M if equity is zero or negative. Flag if equity is below 10% of Total Assets. Check whether buybacks caused the low equity. |

---

## Cashflow Statement

TTM for all ratios.

### Earnings Quality
| Ratio | Formula | Notes |
|---|---|---|
| CFO / Net Profit | TTM CFO / TTM Net Profit | N/M if Net Profit is zero or negative. Flag if Net Profit is below 1% of Revenue. SBC and delayed supplier payments can inflate it. |
| SBC / CFO | TTM SBC / TTM CFO | N/M if CFO is zero or negative. |
| Accrual Ratio | (TTM Net Profit - TTM CFO) / Average Total Assets | Higher positive values mean earnings rely more on non-cash accruals. |

### Capital Expenditure
| Ratio | Formula | Notes |
|---|---|---|
| Capex / Revenue | TTM Capex / TTM Revenue | |
| Capex / D&A | TTM Capex / TTM D&A | Below 1 for several years can suggest under-investment. D&A that includes acquired intangibles lowers this ratio. |
| Capex / CFO | TTM Capex / TTM CFO | N/M if CFO is zero or negative. |

### Free Cash Flow
| Ratio | Formula | Notes |
|---|---|---|
| Free Cash Flow | TTM CFO - TTM Capex | Absolute value, not a ratio. |
| FCF / Revenue (FCF Margin) | TTM FCF / TTM Revenue | |
| (FCF - SBC) / Revenue | (TTM FCF - TTM SBC) / TTM Revenue | Treats stock pay as if it were a cash cost. |
| FCF per Share | TTM FCF / TTM Diluted Shares | |
| FCF per Share Growth | Growth in TTM FCF per Share vs the TTM value 4 quarters earlier | N/M if the prior value is zero or negative. Needs 8 quarters. |

### Capital Allocation
| Ratio | Formula | Notes |
|---|---|---|
| (Dividends + Share Buybacks) / FCF | (TTM Dividends Paid + TTM Share Repurchases) / TTM FCF | Use cash amounts as positive numbers. N/M if FCF is zero or negative, and report the amounts. Above 1 means payouts exceeded FCF. Check Diluted Share Count Growth to see if buybacks only offset dilution. |
| Acquisition Spend / CFO | TTM cash paid for acquisitions, net of cash acquired / TTM CFO | N/M if CFO is zero or negative. FCF excludes growth that was bought. Acquisitions paid in stock do not appear here. |

---

## Income Statement - Balance Sheet Relationship

### Working Capital Efficiency
TTM flows, Average Balances, 365 days.

| Ratio | Formula | Notes |
|---|---|---|
| DSO (Days Sales Outstanding) | Average Accounts Receivable / TTM Revenue x 365 | |
| DIO (Days Inventory Outstanding) | Average Inventory / TTM Cost of Revenue x 365 | N/A if the business holds no inventory. |
| DPO (Days Payable Outstanding) | Average Accounts Payable / TTM Cost of Revenue x 365 | An approximation, as payables can include non-inventory purchases. |
| Cash Conversion Cycle | DSO + DIO - DPO | If DIO is N/A, use DSO - DPO and state this. If any input is "Not reported", mark the cycle "Not reported". |
| Receivables Growth Gap | YoY Accounts Receivable Growth - YoY Revenue Growth | In percentage points. AR compares quarter-end balances. A persistent positive gap can mean slower collections or aggressive revenue recognition. |
| Inventory Growth Gap | YoY Inventory Growth - YoY Revenue Growth | In percentage points. A persistent positive gap can mean weakening demand or deliberate stocking. |

### Leverage
| Ratio | Formula | Notes |
|---|---|---|
| Net Debt / EBITDA | Net Debt (latest quarter-end) / TTM EBITDA | Uses the latest balance, not an average. N/M if EBITDA is zero or negative. If Net Debt is negative, show "Net Cash". |

### Returns
| Ratio | Formula | Notes |
|---|---|---|
| ROIC | NOPAT / Average Invested Capital (see below) | N/M if Average Invested Capital is zero or negative. |
| ROIC excluding Goodwill | NOPAT / (Average Invested Capital - Average Goodwill) | N/M if the denominator is zero or negative. The gap to ROIC shows the effect of acquisition prices. |
| ROE | TTM Net Profit to common shareholders / Average Shareholders' Equity | N/M if average equity is zero or negative (a loss on negative equity would otherwise show a positive ROE). Flag if equity is below 10% of Total Assets. |
| ROA | TTM Net Profit / Average Total Assets | |
| Revenue / Total Assets (Asset Turnover) | TTM Revenue / Average Total Assets | |

#### How to calculate ROIC
1. **Tax Rate:** TTM Income Tax Expense / TTM EBT. If TTM EBT is zero or negative, or the rate is below 0% or above 40%, use the statutory rate of the company's home country (21% for US federal) and state this.
2. **NOPAT:** TTM EBIT x (1 - Tax Rate). If TTM EBIT is negative, NOPAT = TTM EBIT (no tax benefit assumed).
3. **Excess Cash:** Cash & STI - 2% of TTM Revenue, with a minimum of zero. The 2% is an assumed level of cash needed to run the business.
4. **Invested Capital (at each quarter-end):** Total Debt + Total Equity (including non-controlling interests) - Excess Cash. Use the TTM Revenue of the latest period for every quarter-end in the average.
5. **ROIC:** NOPAT / Average Invested Capital.

---

## Interpretation Rules
- Judge each ratio by its trend over at least 8 quarters where available. If fewer are available, state this.
- Compare with peers only when the user provides peer data.
- Do not call a ratio good or bad from a single value. Read related ratios together (e.g. CFO / Net Profit with Accrual Ratio, DSO and DPO).
- List all assumptions, substitutions and N/M reasons in the output.
