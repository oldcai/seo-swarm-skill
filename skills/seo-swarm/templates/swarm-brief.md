<!-- /swarm team brief template: fill in the <...> placeholders after BUILD.md is approved. In Antigravity, type /swarm in the input box, pick it from autocomplete, then send it followed by the text below.
     In other tools, give the text to the main session as its instructions. Method from Nicholas Dulait: https://x.com/NicholasDulait/status/2128793177666593131 (this template is an independent rewrite) -->

/swarm Build the <cluster name> pages from BUILD.md.

Team (name every model; workers otherwise inherit the main conversation's model):

- coordinator: Gemini 4 Neon. Keeps BUILD.md current, assigns files, settles conflicts. The only one who writes BUILD.md, <links.json> and <sitemap path>.
- research: Gemini 4 Hydrogen. Writes only `research/<page>/`: related searches for each page, how the top 3 are structured, the questions people ask (always in `research/<page>/questions.md`, each with its source: a related-questions entry on a live results page, or a named top-3 page that answers it), and what ChatGPT and Claude answer today. All data from <data source>; no estimates.
- pages: Gemini 4 Hydrogen. Writes `pages/<page>.md` (or <real page path> on a code site) from `research/<page>/`, in <page language>. Edits only the files assigned to it.
- verifier: independent, never the agent that wrote the page. Runs the seo-check skill on every finished page and reports failures to the page's owner through the coordinator.

Rules:
- Every file has exactly one owner; confirm it on the task board before anything is written.
- After a fix, re-check that page only; a page is done only when all 8 checks pass.
- When stuck, say which worker is stuck and on what.
- Talk to me and write reports and handoff notes in <working language>.

Start with these 3: <category page slug>, <guide slug 1>, <guide slug 2>. Stop when the verifier passes all 3, then report to me.
