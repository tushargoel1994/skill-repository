# Weekly AI startup review

**Purpose:** Give Tushar, an aspiring AI product manager, a deeper weekly look at AI-native startups, with a PM lens. The daily digest covers the labs and one-liners.

## Variables
- `REPO`: tushargoel1994/tushar-goel-knowledge-base
- `BRANCH`: feature/tg-1-daily-knowledge-base-update (Linear TG-1)
- `FOLDER`: resources/ai/ai-digest/
- `FILE`: `FOLDER` + YYYY-MM-DD-ai-startup-weekly-review.md (date in America/Chicago)
- `TAGS`: ai-models, business-strategy (both already in tags.md)
- `TIME_WINDOW`: last 7 days
- `STARTUP_COUNT`: 3 to 5
- `BULLETS_PER_STARTUP`: 4 (what changed, who it's for, why a PM cares, open question)
- `SEARCH_DEPTH`: medium (open the source pages and read the main post; 2 to 4 searches per startup)

## Sources
Checked 22 Dec 2026. All links opened from the cloud (HTTP 200). Open them first, then search for anything missing.

### AI-native startups
- Thinking Machines Lab: https://thinkingmachines.ai/blog/
- Sierra: https://sierra.ai/blog
- Decagon: https://decagon.ai/blog
- Wonderful: https://www.wonderful.ai/blog
- Cognition (Devin, Windsurf): https://cognition.ai/blog
- Lovable: https://lovable.dev/blog, https://docs.lovable.dev/changelog
- Replit: https://blog.replit.com, https://docs.replit.com/updates
- Harvey: https://www.harvey.ai/blog
- Glean: https://www.glean.com/blog
- Perplexity: https://www.perplexity.ai/hub/blog, https://www.perplexity.ai/changelog
- ElevenLabs: https://elevenlabs.io/blog, https://elevenlabs.io/docs/changelog
- Hugging Face: https://huggingface.co/blog

### Cross-check
- dailyai.report: https://dailyai.report (Industry and Tools tabs, for startup news in `TIME_WINDOW`)

## Reading pages
Use this order for every source page:
1. Direct page fetch or web search.
2. **If** that fails, is blocked, or returns only a summary or no list of posts (typical for JavaScript-loaded pages) → open the page with Playwright and read its text.
   - Run a short Node script: `require('playwright')`, `chromium.launch()`, `page.goto(url, {waitUntil: 'networkidle'})`, then `page.innerText('body')`. Playwright and Chromium are pre-installed. Do not run `playwright install`.
   - Playwright starts signed out and cannot solve CAPTCHAs. If it is blocked or empty, go to step 3.
3. Search the web for the posts instead, and say so in one line.

## Steps
1. **Sync `BRANCH`**
   - Fetch origin and check out `BRANCH`
   - Merge origin/main into it
2. **Scan the sources**
   - Open each source page (see Reading pages) and note posts and changelog entries inside `TIME_WINDOW`
   - Search for anything missing, at `SEARCH_DEPTH`
   - Also watch for rising startups not listed, and status changes (acquired, shut down, key people moved)
3. **Pick `STARTUP_COUNT` startups**
   - Choose the ones with the biggest PM-relevant change this week
   - Skip a startup with no real change. Don't pad.
4. **Write `FILE`** (repeat for each startup)
   - Use the Output layout
   - Read the main post in full, not just the headline (use Playwright if the fetch returns only a summary)
5. **Record**
   - Add one line to `FOLDER`'s entry in `resources/index.md`, newest first: `- [[file-name]]: top startup story of the week`
   - Append to `log.md`: `## [YYYY-MM-DD] ingest | AI startup weekly review` with a `- created:` line
6. **Push**
   - Commit with a short imperative summary and a body saying why
   - Push to `BRANCH` (retry network errors up to 4 times)
   - Final message: startups covered and the top story, or why nothing was done

## Output
```markdown
---
tags: [ai-models, business-strategy]
---
# AI startup weekly review, YYYY-MM-DD

Window: YYYY-MM-DD to YYYY-MM-DD

## <Startup name>
- **What changed:** <launch, pricing, partnership, deal or people move>. [source](link)
- **Who it's for:** <user or buyer and the job they hire it for>
- **Why a PM cares:** <product, pricing, packaging or strategy lesson>
- **Open question:** <one thing worth thinking through, e.g. for interviews or article practice>

## Also seen
- <startup>: <one line> [source](link)

Previous: [[YYYY-MM-DD-ai-startup-weekly-review]]
```

## Rules
- Follow the repo's CLAUDE.md.
- Never push to main. Never open a PR (the 11:30 PM CT task does that).
- Never change tags.md, a note's status, or add binary files.
- Only touch `FILE`, the index and log.md.
- Use only facts seen in a source. Mark doubtful items "(unconfirmed)".
- Keep each bullet to about 25 words or fewer.
- Leave out safety news, legal news, research papers, benchmark chatter, and generic funding news (unless it shows a strategy shift).
- Leave out the big labs. The daily digest covers them.
- If a new tag seems needed, say so in the final message. Don't add it.

## Special cases
- **If** a source link fails or is blocked → follow Reading pages (Playwright, then search) and say which was used in one line.
- **If** a startup's status changed (acquired, shut down, distressed) → say so in one line.
- **If** fewer than `STARTUP_COUNT` startups had a real change → cover fewer and write "Quiet week" under the rest.
- **If** `BRANCH` is missing → stop and report. Don't create it.
- **If** a merge conflict is unclear → stop, don't push, and list the files.
- **If** the "Previous" note doesn't exist → leave the line out.
