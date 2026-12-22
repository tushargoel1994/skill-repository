# Daily AI product updates digest (draft v2)

**Draft for your review. Not live.** Changes from v1: X removed everywhere (no X fallback section, no "X unavailable" line); Note format is now a fill-in template; Steps cut from 6 long ones to 5 short ones. Source ticks below are a preview; the live task uses plain `[x]` / `[ ]`.

## Variables

- **REPO**: tushargoel1994/tushar-goel-knowledge-base
- **BRANCH**: feature/tg-1-daily-knowledge-base-update (Linear TG-1)
- **FOLDER**: resources/ai/ai-digest/ ("resources" is plural)
- **FILE**: FOLDER + YYYY-MM-DD-ai-product-updates.md (date in America/Chicago)
- **TAGS**: ai-models, business-strategy, plus m-and-a only on days with M&A (already in tags.md)
- **TIME_WINDOW**: last \~24 hours
- **ITEM_COUNT**: 6 to 12
- **ITEM_LENGTH**: one line, about 25 words or fewer
- **SEARCH_DEPTH**: shallow (a few searches per group, headlines and snippets only)

## Goal

- Give Tushar, an aspiring AI product manager, a quick one-liner digest of AI news.
- No deep article reading. No long notes.

## Rules

- Follow the repo's CLAUDE.md.
- Never push to main. Never open a PR (the 11:30 PM CT task does that).
- Never change tags.md, a note's status, or add binary files.
- Only touch FILE, the index and log.md.
- Use only facts seen in a source. Mark doubtful items "(unconfirmed)".
- If a new tag seems needed, say so in the final message. Don't add it.

## Scope

### Include (PM lens)

- New features and applications
- New models, and what they enable (context length, price, modality, agent ability)
- Product updates (Claude Code, Codex, Gemini app, Copilot, Grok Build, etc.)
- Major M&A and acquihires
- Strategy shifts: pricing, packaging, platform or partner moves, open vs closed, executive moves
- Big opinions from influential voices on where AI products are heading

### Exclude

- Safety news
- Legal news
- Research and papers
- Benchmark chatter
- Generic funding news (unless it shows a strategy shift)

## Sources

Checked 19 Dec 2026. \[x\] = followed, \[ \] = skipped. If a source's status changed, say so in one line. Voices are followed through their blogs, Substacks and news coverage.

### Platform labs

- [x] OpenAI
- [x] Anthropic
- [x] Google (Gemini, DeepMind)
- [x] Meta Superintelligence Labs
- [x] Microsoft
- [x] Mistral
- [x] xAI / SpaceX (owns xAI and Cursor; Cursor is now Grok Build)
- [x] Nvidia (strategy and M&A only)

### Open-weights challengers

- [x] Thinking Machines Lab
- [x] Safe Superintelligence
- [x] DeepSeek
- [x] Qwen
- [x] Moonshot

### AI-native products

- [x] Sierra
- [x] Decagon
- [x] Wonderful
- [x] Cognition (Devin, Windsurf)
- [x] Lovable
- [x] Replit
- [x] Harvey
- [x] OpenEvidence
- [x] Glean
- [x] Perplexity
- [x] ElevenLabs
- [x] Mercor
- [x] Genspark
- [x] Hugging Face
- [x] Character.AI (in Chapter 11, sale expected around 31 Dec 2026; only if there is news)

### Voices

- [x] Sam Altman
- [x] Dario Amodei
- [x] Demis Hassabis
- [x] Bret Taylor
- [x] Aravind Srinivas
- [x] Ethan Mollick
- [x] Simon Willison
- [x] Lenny Rachitsky
- [x] Aakash Gupta
- [x] Ben Thompson (Stratechery)
- [x] Shreyas Doshi
- [x] Andrej Karpathy (now at Anthropic, so a lab insider)

### News and blogs

- [x] Blogs and Substacks
- [x] Techmeme
- [x] Hacker News
- [x] The Information
- [x] TechCrunch
- [x] PitchBook

### Also

- [x] Watch for rising players not listed, and status changes (acquired, shut down, distressed, key people moved)

## Note template

Use this layout for FILE. Keep only the headings that have items.

```
---
tags: [ai-models, business-strategy]
---
# AI product updates, YYYY-MM-DD

## Launches and models
- What changed, why a PM cares. [source](link)

## Strategy and M&A
## AI-native companies
## Voices
## Deals and shake-ups

Previous: [[YYYY-MM-DD-ai-product-updates]]
```

- Pick ITEM_COUNT items. Each story once, all in scope.
- Quiet day? Write "Quiet day". Don't pad.
- Every item is ITEM_LENGTH and ends with a source link.
- "Previous" links to yesterday's note, only if it exists.
- "Deals and shake-ups" is for acquihires and executive moves.

## Steps

1. **Sync.** Fetch origin and check out BRANCH. If it's missing, stop and report (don't create it). Merge origin/main. If a conflict is unclear, stop and list the files.
2. **Research.** Search the followed sources over TIME_WINDOW at SEARCH_DEPTH.
3. **Write.** Create FILE from the template, or update it if it exists.
4. **Record.** Add one line to FOLDER's index entry in resources/index.md, newest first: `- [[file-name]]: biggest item of the day` (create FOLDER and its index lines if missing). Append to log.md: `## [YYYY-MM-DD] ingest | AI product updates digest` with a `- created:` line.
5. **Push.** Commit with a short imperative summary and a body saying why. Push to BRANCH (retry network errors up to 4 times). Final message: item count and top story, or why nothing was done.