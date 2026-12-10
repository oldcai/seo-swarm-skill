<!-- Contract template for one run: the coordinator drafts it from real data; work starts only after the user reviews and approves it. Rewritten every run.
     Method from Nicholas Dulait: https://x.com/NicholasDulait/status/2128793177666593131 (this template is an independent rewrite) -->

# BUILD: <cluster name, e.g. the seed search>

Status: <DRAFT | APPROVED by <user> on <date>>
Data: <data source>, pulled on <date>
Page language: <language the pages are written in>

## Searches

Grouped by intent. Every number comes from the data source; no estimates.

| Search | Monthly volume | Our position / page | Top 3 | Intent group |
|---|---|---|---|---|
| <...> | <...> | <... or none> | <URL 1>, <URL 2>, <URL 3> | <...> |

## Pages

One row per page. One intent per page, one owner per page.

| page | Target search | Type (category / guide / comparison) | URL (new / existing) | owner | Original element |
|---|---|---|---|---|---|
| <slug> | <...> | <...> | <...> | pages | <first-hand material from the user, stated precisely: which test, how many photos, which table> |

This run builds: <slugs of 1 category page + 2 guides>

## Merge decisions

When searches look like they belong on one page, the coordinator decides here:

- <search A> and <search B> → <merge into <page> / keep separate, with the reason from the data>

## Acceptance cases

- Each search intent in the cluster has exactly one page; no two pages compete for the same search.
- The first two sentences of each page answer its target search.
- Each page carries the original element promised in the table above.
- <link structure, e.g.: the category page links to every guide; every guide links back to the category page>
- Today's ChatGPT and Claude answers to the 5 core questions are saved word for word, for comparison on day 28.
- <any other acceptance case from the user>

## Shared files

| File | Single owner |
|---|---|
| `research/` | research |
| `pages/` (only the pages assigned to it) | pages |
| `<links.json>` (internal link map) | coordinator |
| `<sitemap path>` | coordinator |
| `BUILD.md` | coordinator |
