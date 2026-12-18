
## List of Additional Ratios for Software and SaaS Companies

Use this file when the company in focus is a software or SaaS company. These ratios are calculated **in addition to** those in `common-financial-ratios.md`; they do not replace them. A ratio that cannot be calculated must still be listed, marked as described in the common file.

If software or SaaS is only one segment of a diversified company, use segment data where provided. If a ratio can only be calculated at company level, state that other businesses distort it.

---

## Calculation Rules

The Calculation Rules, Standard Definitions, N/M, "Not reported" and N/A labels, and Interpretation Rules in `common-financial-ratios.md` apply here, together with the rules below.

### Source Types
| Source | Meaning | What to do |
|---|---|---|
| Financials | Can be calculated from the financial statements and their notes | Calculate. If the required line or note was not provided, mark "Not reported". |
| Company KPI | Needs a figure that companies choose whether to disclose | Use only if present in the material the user provided. Else mark "Not reported". |
| Internal | Needs data that public companies rarely disclose | Calculate only if the user provides all inputs. Else mark "Not reported". |
| Market | Needs share price or analyst estimates | Use only values the user provides, and state their date. Else mark "Not reported". |

### Company KPIs
- Never estimate or back-solve a KPI (e.g. do not treat quarterly revenue x 4 as ARR).
- Record the company's definition of each KPI. If no definition is provided, state this.
- If a definition changes between periods, flag it and do not read the change as a trend.
- If the company reports a KPI directly (e.g. NRR), show the reported value. Do not recalculate it.
- If only a threshold or approximation is disclosed (e.g. "above 120%"), show it as stated.

---

## Standard Definitions

| Term | How to calculate |
|---|---|
| Subscription Revenue | The subscription revenue line as reported. If reported as a combined line (e.g. "subscription and support"), use that line and state what it includes. |
| Subscription Cost | Cost of revenue reported against Subscription Revenue. |
| Services Revenue / Cost | Professional services revenue and its cost of revenue. N/A if the company sells no services. |
| Total Deferred Revenue | Current + non-current deferred revenue (may be labelled "contract liabilities" or "unearned revenue"). |
| RPO | Remaining Performance Obligations: contracted revenue not yet recognised, from the revenue note. |
| cRPO | The part of RPO expected to be recognised within 12 months. If the company states a different window, state it. |
| ARR | Annual Recurring Revenue, as reported by the company. |
| MRR | Monthly Recurring Revenue, as reported by the company. |
| Net New ARR | ARR at the end of the period - ARR at the start of the period. |
| S&M | Selling & Marketing Expense as reported. If only SG&A is reported, mark ratios that need S&M "Not reported". |
| Operating Expenses | All operating expenses, excluding Cost of Revenue. |
| TTM Revenue Growth | (TTM Revenue now / TTM Revenue 4 quarters earlier) - 1. Needs 8 quarters. Otherwise use the latest fiscal year against the previous one. |

---

## 1. Revenue Growth and Quality

| Ratio | Formula | Source | Notes |
|---|---|---|---|
| YoY Subscription Revenue Growth | (Subscription Revenue Q / Subscription Revenue same Q last year) - 1 | Financials | A better measure of core growth than total revenue. |
| Subscription Revenue Mix | Subscription Revenue Q / Revenue Q | Financials | Term licences recognised upfront can make revenue uneven. |
| YoY ARR Growth | (ARR / ARR same Q last year) - 1 | Company KPI | ARR is not a GAAP or IFRS measure. |
| Net New ARR | Ending ARR - Beginning ARR | Company KPI | Absolute value for the single quarter. Can show slowing momentum before ARR growth % does. |
| YoY Organic Revenue Growth | As reported by the company | Company KPI | Excludes acquisitions. State whether FX effects are also excluded. Separates growth the company built from growth it bought. |

---

## 2. Forward Revenue Visibility

RPO is not disclosed by every company. Some use exemptions for short or usage-based contracts.

