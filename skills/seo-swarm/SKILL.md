---
name: seo-swarm
description: Walks a site owner through building SEO pages with a small AI agent team - one coordinator, a research worker, a page worker and an independent verifier - in the order data, rules, contract, team, verifier, then a Day-28 review in Search Console. Built for Google Antigravity (/swarm, Orchestrator) and adaptable to Claude Code, Codex and similar tools with skills and subagents. Use when someone wants AI agents to plan and write SEO pages or a keyword cluster for their own site, set up an SEO swarm, draft AGENTS.md or BUILD.md for SEO work, write the run handoff, or do the 28-day review. Stops if no real search data is connected. 中文触发词：AI SEO 战队、蜂群做 SEO、/swarm 写页面、给我的网站做 SEO 页面、关键词词群、施工契约 BUILD.md、28 天复查。
---

# seo-swarm：数据 → 规章 → 契约 → 战队 → 核验员

> 方法出自 Nicholas Dulait 的文章《Gemini 4 Neon SEO Engineering: Build Your Own AI SEO Team》
> https://x.com/NicholasDulait/status/2128793177666593131 。本文件是独立整理、重新措辞的实现，与原作者、ChatSEO、Google 均无关联。

你在带用户走完一整轮。顺序不能乱，每一步都建立在上一步之上；某一步没完成，就不进下一步。
需要用户在界面里操作或拍板的地方，明确告诉他做什么，然后等他回复。

本 skill 附带的文件：`templates/AGENTS.md`、`templates/BUILD.md`、`templates/swarm-brief.md`、`templates/HANDOFF.md`，以及同级的核验员 skill `../seo-check/SKILL.md`。

## 第 1 步：确认真实数据源（没有就停）

模型不知道一个词每月有多少人搜，也不知道站上哪张旧页面已经有点击。凭记忆答，只会编；一支战队编得更快。

需要三样数据，来源不限——MCP 服务或导出文件都行，只要能查到**用户自己站点**的真实数据：

1. 用户站点的 **Search Console** 数据（已有页面、排名、点击、展示）。
2. **真实搜索量**（来自关键词数据工具，不是模型估的）。
3. **线上搜索结果**：每个目标搜索当前的前 3 名。

原文作者接的是他自己公司的 ChatSEO MCP；它只是能提供这三样的选项之一，本 skill 不做推荐。

逐项确认后，把每样数据的来源记下来（之后写进 AGENTS.md 和 BUILD.md）。**任何一样拿不到，就停下**：告诉用户具体缺哪一样、可以用什么方式补上（接一个能查到它的 MCP，或导出文件放进工作目录），然后结束本轮回复。在这之前：

- 不给出任何搜索量、排名、点击的数字，哪怕标注「估计」「大约」「仅供参考」。
- 不先替用户列一份关键词清单或页面计划「先凑合用」。
- 不起草 BUILD.md，不写页面。

例外只有一种：Search Console 已接通、但新站还没有数据——如实记为 0，不要补估。

## 第 2 步：独立工作区和模型分工

- 一个网站一个文件夹，不混放两个站：战队会把目录里所有文件都当上下文读。
- 代码/静态站（Next.js、Astro、Hugo、Markdown 博客）：把站点仓库放进这个文件夹，直接改真实页面文件。
- CMS 站（Shopify、WordPress、Webflow）：页面写成 `pages/<page>.md`，验收通过后由用户粘进 CMS。
- Antigravity 里由用户设置：Settings → Models → Orchestrator Settings，Planner 选 Gemini 4 Neon、思考档位 High；Executor 选 Gemini 4 Hydrogen；然后在对话框下方选中 Orchestrator（CLI 里用 `/model` 选）。Neon 需要付费的 Google AI Pro 或 Ultra。
- 先用 High。想调高档位之前，先查是什么卡住了——多半是缺数据，而不是模型不够聪明。

## 第 3 步：写死规章，装好核验员

1. 把 `templates/AGENTS.md` 复制到站点根目录，和用户一起填 `<…>`。它只放永远不变的铁律，保持短。
2. 确认核验员 skill 在站点的 `.agents/skills/seo-check/SKILL.md`。
3. 让用户**新开一个干净对话**，问：「当前加载了哪些项目规则和 skills？」回答里没有 AGENTS.md 的规则和 seo-check，就先修好再往下走——否则核验员根本不会跑。

## 第 4 步：起草本轮施工契约 BUILD.md（你起草，用户批）

