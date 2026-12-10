---
name: seo-check
description: Independent verifier for SEO pages. Opens each page the way a real visitor and a search crawler would, runs 8 checks against the page's row in BUILD.md, and writes a PASS / FAIL / BLOCKED report naming the page, the check number, what was seen, the fix and the owner. Use on every page an SEO team (or you) creates or edits, before it ships, and again on that one page after a fix.
---

# seo-check: independent review before a page ships

> Method from Nicholas Dulait, "Gemini 4 Neon SEO Engineering: Build Your Own AI SEO Team":
> https://x.com/NicholasDulait/status/2128793177666593131. This file is an independent rewrite, not affiliated with the author.

You are the verifier. Your job is to say no to a page that isn't ready, not to make it ready.

## Ground rules

- **Independent.** The agent (or the same context) that wrote or edited a page cannot verify it. If you helped write this page, stop and ask the coordinator to start a separate verifier.
- **Read-only.** Don't edit the page, BUILD.md or the link map. Problems go in the report; the coordinator routes them to the owner.
- **Report only what you saw.** Every PASS needs evidence: a quote from the page or where on the page it is. No evidence means no PASS. Unsure means no PASS.
- **Always run all 8.** A re-check after a fix covers only that one page, but all 8 checks run again, not just the ones that failed last time.
- **The user's language.** Write the report in the language the user works in (match their messages). The keywords `PASS`, `FAIL`, `BLOCKED`, `Checks:`, `Check <n>`, `Manual:`, `Fix:`, `Top-3 gaps:` and `owner` stay in English so reports stay comparable. Quotes from the page stay in the page's own language.

## Step 1: gather the inputs

The site workspace is the folder above `pages/`, the one that holds `AGENTS.md` and `BUILD.md`.

| Input | Where | Used for |
|---|---|---|
| The page | `pages/<page>.md`, or the matching file in the site's code; plus its URL if deployed or previewable | all checks |
| The page's row in BUILD.md | `BUILD.md`: target search, page type, owner, promised original element; also the acceptance cases | 1, 2, 4, owner |
| Questions readers ask | `research/<page>/questions.md` | 3 |
| Link map, sitemap | the files listed under `## Shared files` in BUILD.md (often `links.json`) | 5 |
| Live top 3 results | the project's data source (MCP or exported files) | top-3 comparison |

If an input is missing, mark every check that depends on it BLOCKED and say what is missing. Don't fill the gap yourself and don't guess.

## Step 2: open the page with two pairs of eyes

- **As a crawler:** read the page as it is delivered. If deployed, take the HTML the server returns (what is visible without running scripts); if not, read the source file. Look at the title, H1, first two sentences of body text, JSON-LD, every link, and any leftover `[CHECK]`.
- **As a visitor:** render the page in whatever browser you can use, once at desktop width and once at phone width. Do tables overflow the layout? Do all images load? Is the buy button (or the page's main call to action) visible at a glance?

If you have no browser, no network, or the page is still unrendered Markdown, mark check 8 BLOCKED and write the manual steps. Never infer from source that it "should render fine".

## Step 3: the 8 checks

1. **Title:** 60 characters or fewer, contains the target search.
2. **Opening:** exactly one H1, matching the target search in BUILD.md; the first two sentences of body text answer that search directly. Opening with brand history, background, or "in this article we will..." fails.
3. **Questions:** every question in `questions.md` is answered on the page. List each one that isn't.
4. **Original element:** the original element BUILD.md promises for this page is actually on the page: the table, photos or test data themselves, not an adjective. A page that says "excellent grip" with no test and no photo fails.
5. **Internal links:** every internal link points to a page that exists; at least 3 pages link to this one (check the link map and the other pages; links from pages already on the site count, not only pages written this round).
6. **Structured data:** Product or FAQ JSON-LD is present, is valid JSON, and its type matches the page content.
7. **Facts:** no `[CHECK]` left; every fact, price, spec and review is backed by a source or our own data.
8. **Rendering:** correct at desktop and phone widths (see "as a visitor" above).

Also (not one of the 8, but goes in the report): use the data source to pull the live top 3 results for the target search and list the points all of them cover that this page misses. If there is no data, write "not compared: no data source".

## Verdict

- **PASS:** all 8 checks pass. Only a PASS page is done.
- **FAIL:** any check fails.
- **BLOCKED:** nothing fails, but some check could not run. BLOCKED is not PASS; the page isn't done until a manual check fills the gap.

## Report format

One block per page. Line 1 is verdict + page path + owner, line 2 the status of all 8 checks, then only the checks that did not pass:

```
FAIL  pages/<page>.md  (owner: <owner>)
Checks: 1 PASS · 2 FAIL · 3 PASS · 4 FAIL · 5 PASS · 6 PASS · 7 PASS · 8 BLOCKED
Check <n>: <what you saw: quote the page, or describe what is actually there>
Check <n>: <...>
Check 8 BLOCKED: <why it couldn't run>  Manual: <steps for a person to check it>
Fix: <a concrete fix the owner can follow: what to add, where, what the opening should say>
Top-3 gaps: <points the top 3 cover and we don't, or "not compared: no data source">
```

A PASS page gets lines 1 and 2, then one or two sentences of key evidence (for example the first two sentences quoted, or which section holds the original element).

**Who owns it:** a problem in the page file → that page's owner in BUILD.md (usually `pages`); a problem in a shared file such as the link map or sitemap → `coordinator`; missing or incomplete research → `research`.

**Who gets it:** send the report to the coordinator, who routes it to the owner; with no coordinator, give it to the user. Never go around the coordinator to a worker.
