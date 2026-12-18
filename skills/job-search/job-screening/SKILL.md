---
name: "job-screening"
description: "Screen job roles against Tushar's target profile, build a tickable shortlist in Linear, and create application issues. Use for a batch of roles from job intake, a pasted job link, or a ticked shortlist."
---

# Job Screening

Takes roles in, applies the rules in Linear, and ends with Linear issues. All rules live in Linear documents, never in this file, so changing a rule never means changing the skill.

## Variables

Change a value here and nowhere else.

- `SHOWN_ROLES_FILE` = `job-search/Shown Roles.xlsx` in the reference folder `tg-knowledge-base` (local: `C:\Users\tusha\My Drive\tg-knowledge-base`; Google Drive: `My Drive/tg-knowledge-base`).
- `SHOWN_ROLES_DAYS` = 30.

Use the local copy when my laptop is reachable. Otherwise use the Google Drive copy and keep it `.xlsx`.

## Rules source (read fresh every time)

Linear documents on issue TG-4:
- **Job Target Profile:** titles, exclusions, level, salary floor, hard filters, tiers, per-tier counts, scoring and adjustments.
- **Dream Companies:** Tier 1 companies.
- **Block Companies:** companies to skip.

Fallback, if a document cannot be found or read in Linear:
- Read the matching note in the knowledge base repo (tushargoel1994/tushar-goel-knowledge-base, branch `main`), folder `job-search/`:
  - `job-target-profile.md`
  - `dream-company.md`
  - `block-company.md`
- These notes are weekly copies of the Linear documents, so they can be up to a week old.
- Say in the reply that the fallback was used and which notes.
- If a rule document cannot be read from either place, stop and say which.

## Modes

| Mode | Input | Result |
|---|---|---|
| Screen batch | List of roles: company, title, link, source | Checklist document |
| Create issues | Link to a checklist document with ticked rows | One issue per ticked row |
| Pasted link | One or more job links | Flags, score and issue draft; issue created after my go-ahead |

## Mode 1: Screen batch

Each role arrives with a source (LinkedIn, Indeed, Wellfound, Bandana, Career Brew, recruiter). Use that source. If it is missing, take it from the link's domain.

Career Brew roles are leads. Their links are redirects that cannot be verified, so they skip Stages 2 to 4 and go to the leads section in Stage 6.

**Stage 0: Load the pipeline once**
- One Linear query: all issues in the Job Applications project changed in the last 30 days, with title, link, stage label, status and the date it moved to Applied.
- Keep the result in memory. Stages 1 and 4 use it, with no further Linear searches.
- Also read the `Shown` sheet of `SHOWN_ROLES_FILE` once. Rows older than `SHOWN_ROLES_DAYS` days move to the `Archive` sheet first (see Stage 5). If the file cannot be read, stop and say so.
- Issues older than 30 days are not loaded. The `Shown` sheet covers repeats of roles shown in the last `SHOWN_ROLES_DAYS` days.

**Stage 1: Cheap filters (no job description read)**
- Drop if the company is blocked.
- Drop if the title is in the profile's exclude list, or above the level ceiling.
- Drop if the company rejected me in the last 30 days (stage label Rejected in the loaded pipeline). Linear only shows when an issue was last updated, so a later edit or comment on a rejected issue restarts its 30 days. That is acceptable.
- Before comparing links, reduce each to a clean form: drop tracking parameters, and use the job ID where the site has one (for example LinkedIn `/jobs/view/<id>`, Indeed `jk=<id>`). Roles with the same clean link are the same role.
- Drop if the same company and title, or the same clean link, is already in the loaded pipeline or in the `Shown` sheet. Roles in the `Archive` sheet are not checked, so they can be shown again.
- Roles dropped here or at Stage 3 are never written to the file. Title, level and hard filters drop them again for free.

**Stage 2: Read the job description (survivors only, not Career Brew leads)**
- Try opening the link directly. If that fails, try the browser on my computer (Claude in Chrome or the built-in browser) if it is connected.
- Web search only finds similar postings, not the exact one. Use it only when the result is the same company and the same title. Otherwise ignore it.
- If none of these gives the exact posting, keep the role and tag it "JD not verified". Score it from the title and company only, and say so in the reason.
- Never guess a location, salary or work model that was not read.
- Take out: location, work model, salary, requirements, deadline.

**Stage 3: Hard filters and score**
- Apply the profile's hard filters. Drop and count each reason.
- Drop if the posting says no sponsorship, or requires citizenship, a security clearance or defense/nuclear/space work.
- Keep, and note for the issue, if the posting says it is open to sponsorship, OPT or STEM OPT is allowed, or visa transfer is available.
- Score 1 to 10 with a one-line reason, using the profile's guide and adjustments.
- Assign the tier from the profile.

**Stage 4: Recently applied check**
- Match each kept role's company against the loaded pipeline. Do not search Linear again. Do this for Career Brew leads too.
- If I applied to that company in the last 30 days (issue moved to Applied or any later stage), add the tag "Applied N days ago" to the row, where N counts from the day the issue moved to Applied.
- Use the date the label changed to Applied if Linear shows it. Otherwise use the issue's last-updated date and write "Applied about N days ago".
- If the issue has moved on, add the stage: "Applied 5 days ago, now Recruiter Screen (TG-12)".
- Put the tag at the front of the row's reason line so it stands out.
- Never drop the role for this.

