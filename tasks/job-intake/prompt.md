# Daily: Job intake (8 PM CT)

**Purpose:** Collect job alert emails, list the roles, and hand them to `job-screening`. The skill holds all filter, scoring and shortlist rules.

## Variables
- `ACCOUNT`: tushargoel.work1371@gmail.com
- `SEARCH`: `label:1---jobs-1---job-alerts -label:1---jobs-job-alerts-processed`
- `MAX_ROLES`: 250
- `TODO_LABEL`: "1 - Jobs/1 - Job Alerts" (Label_3039260370620722601)
- `DONE_LABEL`: "1 - Jobs/Job Alerts Processed" (Label_17)

## Steps
1. **Check the skill**
   - Confirm `job-screening` is available
2. **Get new emails**
   - In Gmail (`ACCOUNT`), run `SEARCH`
   - The run is daily, so every email under the label since the last run is included
3. **List the roles** (repeat for each email)
   - Write: company, title, link, source (LinkedIn, Indeed, Wellfound, Bandana, Career Brew or recruiter, from the email)
   - Split digests into one role each
   - Remove tracking parameters from links. Don't open links.
   - For a recruiter message, use the Gmail message link
   - Skip emails with no roles
4. **Hand over to `job-screening`**
   - Send the list, newest emails first, up to `MAX_ROLES`
   - It counts as done once the skill has rebuilt the Job Shortlist document
5. **Move the emails**
   - Do this only after the hand-over succeeds
   - Move every email handed over, plus the empty ones
   - Add `DONE_LABEL`, remove `TODO_LABEL`, remove INBOX
6. **Report**
   - Post one line, using the Output layout

## Output
- Done: `Handed over <N> emails, <M> roles to job-screening. Shortlist: <link or "not rebuilt">.`
- Nothing to do: `No new roles.`
- Failed: `Failed: <reason>. No emails moved.`

## Rules
- Never search Gmail by sender.
- Never reply to, forward or delete an email.
- Never apply to a job or contact anyone.
- Never read postings, filter, score or create issues. `job-screening` does that.

## Special cases
- **If** `job-screening` is not available → stop, move no emails, and post one line saying so.
- **If** the search is empty → list the labels and search by label ID.
- **If** there are no roles → post one line and stop.
- **If** the hand-over fails, or `job-screening` can't read its rules → move no emails and say what failed.
- **If** the Job Shortlist still has ticked rows waiting for issues → keep those rows, add the new roles below them, and carry on. Do not stop.
