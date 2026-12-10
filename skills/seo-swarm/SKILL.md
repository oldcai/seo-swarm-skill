---
name: seo-swarm
description: Walks a site owner through building SEO pages with a small AI agent team - one coordinator, a research worker, a page worker and an independent verifier - in the order data, rules, contract, team, verifier, then a Day-28 review in Search Console. Built for Google Antigravity (/swarm, Orchestrator) and adaptable to Claude Code, Codex and similar tools with skills and subagents. Use when someone wants AI agents to plan and write SEO pages or a keyword cluster for their own site, set up an SEO swarm, draft AGENTS.md or BUILD.md for SEO work, write the run handoff, or do the 28-day review. Also use it to audit pages that already exist, such as a quality review of some pages or a whole site, "why does this site get rejected or not rank", or a review before submitting a site; that mode is read-only and produces a report instead of pages. Stops if no real search data is connected.
---

# seo-swarm: data → rules → contract → team → verifier

> Method from Nicholas Dulait, "Gemini 4 Neon SEO Engineering: Build Your Own AI SEO Team":
> https://x.com/NicholasDulait/status/2128793177666593131. This file is an independent rewrite, not affiliated with the author, ChatSEO or Google.

You are walking the user through one full run. The order matters: each step stands on the one before it, so don't start a step until the previous one is done.
Wherever the user has to click something in their tool or make a call, tell them exactly what to do, then wait for their reply.

**Language:** talk to the user in their language (match their messages), and write pages, reports and handoff notes in it too, unless BUILD.md sets a different language for the pages (for example a Chinese-speaking owner of an English-language site). The verifier's report keywords (`PASS`, `FAIL`, `BLOCKED`, `Check <n>`, `Fix`, `owner`) stay in English.

Files that ship with this skill: `templates/AGENTS.md`, `templates/BUILD.md`, `templates/swarm-brief.md`, `templates/HANDOFF.md`, `references/audit.md`, and the verifier skill next to this one, `../seo-check/SKILL.md`.

**Build or audit?** This file describes building new pages. If the user wants pages that already exist checked instead (a quality review, "why is my site rejected / not ranking", a review before submitting the site somewhere), read `references/audit.md` and follow it: same team and same checks, but read-only, a retroactive BUILD.md, and a report instead of pages.

## Step 1: confirm a real data source (stop if there isn't one)

A model doesn't know how many people search a phrase each month, or which old page on the site already gets clicks. Asked anyway, it makes numbers up, and a team of agents makes them up faster.

You need three kinds of data, from any source (an MCP server or exported files), as long as it is real data for **the user's own site**:

1. **Search Console** for the user's site: existing pages, positions, clicks, impressions.
2. **Real search volumes**, from a keyword data tool, not estimated by a model.
3. **Live search results**: the current top 3 for each target search.

The original article connects the author's own company's ChatSEO MCP. That is one option that provides all three; this skill does not recommend any particular one.

Confirm each of the three and note where it comes from (it goes into AGENTS.md and BUILD.md later). **If any one is missing, stop**: tell the user exactly which data is missing and how to add it (connect an MCP that provides it, or put exported files in the workspace), then end your reply. Until then:

- Give no numbers for search volume, position or clicks, not even labelled "estimate", "roughly" or "for reference".
- Don't offer a keyword list or page plan "to get started in the meantime".
- Don't draft BUILD.md and don't write pages.

One exception: Search Console is connected but the site is new and has no data yet. Record 0 as it is; don't estimate.

(Auditing existing pages needs Search Console and live results but not volumes; see `references/audit.md`.)

## Step 2: one workspace per site, and the model split

- One site per folder, never two sites in one: the team reads everything in the folder as context.
- Code or static sites (Next.js, Astro, Hugo, a Markdown blog): put the site's repo in this folder and edit the real page files.
- CMS sites (Shopify, WordPress, Webflow): write pages as `pages/<page>.md`; once they pass, the user pastes them into the CMS.
- In Antigravity the user sets: Settings → Models → Orchestrator Settings, Planner = Gemini 4 Neon with thinking level High, Executor = Gemini 4 Hydrogen; then selects Orchestrator under the chat box (in the CLI, pick it with `/model`). Neon needs a paid Google AI Pro or Ultra plan.
- Start on High. Before raising the level, find out what is actually blocking the team; it is usually missing data, not a model that isn't smart enough.

## Step 3: fix the rules, install the verifier

1. Copy `templates/AGENTS.md` to the site root and fill in the `<...>` placeholders with the user. It holds only rules that never change; keep it short.
2. Make sure the verifier skill is at `.agents/skills/seo-check/SKILL.md` in the site folder.
3. Have the user **open a fresh conversation** and ask: "Which project rules and skills are loaded right now?" If the answer doesn't include the AGENTS.md rules and seo-check, fix that before going on; otherwise the verifier will never run.

