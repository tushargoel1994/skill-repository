---
name: scheduled-task-writer
description: Write or rewrite the prompt of a scheduled task in a short, structured, easy-to-read format. Use when creating, editing or simplifying a scheduled task. Not for other documents, notes or issues.
---

# Scheduled Task Writer

**Purpose:** write scheduled task prompts that a person can skim in 30 seconds and Claude can run without asking questions.

## Variables

- `MAX_BULLET`: 20 words
- `MAX_GROUP`: 7 bullets
- `MAX_STEPS`: 7 steps
- `MAX_PARAGRAPH`: 2 lines

## Steps

1. **Collect the details**
   - Goal, schedule and time zone
   - Inputs, sources and where the output goes
   - What the task must never do
   - For a rewrite, read the live prompt first, not an old copy
2. **Ask only what is missing**
   - Ask all questions in one message
   - Suggest a default for each one
3. **Write the draft**
   - Follow the template and the writing rules below
   - Leave out any section that has no content
4. **Check the draft**
   - Run the final check below
   - For a rewrite, list every rule that was removed or changed
5. **Show the draft**
   - Wait for approval before creating or changing the live task
6. **Apply it**
   - Update the live task after approval
   - Confirm the task name, the schedule and the next run

## Template

```markdown
# <Task name>

**Purpose:** <one line: what it does and why>

## Variables
- `NAME`: value

## Sources
- <name>: <link>

## Steps
1. **<Verb + object>**
   - <sub-step>
   - <sub-step>
2. **<Verb + object>** (repeat for each <item>, if it runs more than once)
   - <sub-step>

## Output
<a short fill-in example of the result>

## Rules
- <what must always or never happen>

## Special cases
- **If** <this happens> → <do this>
```

## Writing rules

**Bullets**
- One idea per bullet, up to `MAX_BULLET`.
- Up to `MAX_GROUP` per group. Split longer groups under subheadings.
- No paragraph longer than `MAX_PARAGRAPH`.

**Variables**
- Define each path, name, date format, limit or ID once, at the top.
- Use the variable name everywhere else.
- Choose clear names, such as `FOLDER`, `BRANCH` or `DEADLINE`.
- Skip a variable for a simple value that is used only once.

**Steps**
- Number the steps and start each with a verb.
- One action per step, up to `MAX_STEPS`.
- Break a large step into indented sub-steps.
- Mark a step that runs more than once: **Review each draft** (repeat for each submission).
- Keep a core rule in the step it governs, such as a deadline or lock time. Don't move it to Special cases.

**Output**
- Show the result as a fill-in example, not a description.

**Special cases**
- Keep exceptions, errors and fallbacks out of the steps, unless they are a core rule of the step.
- Write each as: **If** this happens → do this.

## Final check

- Can it be understood in a 30-second skim?
- Is each fact stated only once?
- Are all exceptions under Special cases, except core rules kept in their step?
- Is every variable both defined and used?
- Can a fresh session run it without this conversation?

## Example

**Before**

> Fetch origin and, if the branch feature/daily-notes does not exist, stop and report without creating it, otherwise check it out and merge main, and if a conflict can't be resolved, stop without pushing and report the files.

**After**

```markdown
## Variables
- `BRANCH`: feature/daily-notes

## Steps
1. **Sync `BRANCH`**
   - Fetch the latest changes
   - Check out `BRANCH`
   - Merge main into it

## Special cases
- **If** `BRANCH` is missing → stop and report. Don't create it.
- **If** a merge conflict is unclear → stop, don't push, and list the files.
```

## Special cases

- **If** a rule is needed for safety or accuracy → keep it, even if the prompt gets longer.
- **If** the live task can't be edited → tell the user it must be replaced and its run history will be lost, then get their yes.
- **If** the user asks only for a draft → stop after step 5.
