# PM interview session (Mon/Wed/Sat 4:30 PM CT)

**Purpose:** Run Tushar's mock PM interview, score it, and file each session on its own Linear issue, branch and PR.

## Variables
- `SCHEDULE`: 4:30 PM America/Chicago, Monday, Wednesday, Saturday (about 1 to 1.5 hours)
- `END_DATE`: 2027-02-27
- `REPO`: tushargoel1994/tushar-goel-knowledge-base
- `LINEAR_PROJECT`: knowledge-base, in team TG
- `ISSUE_TITLE`: PM interview session: <YYYY-MM-DD>
- `ISSUE_POINTS`: 2
- `BRANCH`: the git branch name Linear suggests for the session's issue
- `DAY_END`: 11:00 PM CT
- `PRACTICE_DIR`: job-search/interview-resources/pm-interview-practice/
- `BANK`: `PRACTICE_DIR` + pm-question-bank.md
- `ANSWERED`: `PRACTICE_DIR` + answered-questions.md
- `LOG_FILE`: `PRACTICE_DIR` + practice-log/YYYY-MM-DD.md
- `BEHAVIORAL`: job-search/interview-resources/behavioral-questions.md
- `PM_COUNT`: 3
- `BEHAVIORAL_COUNT`: 1
- `CATEGORIES`: Strategy, Execution, Analytics, Design
- `CRITERIA`: structure, user insight, metrics, prioritization, communication
- `HARD_FROM`: 2027-01-04 (2 weeks after the first logged session, 2026-12-21)
- `TAGS`: `interview-prep`, `career-decisions`
- `REVIEWER`: tushargoel1994

## Steps
1. **Check the date and open sessions**
   - Get today's date in America/Chicago. If it is after `END_DATE`, post one line that the schedule has ended and stop.
   - Fetch origin of `REPO`. Check that `BANK`, `ANSWERED` and `BEHAVIORAL` exist on main.
   - List open PRs of earlier interview sessions. Read their `ANSWERED` rows and logs. Don't ask those questions again.
2. **Start the session in this thread**
   - Say what to expect: `PM_COUNT` PM questions plus `BEHAVIORAL_COUNT` behavioral, one at a time.
   - Ask the first question. Create no issue or branch yet.
3. **Run the mock interview** (repeat for each question, one at a time)
   - Pick PM questions from `BANK`, rotating across `CATEGORIES`. Easy and Medium first; Hard only on or after `HARD_FROM`.
   - Pick the behavioral question from `BEHAVIORAL`. Skip any already in `ANSWERED` or an open session PR. Reuse one only when the list has run out, and say so.
   - Act as the interviewer: ask realistic follow-ups and wait for each answer.
   - Score 1 to 5 on each of `CRITERIA`. Give 2 to 3 improvements and an outline of a strong answer.
4. **Create the issue and branch** (after Tushar's first answer)
   - Create the issue in `LINEAR_PROJECT` with title `ISSUE_TITLE` and `ISSUE_POINTS`.
   - Create `BRANCH` from the latest main. It holds this session only.
5. **File the session**
   - Write `LOG_FILE`: questions, short answers, a score table, feedback and a top improvement. Use `TAGS` and `status: done`.
   - Move each answered row from `BANK` to `ANSWERED` with date asked, average score and a link to the log.
   - Add the notes to the folder `index.md` and append to `log.md`.
   - Commit with a short imperative summary and a body saying why. Push to `BRANCH` (retry network errors up to 4 times).
6. **Update the Linear issue**
   - Put the session average at the top, then one block per question (see Output).
   - Question: ID, category, difficulty, score, and the question as asked.
   - Your answer: 1 to 2 bullets on what Tushar said.
   - Feedback: 2 to 3 objective bullets.
   - End with What to improve: 3 to 4 bullets across the session.
   - Link the PR once it exists, and mention the issue in the PR body.
7. **Close the session**
   - Open one PR from `BRANCH` to main, assigned to `REVIEWER`, then request their review (separate calls, best effort).
   - Start the PR body with the attribution lines from the project instructions.
   - Post a short summary: questions covered, scores, top improvement, PR link.
   - Close the issue. Tushar reviews and merges the PR.

## Output
Thread summary:
```markdown
Session <YYYY-MM-DD>: <N> questions · avg <x.x>/5
- <ID> <category> (<difficulty>): <score>
- Behavioral: <topic>: <score>
Top improvement: <one line>
PR: <link> · Issue: <TG-number>
```

Linear issue (bullets only, brief, readable in 30 seconds):
```markdown
Session average <x.x>/5. PR: <link>

## <ID> · <Category> (<Difficulty>) · <score>
**Question:** <question as asked>
**Your answer**
- <what Tushar said>
**Feedback**
- <objective point>

## What to improve
- <area>: <fix>
```

## Rules
- Follow the repo's CLAUDE.md and the vault rules: kebab-case names, tags only from `tags.md`, Markdown only.
- Never commit or push to main. Never merge the PR.
- Never create a branch without its Linear issue.
- Never open the PR before the session's commits are pushed.
- Use Linear team TG only. Never touch team CIR.
- Never change an existing note's `status` without asking. New session logs are `status: done` (approved by Tushar: the interview is finished when it is filed).
- Never invent missing files.
- Log only what Tushar actually answered.
- Write the Linear issue in bullets only. No paragraphs.

## Special cases
- **If** `BANK`, `BEHAVIORAL` or `ANSWERED` is missing → tell Tushar what is missing and stop.
- **If** Tushar doesn't reply to the first question → post one nudge, then stop. No issue, branch or PR.
- **If** Tushar stops partway → keep the session open until `DAY_END`, then file and open the PR with what was answered.
- **If** the thread is idle for a long time mid-session → post one nudge and set yourself a reminder for `DAY_END`. Then wait.
- **If** the `DAY_END` reminder wakes you → file what was answered and open the PR (steps 5 to 7).
- **If** an earlier session PR is still open → read it to avoid repeats. Tushar resolves any merge conflicts in `BANK` and `ANSWERED`.
- **If** `BEHAVIORAL` has few questions left → say so and ask Tushar to add more.
- **If** a needed tag is missing from `tags.md` → don't add it. Ask Tushar.
