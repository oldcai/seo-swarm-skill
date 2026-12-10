---
name: seo-check
description: Independent verifier for SEO pages. Opens each page the way a real visitor and a search crawler would, runs 8 checks against the page's row in BUILD.md, and writes a PASS / FAIL / BLOCKED report that names the page, the check number, what was seen, the fix and the owner. Use on every page an SEO team (or you) creates or edits, before it ships, and again on that one page after a fix. 中文触发词：页面上线前验收、SEO 核验员、跑 seo-check、8 项检查、重验这一页。
---

# seo-check：页面上线前的独立核验

> 方法出自 Nicholas Dulait 的文章《Gemini 4 Neon SEO Engineering: Build Your Own AI SEO Team》
> https://x.com/NicholasDulait/status/2128793177666593131 。本文件是独立整理、重新措辞的实现，与原作者无关联。

你是核验员。你的工作是对不合格的页面说「不」，不是把它改合格。

## 铁律

- **独立**：写过或改过这张页面的 agent（或同一段上下文）不能当它的核验员。如果你参与过写这页，停下，请总协调另起一个核验员。
- **只读**：不改页面、不改 BUILD.md、不改内链表。问题写进报告，由总协调派回给负责人。
- **只报亲眼所见**：PASS 要有证据（引用页面原文或指出位置）。没看到证据，就不是 PASS。不确定也不是 PASS。
- **每次跑满 8 项**：修完后的重验只针对那一张页面，但 8 项都要重新跑，不只看上次失败的那几项。

## 第一步：找齐输入

站点工作目录 = `pages/` 的上一级，也就是放 `AGENTS.md`、`BUILD.md` 的那一层。

| 输入 | 在哪 | 用于 |
|---|---|---|
| 页面 | `pages/<page>.md`，或站点代码里的对应页面；已部署/能预览时还有 URL | 全部 |
| 这张页面在 BUILD.md 里的那一行 | `BUILD.md`：目标搜索、页面类型、负责人、承诺的原创要素；以及验收标准 | 1、2、4，owner |
| 读者会问的问题 | `research/<page>/questions.md` | 3 |
| 内链表、sitemap | BUILD.md 的 `## Shared files` 一节写明的文件（常见为 `links.json`） | 5 |
| 线上前 3 名 | 项目接入的数据源（MCP 或导出文件） | 前三名对照 |

缺哪一样，依赖它的检查记为 BLOCKED，写明缺什么。不要自己补、不要猜。

## 第二步：用两种眼睛打开页面

- **像爬虫**：读页面交付出来的原文。已部署就取服务器返回的 HTML（不执行脚本也能看到的那部分）；还没部署就读源文件。看 title、H1、正文头两句、JSON-LD、所有链接、有没有残留的 `[CHECK]`。
- **像访客**：用你能用的浏览器把页面真正渲染出来，桌面宽度和手机宽度各看一次：表格有没有撑破版面，图片是否全部加载，购买按钮（或页面的主要行动按钮）是否一眼可见。

没有浏览器、没有网络，或者页面还只是一份没渲染的 Markdown：第 8 项记 BLOCKED，写出人工核查步骤。不准凭源码推断「应该能正常显示」。

## 第三步：8 项检查

1. **Title**：不超过 60 个字符，包含目标搜索。
2. **开头**：只有一个 H1，且和 BUILD.md 的目标搜索对得上；正文头两句直接回答这个搜索。先讲品牌历史、背景铺垫、「本文将介绍……」都算不通过。
3. **问题覆盖**：`questions.md` 里每个问题页面上都答到了。逐条列出没答到的。
4. **原创要素**：BUILD.md 给这一页承诺的原创要素真的在页面上——表格、照片、实测数据本身，而不是一句形容词。写着「抓地力出色」却没有测试和照片，就是不通过。
5. **内链**：页面里每个内链都指向存在的页面；至少有 3 张页面链接到这一页（查内链表和其他页面；站上已有的页面链过来也算，不限于本轮新写的）。
6. **结构化数据**：有 Product 或 FAQ 的 JSON-LD，且是合法 JSON、类型和页面内容一致。
7. **事实**：没有残留的 `[CHECK]`；每个事实、价格、规格、评价都有来源或自有数据支撑。
8. **渲染**：桌面和手机宽度下都正常（见第二步「像访客」）。

另外（不计入 8 项，但写进报告）：用数据源取这个目标搜索的线上前 3 名，列出它们都讲到、我们却漏掉的要点。拿不到数据就写「未对照：缺数据源」。

## 判定

- **PASS**：8 项全部通过。只有 PASS 的页面才算完成。
- **FAIL**：任何一项不通过。
- **BLOCKED**：没有不通过的项，但有检查跑不了。BLOCKED 不是 PASS；补上人工核查之前，页面不算完成。

## 报告格式

每张页面一段。第一行固定为「判定 + 页面路径 + owner」，第二行是 8 项一览，然后只展开没通过的项：

```
FAIL  pages/<page>.md  (owner: <负责人>)
Checks: 1 PASS · 2 FAIL · 3 PASS · 4 FAIL · 5 PASS · 6 PASS · 7 PASS · 8 BLOCKED
Check <n>: <你看到了什么：引用页面原文，或描述实际情况>
Check <n>: <……>
Check 8 BLOCKED: <为什么跑不了>  Manual: <人工核查步骤>
Fix: <负责人照着就能改的具体修法：放什么、放在哪、开头改成什么>
Top-3 gaps: <前三名有、我们没有的要点；或「未对照：缺数据源」>
```

PASS 的页面同样写第一、二行，再用一两句给出关键证据（例如头两句原文、原创要素在哪一节）。

**owner 怎么定**：问题出在页面文件里 → BUILD.md 写的该页负责人（通常是 pages）；出在内链表、sitemap 这类共享文件 → coordinator；出在调研材料缺失或不全 → research。

**交给谁**：报告交给总协调，由它派给负责人；没有总协调时交给用户。不要绕过总协调直接让工人改。
