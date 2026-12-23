---
name: "job-scoring"
description: "Score one job against Tushar's filters and rubric and return Apply, Maybe or Skip. Use for a pasted job link, text, or company and title, or when job-screening needs a verdict on one role. Only scores; never creates issues or edits sheets."
---

# Job Scoring

**Purpose:** one job in, one verdict out, based on the full job description and the rules in Linear and Google Sheets.

## Variables

- `RULES_PROJECT` = Linear project "job applications" (team TG).
- `FILTER_DOC` = document "Job Filter Profile" in `RULES_PROJECT`.
- `RUBRIC_DOC` = document "Job Scoring Rubric" in `RULES_PROJECT`.
- `COMPANIES_TAB` = tab `companies` (columns: company, list, reason, date added) in the Google Sheet "Shown Roles" (file ID `1f4pOITn24sCoZ3LSfeeHd8lydo4N-EflbccIkbobLn8`). List is Dream or Blocked.

## Steps

1. **Take the job**
   - Accept a link, pasted job text, or company and title.
   - Pasted text counts as the full description.
2. **Load the rules (fresh every run)**
   - Read `FILTER_DOC` and `RUBRIC_DOC` from Linear, and `COMPANIES_TAB` from the sheet with the Google Sheets connector.
   - Read Linear for rejections in the last 30 days at the company (stage Rejected).
3. **Run the cheap filters**
   - Blocked company, excluded title, above-level title, recent rejection.
   - Any fail: stop with Skip and name the rule. No description needed.
4. **Read the full description**
   - Try in order, stopping at the first exact match (same company, same title):
     1. The company careers site or its job board (Workday, Greenhouse, Lever, Ashby, SmartRecruiters)
     2. A web search for the exact title and company
     3. The link itself
     4. Playwright, if steps 1 to 3 fail or return only a summary, a login page or no description (typical for JavaScript-loaded career sites). Open the careers-site posting or the link and read the page text.
        - Run a short Node script: `require('playwright')`, `chromium.launch()`, `page.goto(url, {waitUntil: 'networkidle'})`, then `page.innerText('body')`. Playwright and Chromium are pre-installed; do not run `playwright install`.
        - It starts signed out and cannot solve CAPTCHAs. A removed posting, login wall or block still counts as a failure.
     5. Claude in Chrome or the built-in browser, if the laptop is connected
   - Extract: location, work model, salary, years required, must-haves, sponsorship, citizenship, clearance, sector.
   - If every source fails, stop and ask for the pasted text. Never score from the title or company.
5. **Apply the hard filters**
   - Use the posting: no sponsorship, citizenship, permanent residency, clearance, defense, nuclear or space, salary top below the floor.
   - Any fail: stop with Skip and quote the posting line.
6. **Score against the rubric**
   - Give points per row of `RUBRIC_DOC`, each with a quoted line from the posting.
   - Dream company: full points on the sector row.
   - Location never changes the score. Report the tier from `FILTER_DOC` only.
7. **Return the verdict** using the Output layout.

## Output

```
**Verdict:** Apply | Maybe | Skip  (score N/100)
**Role:** Company, Title, City or Remote, Tier N, salary or "salary not listed"
**Description source:** careers site | web search | link | playwright | pasted text | browser
**Filters:** passed | failed: <rule> ("<posting line>")
**Score:** Experience N/30, Role N/25, AI/data/platform N/20, Edge N/15, Sector N/10
**Evidence:** one quoted line per row
**Top gaps:** up to 3
**Unknown:** e.g. sponsorship not stated, salary not listed
**Career page link:** URL, only if the exact posting is on the company's own site
```

## Rules

- Never score without the full description.
- Never create Linear issues, edit sheets, apply, or contact anyone.
- Never put rules, weights or company names in this file. They live in `FILTER_DOC`, `RUBRIC_DOC` and `COMPANIES_TAB`.
- Never mention work authorization in a resume.

## Special cases

- **If** Linear or the sheet cannot be read → stop and say which. Do not use an old copy.
- **If** a company is on both lists → treat it as Blocked and say so.
- **If** only a recruiter message exists → score what it says and list the rest as Unknown.
- **If** salary is not listed → keep the role and mark "salary not listed".
