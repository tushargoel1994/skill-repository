---
name: "job-screening"
description: "Screen job roles against Tushar's target profile, skip roles already shown, build a tickable shortlist in Linear, and create application issues. Use for a batch of roles from job intake, a pasted job link, or a ticked shortlist."
---

# Job Screening

Three steps:
1. Receive a single job link or a list of roles (title, company, link, source).
2. Filter and score them with the rules in Linear, skipping roles I have already seen.
3. Create Linear issues for the roles I pick.

All rules live in Linear documents, never in this file, so changing a rule never means changing the skill.

## Variables

Change a value here and nowhere else.

- `SHOWN_ROLES_FILE` = the Google Sheet "Shown Roles" in `My Drive/tg-knowledge-base/job-search/` (Drive file ID `1f4pOITn24sCoZ3LSfeeHd8lydo4N-EflbccIkbobLn8`).
  - Use the Google Drive connector only, never a local copy, so the intake task can run with my laptop off.
  - Read and write it with the Google Sheets connector (`get_values`, `append_values`, `update_values`). The Drive connector only finds the file.
  - It must stay a Google Sheet created through the connector, because the connector cannot edit files it did not create.
  - Sheets: `Shown` and `Archive`, both with columns A to M: date shown, company, title, clean link, location, salary, tier, score, fit summary, JD summary, status, source, career page link.
  - Statuses: `Shown`, `Ticked`, `Failed filter`, `Canceled`.
- `SHOWN_ROLES_DAYS` = 30.

## Rules source (read fresh every time)

Linear documents on issue TG-4:
- **Job Target Profile:** titles, exclusions, level, salary floor, hard filters, tiers, per-tier counts, scoring and adjustments.
- **Dream Companies:** Tier 1 companies.
- **Block Companies:** companies to skip.

Fallback, if a document cannot be found or read in Linear:
- Read the matching note in the knowledge base repo (tushargoel1994/tushar-goel-knowledge-base, branch `main`), folder `job-search/`: `job-target-profile.md`, `dream-company.md`, `block-company.md`.
- These are weekly copies, so they can be up to a week old. Say in the reply that the fallback was used and which notes.
- If a rule document cannot be read from either place, stop and say which.

## Modes

| Mode | Input | Result |
|---|---|---|
| Screen batch | List of roles: company, title, link, source | "Job Shortlist" checklist document |
| Create issues | The checklist with ticked rows | One issue per ticked row |
| Pasted link | One or more job links | Flags, score and issue draft; issue created after my go-ahead |

## Mode 1: Screen batch

Each role arrives with a source (LinkedIn, Career Brew, Indeed and so on). If it is missing, take it from the link's domain.

**Career Brew roles are leads.** Their links are redirects that cannot be verified, so they skip Stages 2 and 3 and go to the leads section in Stage 6. They still go through Stages 0, 1 and 4.

**Stage 0: Load what was already seen**
- In `SHOWN_ROLES_FILE`, move rows in the `Shown` sheet older than `SHOWN_ROLES_DAYS` days to the `Archive` sheet. Never delete rows. Archived roles are not checked, so they can be shown again.
- Read all rows of the `Shown` sheet.
- One Linear query: all issues in the Job Applications project changed in the last 30 days (title, company, link, label, status, applied date).
- Keep both in memory. Later stages use them with no further searches.
- If `SHOWN_ROLES_FILE` cannot be read, stop and say so.

**Stage 1: Cheap filters (no job description read)**
- Drop if the company is blocked.
- Drop if the title is in the profile's exclude list, or above the level ceiling.
- Drop if the company rejected me in the last 30 days (stage label Rejected in the loaded pipeline).
- Reduce each link to a clean form: drop tracking parameters, and use the job ID where the site has one (LinkedIn `/jobs/view/<id>`, Indeed `jk=<id>`).
- Drop if the same clean link, or the same company and title, is already in the `Shown` sheet (any status, including `Failed filter` and `Canceled`) or the loaded pipeline.
- What is left are roles I have not seen before.

**Stage 2: Read the job description (not for leads)**
- Find the exact posting (same company, same title) by searching for it by company and title. Try these in order and stop at the first exact match:
  1. The company's own careers site. Search by company and title. Check the company's job board at Workday, Greenhouse (`boards.greenhouse.io`, `job-boards.greenhouse.io`), Lever (`jobs.lever.co`), Ashby (`jobs.ashbyhq.com`) or SmartRecruiters, including their public job-board pages or APIs.
  2. A web search for the exact title and company, accepting only a result for the same company and title.
  3. The posting link itself, if it opens (LinkedIn often does not from the cloud).
  4. If my laptop is connected, Claude in Chrome or the built-in browser, which can open pages that fail otherwise.
- LinkedIn being blocked is not a reason to skip this. I have the company and the title, so the careers site is the first place to look.
- If the exact posting is on the company's own careers site or job board, keep its official URL as the career page link. Leave it blank if the role is only on a portal such as LinkedIn or Indeed. Never guess a link.
- If every source above fails, keep the role, tag it "JD not verified" and "sponsorship unchecked", and score it from title and company only, saying so. The sponsorship, citizenship and clearance filters in Stage 3 could not be applied to it.
- Take out: location, work model, salary, requirements, deadline. Never guess one that was not read.

**Stage 3: Hard filters and score (not for leads)**
- Apply the profile's hard filters. Drop and count each reason.
- Drop if the posting says no sponsorship, or requires citizenship, a security clearance, or defense/nuclear/space work.
- Keep, and note for the issue, if it says open to sponsorship, OPT or STEM OPT allowed, or visa transfer available.
- Score 1 to 10 with a one-line reason, using the profile's guide and adjustments. Assign the tier. When a career page link was found, score from the careers-page description, which is the official one, and say so in the reason.

