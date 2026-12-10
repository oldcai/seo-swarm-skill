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

| # | What it checks |
|---|---|
| 1 | Title is 60 characters or fewer and contains the target search |
| 2 | Exactly one H1; the first two sentences answer the search directly |
| 3 | Every question in `research/<page>/questions.md` is answered |
| 4 | The original element promised in BUILD.md is actually on the page (the test, photos or table itself, not an adjective) |
| 5 | Every internal link resolves; at least 3 pages link to this one (pages already on the site count) |
| 6 | Product or FAQ JSON-LD is valid |
| 7 | No `[CHECK]` left; every claim has a source or our own data |
| 8 | Renders correctly at desktop and phone sizes |

The verifier must be independent of the agent that wrote the page, and it only reads, never edits. If a check can't run for lack of a browser or network, it reports BLOCKED with manual steps instead of passing it. Once everything passes, you still read at least one finished page yourself: the verifier is the first reader, it can't be the last.

## Without Antigravity

The main flow is written for Antigravity (Orchestrator settings, `/swarm`, `.agents/skills/`). In Claude Code, Codex and similar tools with skills and subagents, the coordinator is the main session and the two workers and the verifier are subagents; the verifier must have a fresh context and never be the one that wrote the page. For UI and configuration details, follow your tool's own way of doing things; the end of `seo-swarm/SKILL.md` has a mapping table.

## Limitations

As the article's author himself points out:

- Gemini 4 Neon was only released on 2026-11-18. The traffic curves in the article come from the same process his team has run for a long time; this four-agent team has no ranking results of its own yet.
- Neon and Orchestrator in Antigravity need a paid Google AI Pro or Ultra plan; menu paths, the task board and slash commands follow Google's current docs.
- On a small site of twenty or so pages, four agents may not beat one careful human.
- The trail-running shoe shop used throughout the article is a teaching example, not a real client; on your site, different things will break.

This repo is an independent write-up of a public article's method, not affiliated with the original author, ChatSEO or Google.

## License

MIT, see [LICENSE](LICENSE).