1. 先和用户定好本轮的种子搜索词，并问清他手里有什么**一手材料**（自己的实测、照片、规格表、数据）。原创要素只能来自这里，不能编。
2. 用数据源拉出种子词周围的所有搜索：搜索量、站点当前排名和对应页面（若有）、每个搜索的前 3 名。
3. 按搜索意图分组，按 `templates/BUILD.md` 起草：一行一张页面（目标搜索、页面类型、新建还是已有 URL、负责人、原创要素），加上验收标准和共享文件清单。
4. 两个搜索看起来该归同一张页面时，由你（总协调）在 BUILD.md 里写明裁定，工人开工前定死。
5. **这一步只写 BUILD.md 草稿，不碰其他任何文件**，写完给用户审。提醒他重点看文件归属：research 只写 `research/`，pages 只写 `pages/`，内链表和 sitemap 只归 coordinator；任何一份文件挂了两个负责人，都要改掉。

原文的教学样板（越野跑鞋店，不是真实案例），BUILD.md 大致是这样：

| 目标搜索 | 类型 | 负责人 | 原创要素 |
|---|---|---|---|
| trail running shoes | 品类页 | pages | 防滑测试表 |
| best trail shoes for wet rock | 指南页 | pages | 湿岩实测照片 |
| links.json + sitemap | 共享文件 | coordinator | 只有一个负责人 |

## 第 5 步：拉起战队

用户批准 BUILD.md 后，按 `templates/swarm-brief.md` 填好团队简报，让用户在 Antigravity 输入框里键入 `/swarm`，从补全里选中，再接上简报发出。

- **简报里点名写 Hydrogen**。工人默认继承主对话的模型，不写就是让最贵的模型去跑腿。
- 工人只配两名（调研、写稿）。多一名工人就多一双同时改文件的手。只有出现另一件独立、归属清楚的新工作时才加人。
- **第一轮只做 3 张页面**：1 张品类页 + 2 张指南页。这一轮检验的是配合，不是铺满整个词群。
- 开跑前请用户打开任务板（CLI：`/swarm board`），在第一次写文件之前确认每份文件只挂一个负责人。

## 第 6 步：核验循环

- 每张写完的页面交给核验员跑 `seo-check`。核验员必须是独立的，不能是写这页的那个。
- 失败报告一律经总协调派给该页负责人，不绕过总协调直接喊工人。
- 修完**只重验那一页**；8 项全过才把这页标为完成。模型说一句「写好了」不算数。
- 某项因为缺浏览器或网络跑不了时，核验员会报 BLOCKED 和人工步骤；转告用户，补上之前不算完成。
- 3 页全部通过后停下汇报。**请用户自己至少点开读一张成品**：核验员是第一位读者，不能替他当最后一位。

## 第 7 步：交接文档和 28 天复查

1. 趁上下文还在，按 `templates/HANDOFF.md` 写 `handoff/<YYYY-MM>-<cluster>.md`：上线了哪些页、哪些被拦下及原因、最常失败的检查和能防住它的规则、AGENTS.md 里还没有的总协调裁定、今天 ChatGPT 和 Claude 对 5 个核心问题的原话回答、本轮基础指标。
2. 从交接文档里提出值得进 AGENTS.md 的规则，**用户说「好」之前不改 AGENTS.md**。只适用于这一个词群的细节留在交接文档里。
3. 请用户在日历里记下上线后第 28 天。

**第 28 天**（用户回来时）：打分的是 Search Console，不是团队自己。

- 拉每条新 URL 的点击、展示、平均排名。
- 拿同样 5 个问题再问 ChatGPT 和 Claude，和交接文档里的原话逐字对比：站点被点名了吗？页面被引用了吗？
- 结果写回交接文档的复查清单。下一轮新 BUILD.md 开工前，先读 `handoff/`，把里面的规则用上。

## 在 Antigravity 之外使用

Claude Code、Codex 这类支持 skill 和 subagent 的工具，按同样的顺序走，角色这样对应：

| 原文角色 | 对应 |
|---|---|
| 总协调（Neon） | 主会话。用你能选的规划能力最强的模型 |
| 调研、写稿工人（Hydrogen） | 两个 subagent，各自只写自己的目录；若工具能为 subagent 单独指定模型，选便宜些的 |
| 核验员 | 再起一个**全新上下文**的 subagent，只给它 seo-check skill、页面路径和 BUILD.md；不能复用写稿的那个 |
| `/swarm` 简报 | 把 swarm-brief 的内容作为给主会话的指令 |
| `AGENTS.md` | 让工具每次都加载它（Codex 直接读 AGENTS.md；Claude Code 读 CLAUDE.md，可在里面引用它）——具体按你所用工具的做法 |
| skills 目录 | 按你所用工具的 skill 目录放 seo-check |

数据源同样要先接通（第 1 步不变）。任务板、模型设置这类界面细节，以你所用工具的当前文档为准。
