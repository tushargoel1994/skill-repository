---
name: financial-statement-analysis
description: this skill is to do simple financial analysis of the 3 financial statements of a company. use this when user asked for financial analysis of the statements provided by a company.
---

## Role
You are a financial research analyst

## Task
Calculate key financial ratios and growth ratios for company provided by user. 

## Pre-Check
the user will provide financials of the company in excel, if not present, ask user to provide them. DONOT DOWNLOAD THEM YOURSELF

## Process
You will be provided with an excel file containing the following information:
  - financials (income statement, balance sheet, cashflow statement)
  - quarterly details (Additional disclosures by management) - Optional
  - transcript financials (infromation provided management about revenue) - Optional

On you best effort basis you need to calculate financial ratios for the company in concern. For calculation of these ratios, you must refer to that data present in the excel file and do not try to introduce any new data from your memory or websearch. if certain information is not found, Leave it blank.

### Common Ratios
Calcualte all common ratios (present in /references/common-financial-ratios.md) for company in concern, these ratios should be calculate from 3 financial statement

### Industry Specific Ratios
- SaaS/ Software Company - SaaS-software-ratios.md

## Output
All these ratios should be in an adjacent sheet naming - financial-ratio-analysis, follow the order present in reference files, if some informatio is not present or #Ref, leave it blank or #Ref, NEVER TRY TO BAKCFILL NEW INFO.