**Stage 5: Pick**
- Build three sections as the profile says: product roles, backend engineering roles, other roles. Career Brew leads are not part of these.
- Balance tiers as the profile says. Never pad with weak roles. If a section is short, say why.
- Career Brew leads: after the cheap filters, keep at most 25. Dream companies first, then product titles, then the rest.
- Update `SHOWN_ROLES_FILE` after the checklist is created:
  - Move rows in `Shown` older than `SHOWN_ROLES_DAYS` days to `Archive`. Never delete rows.
  - Add one row to `Shown` for every role in the checklist, Career Brew leads included, and nothing else. Columns: date shown, company, title, clean link, location, salary, tier, score, one-line fit summary, short JD summary, status `Shown`, source. Leave score, salary and JD summary empty for leads.
  - When a row is ticked and becomes an issue, set its status to `Ticked`, and to `Applied` once the issue moves to Applied.
  - Keep the file `.xlsx` and edit it with a spreadsheet tool, not as text.

**Stage 6: Checklist document**
- Create the Linear document "Job Shortlist YYYY-MM-DD" in the Job Applications project.
- Summary at the top: roles received, roles kept, drops by reason, number of Career Brew leads.
- One unticked box per role, in sections, dream companies first:
  `- [ ] Company, Role, City (or Remote), Tier N, score X/10, salary or "salary not listed", source, [link]`
- Under each row, one line on why it fits. Add tags where they apply: "Applied N days ago", "via agency", "JD not verified", "recruiter message".
- Last section, "Career Brew leads (unverified)": one unticked box per lead, no score, no job description read:
  `- [ ] Company, Role, Career Brew lead, [link]`
  Add the "Applied N days ago" tag when it applies. Say at the top of the section that I should tick the ones I want checked.
- Reply in the thread with the document link and a short summary. Ask me to tick roles and reply "done".

## Mode 2: Create issues

- Read the checklist document. Take only ticked rows without an issue link.
- Before creating each issue, check the pipeline loaded in Stage 0 (load it if not loaded) for the same company and title or link. If found, link the existing issue and do not create a new one.
- Ticked Career Brew leads are verified first:
  - Find the exact role on the company's careers site (or its job board page). Match the company and the title.
  - If found, read the job description as in Stage 2, apply the hard filters and score it (Stage 3), then create the issue with the careers-site link and the tag "from Career Brew".
  - If the role fails a hard filter, create no issue and say why.
  - If the exact role is not found, create no issue and tell me in the reply, with the company and title.
- Create one issue per row (template below).
- Write each issue's link next to its row.
- Reply in the thread with the list of created issues, and any leads that could not be verified or were dropped.
- "none" or no reply: create nothing.

## Mode 3: Pasted link

**Step 1: Screen and draft**
- Load the pipeline as in Stage 0 and read the job description as in Stage 2.
- Check it against the profile: exclusions, level, hard filters, blocked company, rejected in the last 30 days, recently applied.
- Score it 1 to 10 with a one-line reason and assign the tier.
- Draft the issue (template below). Do not create it yet.
- Reply in the thread with:
  - Flags: every rule the role breaks or passes narrowly, in a short bullet list.
  - Score, tier and reason.
  - The issue draft.
  - A question: "Create this issue?"

**Step 2: Create on my go-ahead**
- Create the issue only after I say yes. If I edit the draft, use my version.
- If I say no, create nothing.
- If I said yes, add the role to the `Shown` sheet with status `Ticked`. If I said no, add nothing.
- Reply with the issue link.

**Notes**
- Applies even if the score is low or the role is outside the profile. The flags tell me, and I decide.
- If several links are pasted, send one reply with all drafts and let me approve them together or one by one.
- If the role is already in the pipeline, link the existing issue instead of drafting a new one.

## Issue template

- **Team and project:** tushar-brain, "job applications".
- **Title:** `Company - Role (City or Remote)`.
- **Labels:** `Application`, stage label `Shortlisted`.
- **Status:** Todo.
- **Description:**
  - Link to the posting and the source.
  - Tier, score and the one-line reason.
  - Salary (or "salary not listed"), location, work model, deadline if shown.
  - 5-bullet job description summary, and the 3 requirements that matter most.
  - Fit notes: where my background matches and where not.
  - Work authorization: what the posting says in favour of sponsorship, for example "open to sponsorship", "OPT / STEM OPT allowed", "visa transfer available". If it says nothing, write "not stated". Roles that refuse sponsorship or need citizenship or clearance never reach an issue, except a pasted link I choose to create anyway.
  - Tags: "via agency", "JD not verified", "recruiter message", "from Career Brew".
- Work authorization belongs on the issue and in outreach emails, never in a resume.

## Rules

- Never apply to a job or contact a company or person.
- Never create an issue for an unticked role, or for a pasted link before I say go ahead.
- Never create an issue for a Career Brew lead whose exact role was not found on the company's site.
- Never change the three rule documents unless I ask.
- Do not touch Gmail. Labeling emails is the intake task's job.
- If an input is missing or unreadable, stop and say what failed.