English | [简体中文](README.zh-CN.md)

# seo-swarm-skill

Have a small AI agent team build SEO pages for your site: one coordinator makes the calls, two workers do the legwork (research, writing pages), and an independent verifier checks every page and sends back whatever isn't ready. On day 28, Search Console grades the result.

The method comes from Nicholas Dulait's ([@NicholasDulait](https://x.com/NicholasDulait)) article "Gemini 4 Neon SEO Engineering: Build Your Own AI SEO Team". Original post:

https://x.com/NicholasDulait/status/2128793177666593131

This repo is an independent, reorganised rewrite of the method in that public article, not a translation or a copy of it.

Companion explainer video (in Chinese, 5 minutes): https://youtu.be/PGgetz1yFCI

## It's all about the order

**Data → rules → contract → team → verifier**, then hand the grading to Search Console on day 28.

1. **Data:** connect a data source that can see your own Search Console, real search volumes and live search results. A model doesn't know how many people search a phrase each month; ask it anyway and it makes numbers up. **Without real data the skill stops; it won't estimate for you.**
2. **Rules:** `AGENTS.md` fixes the standing rules: one search intent per page, never invent facts, every page carries at least one thing the top 3 results don't.
3. **Contract:** the AI drafts `BUILD.md` from real data, one row per page (target search, owner, promised original element), and you review and approve it. Every file has exactly one owner.
4. **Team:** four roles, only two workers. The first run builds 3 pages.
5. **Verifier:** runs 8 checks on every page; the report says which page, which check, what it saw, how to fix it and who owns the fix. After a fix only that page is re-checked, and it's done only when all 8 pass.

## What's in the repo

```
skills/
  seo-swarm/                 main skill: walks you through the whole run
    SKILL.md
    templates/AGENTS.md      standing rules
    templates/BUILD.md       this run's contract (AI drafts, you approve)
    templates/swarm-brief.md /swarm team brief: four roles, their models, the folders each may write
    templates/HANDOFF.md     handoff: checks that failed most, today's AI answers to 5 questions word for word, Day-28 checklist
    references/audit.md      audit mode: checking a site that already exists, read-only, ending in a report
  seo-check/
    SKILL.md                 verifier: 8 checks, how to open a page like a visitor and a crawler, report format
```

## Install

Clone the repo first:

```bash
git clone https://github.com/oldcai/seo-swarm-skill ~/seo-swarm-skill
```

**Google Antigravity:** put both skills in your site workspace's `.agents/skills/` (one folder per site).

```bash
cd ~/my-site-seo        # replace with your site workspace
mkdir -p .agents/skills
cp -R ~/seo-swarm-skill/skills/seo-swarm ~/seo-swarm-skill/skills/seo-check .agents/skills/
```

**Claude Code:** globally in `~/.claude/skills/`, or for one project in `.claude/skills/`.

```bash
# global
mkdir -p ~/.claude/skills
cp -R ~/seo-swarm-skill/skills/seo-swarm ~/seo-swarm-skill/skills/seo-check ~/.claude/skills/

# or just the current project
mkdir -p .claude/skills
cp -R ~/seo-swarm-skill/skills/seo-swarm ~/seo-swarm-skill/skills/seo-check .claude/skills/
```

Then open a new conversation and ask "Which skills are loaded?" to confirm `seo-swarm` and `seo-check` are both there.

The skill files are written in English, but the agent talks to you in your language and writes pages, verifier reports and handoff notes in it too; only the report keywords FAIL / PASS / BLOCKED / Check n / Fix / owner stay in English. If your site's language differs from yours (say you speak Chinese and the site is in English), set `Page language` in BUILD.md.

## Getting started

In your site workspace, tell the agent: "Use seo-swarm to build the <seed search> pages for <your site>." It takes you through this schedule (the first week laid out in the article):

| Day | What to do |
|---|---|
| Day 1 | Create the site folder, set up the model split, connect the data source |
| Day 2 | Write AGENTS.md, install seo-check, confirm in a fresh conversation that both are loaded |
| Day 3 | Have the AI draft BUILD.md for the first cluster; review file ownership before approving |
| Day 4 | Run the first 3 pages with `/swarm`; read every verifier report |
| Day 5 | Read a finished page yourself, publish the pages that passed, write the handoff, put the day-28 re-check in your calendar |

