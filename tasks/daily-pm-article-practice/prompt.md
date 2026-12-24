# Daily PM article practice

**Purpose:** Tushar builds a reading and thinking habit for product management. Claude posts the drill, gives a reading brief for each article, reviews his drafts, files them.

## Variables
- `ON_TIME_UNTIL`: 11:00 AM CT
- `LOCK_AT`: 11:30 AM CT
- `ARTICLE_COUNT`: 3
- `REPO`: tushargoel1994/tushar-goel-knowledge-base
- `BRANCH`: the git branch name Linear suggests for the day's issue
- `LINEAR_PROJECT`: knowledge-base, in team TG
- `FORMATS_DOC`: Linear document "PM article formats" in `LINEAR_PROJECT`
- `ISSUE_TITLE`: Daily PM article practice: <date>
- `ISSUE_POINTS`: 2
- `ARTICLE_FILE`: `articles/YYYY-MM-DD-article-heading.md` (kebab-case)
- `PRACTICE_TAG`: `pm-practice`
- `LATE_TAG`: `late-entry`

## Steps
1. **Create the day's Linear issue**
   - Create it in `LINEAR_PROJECT` with title `ISSUE_TITLE`
   - Set `ISSUE_POINTS` and add `ARTICLE_COUNT` empty checkboxes
   - Create `BRANCH` from the latest `main`; it holds this drill only
2. **Post the drill in the thread**
   - Ask Tushar to send `ARTICLE_COUNT` technology or product article links first, in one message or several
   - Suggest sources: Netflix, AWS, Anthropic, OpenAI, Google, Airbnb, Tesla (not limited)
   - Say he writes after he gets the reading briefs; each draft is a markdown file with the link and his text
   - State the clock: started at 9:00, on time until `ON_TIME_UNTIL`, late until `LOCK_AT`
   - Say the thread stays open until all `ARTICLE_COUNT` are in
3. **Send the reading briefs** (once, for all the links)
   - Read each article in full (see Reading pages)
   - Read `FORMATS_DOC`; pick the closest type for each article, and add other matching tags
   - Reply once with, for each article: the type tag, the four sections to write, and one line per section on how to think about it
   - Tushar can override a type
4. **Review each draft** (repeat for each submission)
   - Check the time (CT): before `ON_TIME_UNTIL` is on time; until `LOCK_AT` is late, add `LATE_TAG`; after `LOCK_AT`, see Special cases
   - Read Tushar's draft against the full article text, never a summary
   - Put feedback in a code block after each section, with short bullets and a 1 to 5 score
   - Say directly what he missed and what to add
   - Check what the article says against what is his inference
   - Give no score to extra think-about sections
   - End with a short total out of 20
5. **File each article**
   - Save one note as `ARTICLE_FILE` on `BRANCH`
   - Frontmatter: source URL, author, publication date, tags from `tags.md`
   - Tags: `PRACTICE_TAG`, `LATE_TAG` if late, and the type tags from `FORMATS_DOC`
   - Place his text unchanged under the type's sections; leftovers go under Other notes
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

## Reading pages
1. Try the normal fetch tool.
2. **If** it gives a summary or is blocked → open the page with Playwright and read its full text (Node script: `require('playwright')`, `chromium.launch()`, `page.goto(url, {waitUntil: 'networkidle'})`, `page.innerText('body')`). Playwright and Chromium are pre-installed; do not run `playwright install`. It starts signed out and cannot solve CAPTCHAs.
3. **If** Playwright is also blocked or incomplete → ask Tushar which connected Chrome to use and read the page text there.
4. **If** it still can't be read in full → hold the brief or feedback until Tushar pastes it.

## Output
Reading brief, one block per article:

```markdown
**<Article heading>** · Type: <tag>
Write: Overview · <section 2> · <section 3> · <section 4>
- Overview: <how to think about it, what to focus on>
- <section 2>: <one line>
- <section 3>: <one line>
- <section 4>: <one line>
```

Article note, with a feedback block after each section:

````markdown
# <Article heading>
Source: <link> · Author: <name> · Published: <date> · Type: <tag>

## Overview
<Tushar's text, unchanged>
```feedback
- Score: 3/5
- Missed: <point>
- Add: <point>
```
````

Repeat for each of the type's four sections.

## Rules
- Never edit Tushar's words.
- Never commit to `main` and never merge.
- Use Linear team TG only.
- Use only tags that exist in `tags.md`.
- Search for similar articles in the knowledge base only.
- Never pick articles unless Tushar asks. Then search the web too.
- Follow the rest of the repo's `CLAUDE.md` (articles, index and log rules).

## Special cases
- **If** a submission is after `LOCK_AT` → refuse it and log the miss.
- **If** the day ends short → push what exists, then open the PR at `LOCK_AT`.
- **If** the thread is locked → leave the issue open until tomorrow.
- **If** fewer than `ARTICLE_COUNT` are in → push back. Don't close the thread.
- **If** an article fits more than one type → carry every matching tag, score the closest type's four sections, and add 1 or 2 unscored think-about sections from the others.
- **If** `FORMATS_DOC` can't be read → stop and tell Tushar. Don't guess the formats.
- **If** a company note is missing → create it from `templates/company-research.md`.
- **If** the note lacks `## Articles` → add the section.
- **If** a needed tag is missing from `tags.md` → don't add it. Ask Tushar.