**Stage 4: Recently applied check (leads too)**
- Match each kept role's company against the loaded pipeline.
- If I applied there in the last 30 days (issue moved to Applied or later), add the tag "Applied N days ago" at the front of the row's reason line. N counts from the issue's "Applied date". If that is blank, use the date the label changed to Applied, or else the last-updated date and write "about N days".
- If the issue has moved on, add the stage: "Applied 5 days ago, now Recruiter Screen (TG-12)".
- Never drop a role for this.

**Stage 5: Pick**
- Build three sections as the profile says: product roles, backend engineering roles, other roles. Balance tiers as the profile says. Never pad with weak roles; if a section is short, say why.
- Show at most 30 roles in total. Dream companies first, then product titles, then the rest. Leads fill what is left.

**Stage 6: Checklist document and shown file**
- Overwrite the single Linear document "Job Shortlist" in the Job Applications project with this run's roles. If it still has ticked rows without an issue link, do not overwrite: run Mode 2 on it first, or ask me.
- Summary at the top: roles received, roles kept, drops by reason, number of leads.
- One unticked box per role, in sections, dream companies first:
  `- [ ] Company, Role, City (or Remote), Tier N, score X/10, salary or "salary not listed", source, [link]`
- Under each row, one line on why it fits, plus tags where they apply: "Applied N days ago", "via agency", "JD not verified", "sponsorship unchecked", "recruiter message".
- Last section, "Career Brew leads (unverified)": one unticked box per lead, no score, no job description read:
  `- [ ] Company, Role, Career Brew lead, [link]`
  Say at the top that I should tick the ones I want checked.
- Add rows to the `Shown` sheet:
  - One row, status `Shown`, for every role in the checklist, leads included.
  - One row, status `Failed filter`, for every role dropped for a reason that will not change (excluded title, level, or a Stage 3 hard filter), with the reason in the fit summary.
  - Never add roles dropped for a reason that can change (blocked company, recently rejected).
  - Fill columns A to M as listed under `SHOWN_ROLES_FILE`. The career page link stays blank if the role is only on a portal.
  - Leave score, salary and JD summary empty for leads.
- If the sheet cannot be written, say so in the reply and give the rows to add. Do not claim they were saved.
- Reply in the thread with the document link and a short summary. Ask me to tick roles and reply "done".

## Mode 2: Create issues

- Read the "Job Shortlist" document. Take only ticked rows without an issue link.
- Check the pipeline (load it as in Stage 0 if needed) for the same company and title or link. If found, link the existing issue and create nothing.
- Ticked Career Brew leads are verified first: find the exact role (same company and title) on the company's careers site or job board page. If found, read the description (Stage 2), apply Stage 3, and use the careers-site link and the tag "from Career Brew". If it fails a hard filter, create no issue and say why. If not found, create no issue and tell me.
- For a role tagged "JD not verified" or "sponsorship unchecked", try to read the description again and apply Stage 3. If there is still none, create no issue and tell me.
- Create one issue per row (template below) and write its link next to the row.
- Set the role's `Shown` row status to `Ticked`. I set `Applied` myself when I apply. If I cancel an issue, set the row to `Canceled`.
- Reply with the created issues and anything dropped or unverified. "none" or no reply: create nothing.

## Mode 3: Pasted link

**Step 1: Screen and draft**
- Load the pipeline as in Stage 0 and read the description as in Stage 2.
- If the role is already in the pipeline, say so and skip it. If it is in the `Shown` sheet, screen it anyway and note the date it was shown.
- Check it against the profile: exclusions, level, hard filters, blocked company, rejected in the last 30 days, recently applied. Score it 1 to 10 with a one-line reason and assign the tier.
- Draft the issue (template below). Do not create it yet.
- Reply with: flags (every rule it breaks or passes narrowly), score, tier and reason, the draft, and the question "Create this issue?".
- Applies even if the score is low or the role is outside the profile. The flags tell me, and I decide.
- With several links, handle them one at a time, one approval each.

**Step 2: Create on my go-ahead**
- Create the issue only after I say yes. If I edit the draft, use my version.
- Yes: add the role to the `Shown` sheet with status `Ticked`. No: create nothing and add nothing.
- Reply with the issue link.

## Issue template

- **Team and project:** tushar-brain, "job applications".
- **Title:** `Company - Role (City or Remote)`.
- **Labels:** `Application`, stage label `Shortlisted`.
- **Status:** Todo.
- **Description:**
  - Link to the posting and the source, plus the career page link when one was found.
  - Applied date: blank; I fill it in when I apply.
  - Tier, score and the one-line reason.
  - Salary (or "salary not listed"), work model, deadline if shown.
  - 5-bullet job description summary and the 3 to 4 key requirements.
  - Fit notes: where my background matches and where not.
  - Work authorization: "no work authorization information provided" if the posting says nothing; otherwise a brief note such as "open to sponsorship" or "OPT / STEM OPT allowed".
  - Tags: "via agency", "JD not verified", "sponsorship unchecked", "recruiter message", "from Career Brew".

## Rules

- Never apply to a job or contact a company or person.
- Never create an issue for an unticked role, or for a pasted link before I say go ahead.
- Never create an issue without both the job description and the posting link.
- Never change the three rule documents unless I ask.
- Do not touch Gmail. Labeling emails is the intake task's job.
- Work authorization belongs on the issue and in outreach emails, never in a resume.
- If an input is missing or unreadable, stop and say what failed.