| Ratio | Formula | Source | Notes |
|---|---|---|---|
| Calculated Billings | Revenue Q + (Total Deferred Revenue at end of Q - Total Deferred Revenue at start of Q) | Financials | Absolute value. Distorted by billing terms, renewal timing and acquired deferred revenue. |
| YoY Calculated Billings Growth | (TTM Billings / TTM Billings 4 quarters earlier) - 1, where TTM Billings = TTM Revenue + change in Total Deferred Revenue over the same 4 quarters | Financials | TTM smooths quarterly timing effects. Needs 8 quarters of revenue. |
| Deferred Revenue Growth Gap | YoY Total Deferred Revenue Growth - YoY Revenue Growth | Financials | In percentage points. Deferred revenue compares quarter-end balances. A persistent negative gap can signal slowing demand or a change in billing terms. |
| YoY RPO Growth | (RPO / RPO same Q last year) - 1 | Financials | Longer contracts can inflate it. |
| YoY cRPO Growth | (cRPO / cRPO same Q last year) - 1 | Financials | Less affected by contract length than total RPO. |
| cRPO Mix | cRPO / RPO | Financials | A falling share can mean a shift to longer contracts. |

---

## 3. Customer Retention and Expansion

Retention rates compare the same group of customers over time and exclude new customers. Reported periods and methods differ between companies.

| Ratio | Formula | Source | Notes |
|---|---|---|---|
| Net Revenue Retention (NRR) | (Starting ARR + Expansion - Contraction - Churn) / Starting ARR | Company KPI | Above 100% means expansion exceeds losses. May be called Net Dollar Retention or Net Expansion Rate. |
| Gross Revenue Retention (GRR) | (Starting ARR - Contraction - Churn) / Starting ARR | Company KPI | Cannot exceed 100%. Shows losses that NRR can hide. |
| Logo Churn Rate | Customers Lost / Starting Customers | Company KPI | State the period. Read with revenue retention, as lost customers vary in size. |
| YoY Customer Count Growth | (Customers / Customers same Q last year) - 1 | Company KPI | State how the company defines a "customer". |
| YoY Large Customer Growth | Growth in customers above the company's disclosed threshold (e.g. $100K ARR) | Company KPI | State the threshold. Price rises can also push customers over it. |
| Average ARR per Customer | ARR / Total Customers | Company KPI | Absolute value. Shows whether growth comes from more customers or more spend per customer. ARR and customer count must cover the same customer base. |

---

## 4. Sales Efficiency and Unit Economics

| Ratio | Formula | Source | Notes |
|---|---|---|---|
| SaaS Magic Number | (Subscription Revenue Q - Subscription Revenue Previous Q) x 4 / S&M Previous Q | Financials | If Subscription Revenue is not disclosed, use total Revenue and state this. Affected by seasonality and acquisitions. Above about 0.75 is often considered efficient. |
| CAC Payback (months) | S&M Previous Q / (Net New ARR Q x Subscription Gross Margin Q) x 12 | Company KPI | N/M if Net New ARR or Subscription Gross Margin is zero or negative. Shorter is better. If the company reports its own figure, show that and state its definition. |
| Customer Acquisition Cost (CAC) | S&M spent on acquiring new customers / New Customers Acquired | Internal | Do not use total S&M unless the user asks, as it includes spend on existing customers. |
| Customer Lifetime Value (LTV) | (Annual Revenue per Customer x Gross Margin) / Annual Revenue Churn Rate | Internal | N/M if churn is zero. Very sensitive to low churn assumptions. |
| LTV / CAC | LTV / CAC | Internal | About 3x is a common rule of thumb. |
| SaaS Quick Ratio | (New MRR + Expansion MRR) / (Churned MRR + Contraction MRR) | Internal | N/M if churned and contraction MRR total zero. Unrelated to the balance sheet Quick Ratio. |
| Burn Multiple | Net Cash Burn / TTM Net New ARR, where Net Cash Burn = -(TTM FCF) | Company KPI | N/A if TTM FCF is zero or positive (not burning cash). N/M if Net New ARR is zero or negative. Lower is better. |

---

## 5. Growth and Profitability Balance

Express growth and margins in percentage points (e.g. 25% growth + 18% margin = 43). Use TTM for both parts and show each part separately.

