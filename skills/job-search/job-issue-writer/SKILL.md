---
name: "job-issue-writer"
description: "Create or refill one job issue in the Linear job applications project from the Job-Application Template, with readings and early-stage startups. Use when job-screening needs an issue written, or when asked to fill or refresh a job issue."
---

# Job Issue Writer

Writes one job issue so it always follows the "Job-Application Template" (team tushar-brain). The template holds every rule on sections, counts and wording, so this file does not copy them.

## Input

- The posting (link and text), and the `job-scoring` result (verdict, score, tier, gaps, unknowns).
- Either "create" (new issue) or an existing issue to refill.
- Tags from the caller: "via agency", "recruiter message", "from Career Brew".

## Steps

1. **Read the template fresh.** Load "Job-Application Template" (`ListIssueTemplates`, team tushar-brain) every run. Never work from memory or a saved copy. If it cannot be read, stop and say so.
2. **Build the description** in the template's field order, with its headings. Where the template and this file differ, the template wins (sections, counts, title format, labels, project, assignee, state).
   - Follow each field's description. Fill only what the posting or the score supports. Write `N/A` for anything unknown. Never invent a name, email, date, salary or link.
   - Copy the **Next Steps** checklist exactly as the template lists it, all boxes unticked.
   - Put the `job-scoring` tier, score and gaps where the template's fields ask for them. Add the caller's tags under Additional Notes.
   - Leave Contacts for me to fill unless the posting names someone.
3. **Research the readings and startups** (steps below).
4. **Write or update the issue.**
   - New: create it from the template's own properties (team, project, labels, assignee, state). Do not add labels or a state the template lacks.
   - Existing: fill only empty or `N/A` fields. Keep everything written by hand. Do not change status, labels, assignee or ticked steps. Never tick a step.
5. Return the issue link, and list what is `N/A`.

## Research

Use web search. Every item needs a real link that was opened and read. Never write a link, title or author from memory. If too few real items exist, list fewer and say so.

**Key readings** (counts and groups come from the template):
- Company: culture or product principles; articles on the product or technology it publishes.
- Peers: companies in the same space writing on the problem or industry.
- Experts, active practitioners or regulators: where the industry is going and its main challenges.
- Prefer recent pieces. Add one line on why each matters; no summaries beyond that.

**Related early-stage startups**:
- US-based, early stage (seed to Series A), working on related problems, products or customers. Skip the company itself and its large competitors.
- Format as the template says: name, website link, one relevant article link. Check that the company is still active.

## Rules

- Brief and objective. State each detail once; never repeat it in another field.
- Never change status, tick a step, apply, or contact anyone.
- Never delete or rewrite hand-written text.
- Stop and say what failed if the posting, template or project cannot be read.