Any data source works as long as it can see your own site's Search Console, real search volumes and live search results: an MCP server, or exported files in the workspace. The article's author uses ChatSEO, his own company's product; it is one option, not a recommendation.

## The verifier's 8 checks

| # | Kind | What it checks |
|---|---|---|
| 1 | hygiene | Title is 60 characters or fewer and contains the target search |
| 2 | content | Exactly one H1; the first two sentences answer the search directly |
| 3 | content | Every question in `research/<page>/questions.md` that names its source is answered |
| 4 | content | The original element promised in BUILD.md is actually on the page (the test, photos or table itself, not an adjective; images are opened and compared with their captions) |
| 5 | hygiene | Every internal link resolves; at least 3 pages link to this one (pages already on the site count; links only in shared navigation or footer don't) |
| 6 | hygiene | Valid JSON-LD of a type that fits the page (product, article, game or app; FAQPage only if the page shows an FAQ), consistent with what's visible |
| 7 | content | No `[CHECK]` left; every claim has a source or our own data. Calling a claim wrong needs both sides quoted; imprecise but true is a note, not a failure |
| 8 | content | Renders correctly at desktop and phone sizes, and the first screen shows this page's own heading, not just a shared block |

A page is done only when all 8 pass, but each report separates content failures (2, 3, 4, 7, 8) from search-hygiene failures (1, 5, 6), so "every page fails" doesn't hide which kind of problem it is.

The verifier must be independent of the agent that wrote the page, and it only reads, never edits. If a check can't run for lack of a browser or network, it reports BLOCKED with manual steps instead of passing it. Once everything passes, you still read at least one finished page yourself: the verifier is the first reader, it can't be the last.

## Auditing an existing site

The same skills can check a site that already exists, for example one that ranks poorly or that an ad network keeps rejecting for low-value content. Tell the agent something like "Use seo-swarm to check why <your site> is judged low quality." It then follows `seo-swarm/references/audit.md`:

- **Read-only:** nothing on the site is changed, and your existing rules file is left alone. Everything goes into one audit folder.
- **Data:** Search Console and live search results are still required; search volumes aren't, since no new page is planned.
- **Retroactive BUILD.md:** one row per indexable URL in the sitemap, with the page's top non-brand Search Console query, its numbers, and the original element it claims ("none" allowed). Pages competing for one intent are flagged; translations are pairs, not conflicts.
- **Checks:** the 8 checks on the pages that carry the site, a parity check on translations, plus a **site-level pass** the per-page checks can't do: identical first screens across pages, templated pages, what the HTML shows without scripts, thin pages in the sitemap, images that don't match their alt text, contradictions, navigation into empty states.
- **Report:** conclusions first, a page × check table, a prioritized fix list (page, source file, change, first-hand material you need to supply), and what couldn't be verified. Observed facts are kept apart from guesses about a reviewer's reasons, and nothing promises that fixing the list changes a third party's decision. The coordinator re-measures a sample of findings before you see it.

## Without Antigravity

The main flow is written for Antigravity (Orchestrator settings, `/swarm`, `.agents/skills/`). In Claude Code, Codex and similar tools with skills and subagents, the coordinator is the main session and the two workers and the verifier are subagents; the verifier must have a fresh context and never be the one that wrote the page. For UI and configuration details, follow your tool's own way of doing things; the end of `seo-swarm/SKILL.md` has a mapping table.

## Limitations

As the article's author himself points out:

- Gemini 4 Neon was only released on 2026-11-18. The traffic curves in the article come from the same process his team has run for a long time; this four-agent team has no ranking results of its own yet.
- Neon and Orchestrator in Antigravity need a paid Google AI Pro or Ultra plan; menu paths, the task board and slash commands follow Google's current docs.
- On a small site of twenty or so pages, four agents may not beat one careful human.
- The trail-running shoe shop used throughout the article is a teaching example, not a real client; on your site, different things will break.
- From this repo's first real run (an audit of a live 56-URL site): the per-page checks alone missed what was the same across pages, such as several pages with an identical first screen. That is what the audit's site-level pass is for.

This repo is an independent write-up of a public article's method, not affiliated with the original author, ChatSEO or Google.

## License

MIT, see [LICENSE](LICENSE).