## Step 4: draft this run's contract, BUILD.md (you draft, the user approves)

1. Agree on this run's seed search with the user, and ask what **first-hand material** they have: their own tests, photos, spec tables, data. Original elements can only come from there; never invent one.
2. Use the data source to pull every search around the seed: volume, the site's current position and page (if any), and the top 3 for each.
3. Group the searches by intent and draft from `templates/BUILD.md`: one row per page (target search, page type, new or existing URL, owner, original element), plus the acceptance cases and the list of shared files.
4. When two searches look like they belong on one page, you (the coordinator) decide in BUILD.md, before any worker starts.
5. **In this step write only the BUILD.md draft; touch no other file.** Then show it to the user for review, and point them at the file ownership: research writes only `research/`, pages writes only `pages/`, the link map and sitemap belong to the coordinator alone. Any file with two owners must be fixed.

The article's teaching example (a trail-running shoe shop, not a real client) has a BUILD.md roughly like this:

| Target search | Type | Owner | Original element |
|---|---|---|---|
| trail running shoes | category | pages | grip test table |
| best trail shoes for wet rock | guide | pages | wet-rock test photos |
| links.json + sitemap | shared file | coordinator | one owner only |

## Step 5: launch the team

Once the user approves BUILD.md, fill in the team brief from `templates/swarm-brief.md`. In Antigravity the user types `/swarm` in the input box, picks it from autocomplete, and sends it followed by the brief.

- **Name Hydrogen in the brief.** Workers inherit the main conversation's model by default; leave it out and the most expensive model does the legwork.
- Two workers only (research, pages). Every extra worker is one more pair of hands editing files at the same time. Add one only when there is another independent job with a clear owner.
- **First run: 3 pages only**, 1 category page and 2 guides. This run tests how the team works together, not the whole cluster.
- Before the run, have the user open the task board (CLI: `/swarm board`) and confirm, before the first file write, that every file has exactly one owner.

## Step 6: the verification loop

- Every finished page goes to the verifier, which runs `seo-check`. The verifier must be independent: never the agent that wrote the page.
- Every failure report goes through the coordinator to the page's owner; never straight to a worker.
- After a fix, **re-check that page only**; mark it done only when all 8 checks pass. A model saying "it's done" doesn't count.
- If a check can't run for lack of a browser or network, the verifier reports BLOCKED with manual steps; pass them to the user. The page isn't done until that is filled in.
- When all 3 pages pass, stop and report. **Ask the user to open and read at least one finished page themselves**: the verifier is the first reader, it can't be the last.

## Step 7: handoff and the Day-28 review

1. While the context is still fresh, write `handoff/<YYYY-MM>-<cluster>.md` from `templates/HANDOFF.md`: pages shipped, pages blocked and why, the checks that failed most and a rule that would prevent each, coordinator decisions not yet in AGENTS.md, what ChatGPT and Claude answer today to the 5 core questions (word for word), and the run's basic metrics.
2. Propose any rule from the handoff that belongs in AGENTS.md. **Don't edit AGENTS.md until the user says yes.** Details that only apply to this cluster stay in the handoff.
3. Ask the user to put day 28 after publication in their calendar.

**Day 28** (when the user comes back): Search Console grades the run, not the team.

- Pull clicks, impressions and average position for each new URL.
- Ask ChatGPT and Claude the same 5 questions again and compare word for word with the handoff: is the site named now? Is a page cited?
- Write the results into the handoff's re-check list. Before the next run's BUILD.md, read `handoff/` first and apply its rules.

## Using it outside Antigravity

In Claude Code, Codex and similar tools that support skills and subagents, follow the same order and map the roles like this:

| Role in the article | Equivalent |
|---|---|
| Coordinator (Neon) | The main session, on the strongest planning model you can pick |
| Research and page workers (Hydrogen) | Two subagents, each writing only its own folder; if your tool lets you set a subagent's model, pick a cheaper one |
| Verifier | A separate subagent with a **fresh context**, given only the seo-check skill, the page paths and BUILD.md; never reuse the one that wrote the page |
| `/swarm` brief | Give the swarm-brief text to the main session as its instructions |
| `AGENTS.md` | Have the tool load it every session (Codex reads AGENTS.md directly; Claude Code reads CLAUDE.md, which can reference it); follow your tool's own way of doing this |
| Skills folder | Put seo-check wherever your tool loads skills from |

The data source still comes first (Step 1 doesn't change). For UI details like task boards and model settings, go by your tool's current docs.
