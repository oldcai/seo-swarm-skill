# Auditing an existing site

> Method from Nicholas Dulait, "Gemini 4 Neon SEO Engineering: Build Your Own AI SEO Team":
> https://x.com/NicholasDulait/status/2128793177666593131. This file is an independent rewrite, not affiliated with the author, ChatSEO or Google. The audit adaptation is this repo's own.

Use this when the user wants pages that already exist checked, not new pages built: a quality review of some pages or the whole site, "why does this site get rejected / not rank", or a review before submitting the site somewhere. The same team and the same seo-check run backwards: the contract is reconstructed from what is live, and the output is a report, not pages.

## Ground rules

- **Read-only.** An audit changes nothing on the site: no edits to its code, content, rules files or settings, no deploys, no resubmissions. Everything you write goes into one audit folder (for example `seo-audit/<YYYY-MM-DD>/` in the workspace, or wherever the user says): `BUILD.md`, `research/`, `reports/`, `REPORT.md`, and any data you pulled.
- **Live pages are the evidence.** Check what the site serves; use the source only to say which file to change.
- **Same language rule** as the main skill: the user's language for everything you write; report keywords stay in English.

## 1. Data

- **Search Console** for the site and **live search results** are still required, and never estimated. If either is missing, stop and say which, as in Step 1 of the main skill. Search Console connected but no data for a page: record 0.
- **Search volumes are not needed**, because no new page is being planned. If none are connected, record "Search volumes: not connected, not used" in BUILD.md and REPORT.md and go on. Never put an estimated volume anywhere; where you need a sense of demand, use Search Console impressions and label them as impressions.

## 2. Rules

- If the site already has a rules file (`AGENTS.md` or similar), leave it alone. Never copy `templates/AGENTS.md` over it, or into the site at all.
- Use the 7 standing rules from `templates/AGENTS.md` as review criteria, above all rule 2 (one intent, one page), rule 3 (no invented facts) and rule 4 (something the top 3 don't have).

## 3. Retroactive BUILD.md

Write `BUILD.md` in the audit folder: one row per indexable URL in the sitemap.

| URL | Source file | Page type | Scope (full / parity / other) | Target search | Impressions / clicks / avg position | Original element the page claims | owner |
|---|---|---|---|---|---|---|---|

- **Target search:** the non-brand query with the most Search Console impressions for that page, with the date range. If the page has no data, write "no Search Console data" and then the search its title claims to answer.
- **Original element:** what the page itself claims to offer that is first-hand (own tests, screenshots, data tables, own material). "none" is a valid value.
- **Conflicts:** flag every group of pages aimed at the same intent, with the Search Console queries they split. Translations of the same page are a pair, listed on separate rows, not a conflict.

## 4. Scope

- **Full** (research and all 8 checks): the pages that carry the site, such as the home page, landing pages and articles in the main language.
- **Parity** (translated pages): is it the same content as the original, or was only the shell translated? Translated pages inherit the original's per-page findings.
- **Other** (contact, legal, utility pages): no 8-check run, but include them in the site-level pass.

For each full-scope page the research worker writes `research/<page>/questions.md`. Every question carries its source: a related-questions entry on a live results page (with the query and date), or a named top-3 page that answers it. Keep the list to what those sources show.

## 5. Per-page checks

An independent verifier, never the agent that drafted BUILD.md or did the research, runs seo-check on every full-scope page, one report per page in `reports/<page>.md`, both pairs of eyes (raw HTML and a real render at desktop and phone width).

## 6. Site-level pass

The 8 checks look at one page at a time and miss what only shows across pages. In the first real audit this is where the most important findings were. Check at least:

- **Same first screen:** take first-screen screenshots of the key pages and compare them side by side. Flag pages whose first viewport is identical or nearly so.
- **Templated or near-duplicate pages:** same structure and wording with only names swapped.
- **No-script view:** what the raw HTML shows without scripts: placeholders such as "Loading…", empty lists, zero counters.
- **Thin pages in the sitemap.**
- **Images that don't match their words:** open the image itself and compare it with its alt text and caption.
- **Contradictions:** statements that conflict with the product as it works or with another page on the site (quote both sides).
- **Dead ends:** primary navigation that takes a first-time visitor to an empty state.

Report these in their own section of REPORT.md, marked as outside the 8 checks.

## 7. Coordinator acceptance

Before the report goes to the user, the coordinator re-measures a sample of the findings itself, at least one per conclusion and one per finding type: re-fetch the page, recount, open the image, read the cited source line. Mark each sampled finding **confirmed**, **overstated** or **not verified**, fix or drop what is overstated, and put the sample table in the report. Whoever re-measures must not be the agent that produced the finding: in a run with a single agent, hand the sample to a fresh-context agent, or label the sample as self-checked.

## 8. REPORT.md

In this order:

1. **Conclusions first:** the 3 to 5 issues most likely behind the user's problem, each with pages and evidence.
2. **Page × check table:** one row per full-scope page, columns 1–8 (PASS / FAIL / BLOCKED), and a count that keeps content failures (checks 2, 3, 4, 7, 8) apart from hygiene failures (1, 5, 6).
3. **Conflicts:** the groups of pages competing for one intent.
4. **Site-level findings** (outside the 8 checks).
5. **Fix list, by priority:** page, source file, what to change, and what first-hand material the owner must supply.
6. **Acceptance sample:** confirmed / overstated / not verified.
7. **Not verified:** everything you could not check, and why.

Keep **observed facts** apart from **guesses about a third party's reasons** (an ad network's reviewer, a search engine): put guesses in their own clearly labelled part, never state them as cause, and never promise that working through the fix list will change that third party's decision.