| Ratio | Formula | Source | Notes |
|---|---|---|---|
| Rule of 40 | TTM Revenue Growth + TTM FCF Margin | Financials | 40 or more is the common benchmark. |
| SBC-Adjusted Rule of 40 | TTM Revenue Growth + TTM (FCF - SBC) Margin | Financials | A stricter test for companies that pay heavily in stock. |
| Rule of X | (TTM Revenue Growth x Multiplier) + TTM FCF Margin | Financials | Gives growth more weight. Use a multiplier of 2 unless the user gives another, and state it. The multiplier is a judgement call. Do not apply the benchmark of 40. |

---

## 6. Delivery Margins and Operating Productivity

| Ratio | Formula | Source | Notes |
|---|---|---|---|
| Subscription Gross Margin | (Subscription Revenue Q - Subscription Cost Q) / Subscription Revenue Q | Financials | Often 75% or higher for mature SaaS. Hosting and AI computing costs can reduce it. |
| Services Gross Margin | (Services Revenue Q - Services Cost Q) / Services Revenue Q | Financials | Low or negative can be acceptable if services are a small share of revenue and help adoption. |
| Operating Expense Growth Gap | YoY Operating Expenses Growth - YoY Revenue Growth | Financials | In percentage points. A negative gap indicates operating leverage. Flag one-off items such as restructuring or impairment. |
| ARR per Employee | ARR / Average Employees | Company KPI | Absolute value. Average Employees = (opening + closing headcount) / 2 over the last year. If only period-end headcount is available, use it and state this. If ARR is not reported, show TTM Revenue per Employee and label it as such. |

---

## 7. SaaS Accounting Quality

TTM for both ratios.

| Ratio | Formula | Source | Notes |
|---|---|---|---|
| Capitalized Commissions / Amortization | TTM Commissions Capitalized / TTM Amortization of Capitalized Commissions | Financials | From the deferred contract cost note. If only total contract costs are disclosed, use them and state this. Above 1 is normal when growing. A high or rising value with slowing growth needs review. |
| Software Capitalization Rate | TTM Capitalized Software / (TTM R&D Expense + TTM Capitalized Software) | Financials | A rising rate can flatter operating margin. Assumes R&D Expense excludes the capitalized amount. N/A if nothing is capitalized and the company states it expenses these costs. |

---

## 8. SaaS Valuation

**Enterprise Value (EV)** = Market Capitalization + Total Debt + Preferred Equity + Non-controlling Interests - Cash & STI. Calculate Market Capitalization on a diluted share basis and state the share count and share price used.

| Ratio | Formula | Source | Notes |
|---|---|---|---|
| EV / ARR | EV / Latest ARR | Market | Also needs ARR (Company KPI). Compare only where ARR definitions are similar. |
| EV / NTM Revenue | EV / Next-12-Months Revenue | Market | Use only an estimate or forecast the user provides, and name its source. |
| EV / Gross Profit | EV / TTM Gross Profit | Market | Adjusts for differences in gross margin. N/M if Gross Profit is zero or negative. |
| Growth-Adjusted EV / NTM Revenue | (EV / NTM Revenue) / Expected Revenue Growth | Market | Enter growth as a whole number (25, not 0.25). N/M if expected growth is below 5%. |

---

## Interpretation Rules for SaaS Ratios

- Benchmarks in this file are rough rules of thumb. They vary with company size, customer type and pricing model. Never judge a company on a benchmark alone.
- Read related ratios together:
  - **Growth:** Subscription Revenue Growth with cRPO Growth and Calculated Billings Growth
  - **Retention:** NRR with GRR
  - **Efficiency:** SaaS Magic Number with CAC Payback and S&M % Revenue
  - **Profitability:** Rule of 40 with SBC-Adjusted Rule of 40 and YoY Diluted Share Count Growth
- For usage-based pricing, billings, deferred revenue and RPO can understate demand. State this where it applies.
- In the output, first show a summary of the core ratios: YoY Subscription Revenue Growth, YoY cRPO Growth, NRR, GRR, SaaS Magic Number, CAC Payback, Rule of 40 (standard and SBC-adjusted) and Subscription Gross Margin. Then show all ratios in the order of the categories above.
