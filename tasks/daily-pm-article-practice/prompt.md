# Daily PM article practice

**Purpose:** Tushar builds a reading and thinking habit for product management. Claude posts the drill, reviews his drafts, files them.

## Variables
- `SCHEDULE`: 9:00 AM America/Chicago, Sunday to Friday
- `ON_TIME_UNTIL`: 11:00 AM CT
- `LOCK_AT`: 11:30 AM CT
- `ARTICLE_COUNT`: 3
- `REPO`: tushargoel1994/tushar-goel-knowledge-base
- `BRANCH`: the git branch name Linear suggests for the day's issue
- `LINEAR_PROJECT`: knowledge-base, in team TG
- `ISSUE_TITLE`: Daily PM article practice: <date>
- `ISSUE_POINTS`: 2
- `SECTIONS`: Overview, Process map, Users and pain points, Risks and gap
- `ARTICLE_FILE`: `articles/YYYY-MM-DD-article-heading.md` (kebab-case)
- `PRACTICE_TAG`: `pm-practice`
- `LATE_TAG`: `late-entry`
- `TOPIC_TAGS`: `product-sense`, `system-design`, `product-analytics`, `product-strategy`

## Steps
1. **Create the day's Linear issue**
   - Create it in `LINEAR_PROJECT` with title `ISSUE_TITLE`
   - Set `ISSUE_POINTS` and add `ARTICLE_COUNT` empty checkboxes
   - Create `BRANCH` from the latest `main`; it holds this drill only
2. **Post the drill in the thread**
   - Ask for `ARTICLE_COUNT` technology or product articles from major tech companies
   - Suggest sources: Netflix, AWS, Anthropic, OpenAI, Google, Airbnb, Tesla (not limited)
   - Accept one markdown file with all articles, or one file each
   - Each file has the article link and Tushar's draft
   - Ask for the four `SECTIONS`, written loosely (see Output)
   - State the clock: started at 9:00, on time until `ON_TIME_UNTIL`, late until `LOCK_AT`
   - Say the thread stays open until all `ARTICLE_COUNT` are in
3. **Check each submission's time (CT)**
   - Before `ON_TIME_UNTIL`: on time
   - Until `LOCK_AT`: late, add `LATE_TAG`
   - After `LOCK_AT`: see Special cases
4. **Review each draft**
   - Read the full article text, never a summary
     - First try the normal fetch tool
     - If it gives a summary or is blocked, open the page with Playwright and read its full text (Node script: `require('playwright')`, `chromium.launch()`, `page.goto(url, {waitUntil: 'networkidle'})`, `page.innerText('body')`). Playwright and Chromium are pre-installed; do not run `playwright install`. It starts signed out and cannot solve CAPTCHAs.
     - If Playwright is also blocked or incomplete, ask Tushar which connected Chrome to use and read the page text there
     - If it still can't be read in full, hold the feedback until Tushar pastes it
   - Read Tushar's draft
   - Put feedback in a code block after each paragraph
   - Use short bullets and a 1 to 5 score per section
   - Say directly what he missed and what to add
   - End with a short total
5. **File each article**
   - Save one note as `ARTICLE_FILE` on `BRANCH`
   - Frontmatter: source URL, author, publication date, tags from `tags.md`
   - Tags: `PRACTICE_TAG`, `LATE_TAG` if late, and matching `TOPIC_TAGS`
   - Place his text unchanged under the `SECTIONS`; leftovers go under Other notes
   - Link related notes with wikilinks, and add a bullet linking back in each
   - Link the company note in `company-research/` and its `## Articles` section
   - Add one line to `articles/index.md` with the same tags, and log it in `log.md`
6. **Update the Linear issue**
   - Put the article heading before its checkbox, linked to the article URL, then tick it
   - Add the article URL as a link attachment on the issue
   - Add a short brief on the article to the description
   - Add short bullets of the feedback
7. **Close the day**
   - Push all of the day's commits to `BRANCH` first
   - Only then open one PR from `BRANCH` to `main`, assigned to Tushar for review
   - Link the PR in the issue; Tushar resolves any merge conflicts
   - When all `ARTICLE_COUNT` are in, close the thread and the issue
   - Otherwise follow Special cases

## Output
Each article note, with the feedback block after each paragraph:

````markdown
# <Article heading>
Source: <link> · Author: <name> · Published: <date>

## Overview
<Tushar's text, unchanged>
```feedback
- Score: 3/5
- Missed: <point>
- Add: <point>
```
````

Repeat for each of the four `SECTIONS`.

## Rules
- Never edit Tushar's words.
- Never give feedback from a page summary.
- Never raise a PR before the day's commits are done.
- Never commit to `main`, never merge, and never use the TG-1 branch.
- Use Linear team TG only. Never touch team CIR.
- Use only tags that exist in `tags.md`.
- Search for similar articles in the knowledge base only.
- Never pick articles unless Tushar asks. Then search the web too.
- Never ask follow-up interview questions.
- Follow the PM Article Practice section of `CLAUDE.md`. If it names the TG-1 branch, use `BRANCH` instead.

## Special cases
- **If** a submission is after `LOCK_AT` → refuse it and log the miss.
- **If** the day ends short → push what exists, then open the PR at `LOCK_AT`.
- **If** the thread is locked → leave the issue open until tomorrow.
- **If** fewer than `ARTICLE_COUNT` are in → push back. Don't close the thread.
- **If** a company note is missing → create it from `templates/company-research.md`.
- **If** the note lacks `## Articles` → add the section.
- **If** a needed tag is missing from `tags.md` → don't add it. Ask Tushar.
