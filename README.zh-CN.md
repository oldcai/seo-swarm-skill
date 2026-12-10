[English](README.md) | 简体中文

# seo-swarm-skill

让一支小型 AI 战队给你的网站做 SEO 页面：一个总协调拍板，两个工人跑腿（调研、写页面），一个独立核验员逐页验收、不合格就打回；28 天后由 Search Console 打分。

方法出自 Nicholas Dulait（[@NicholasDulait](https://x.com/NicholasDulait)）的文章《Gemini 4 Neon SEO Engineering: Build Your Own AI SEO Team》，原帖：

https://x.com/NicholasDulait/status/2128793177666593131

本仓库是对这篇公开文章方法的独立整理和重写，不是原文的翻译或转载。

配套讲解视频（中文，5 分钟）：https://youtu.be/PGgetz1yFCI

## 核心是一个顺序

**数据 → 规章 → 契约 → 战队 → 核验员**，最后交给 28 天后的 Search Console。

1. **数据**：接上能查到你自己 Search Console、真实搜索量和线上搜索结果的数据源。模型不知道一个词每月有多少人搜，硬问只会编。**没有真实数据，skill 会停下，不会替你估。**
2. **规章**：`AGENTS.md` 写死长期铁律——一个搜索意图一张页面、不编造事实、每页至少带一样前三名没有的东西。
3. **契约**：`BUILD.md` 由 AI 拉真实数据起草，一行一张页面（目标搜索、负责人、承诺的原创要素），你审过再批。每份文件只挂一个负责人。
4. **战队**：四个角色，工人只配两名。第一轮只做 3 张页面。
5. **核验员**：逐页跑 8 项检查，报告写清哪一页、哪一项、看到了什么、怎么修、归谁修；改完只重验那一页，8 项全过才算完成。

## 仓库里有什么

```
skills/
  seo-swarm/                 主 skill：带你走完整条流程
    SKILL.md
    templates/AGENTS.md      长期铁律
    templates/BUILD.md       本轮施工契约（AI 起草，你批）
    templates/swarm-brief.md /swarm 团队简报：四个角色、各自模型、各自能写的目录
    templates/HANDOFF.md     交接文档：最常失败的检查、今天 AI 对 5 个问题的原话、Day 28 复查清单
    references/audit.md      排查模式：审已有的站，只读，最后交一份报告
  seo-check/
    SKILL.md                 核验员：8 项检查、怎么像访客和爬虫一样打开页面、报告格式
```

## 安装

先把仓库克隆到本机：

```bash
git clone https://github.com/oldcai/seo-swarm-skill ~/seo-swarm-skill
```

**Google Antigravity**：放进站点工作目录的 `.agents/skills/`（一个网站一个文件夹）。

```bash
cd ~/my-site-seo        # 换成你的站点工作目录
mkdir -p .agents/skills
cp -R ~/seo-swarm-skill/skills/seo-swarm ~/seo-swarm-skill/skills/seo-check .agents/skills/
```

**Claude Code**：全局放 `~/.claude/skills/`，或只给某个项目放 `.claude/skills/`。

```bash
# 全局
mkdir -p ~/.claude/skills
cp -R ~/seo-swarm-skill/skills/seo-swarm ~/seo-swarm-skill/skills/seo-check ~/.claude/skills/

# 或只给当前项目
mkdir -p .claude/skills
cp -R ~/seo-swarm-skill/skills/seo-swarm ~/seo-swarm-skill/skills/seo-check .claude/skills/
```

装好后新开一个对话，问一句「当前加载了哪些 skills？」，确认 `seo-swarm` 和 `seo-check` 都在。

skill 文件用英文写，但 agent 会用你的语言和你对话，页面、核验报告和交接文档也用你的语言写；报告里的 FAIL / PASS / BLOCKED / Check n / Fix / owner 这几个关键词保持英文。站点语言和你的语言不同时（比如你说中文、站点是英文），在 BUILD.md 的 `Page language` 里写明页面用什么语言。

## 怎么起步

在站点工作目录里对 agent 说：「用 seo-swarm 帮我给 <你的网站> 做 <种子搜索词> 这一组页面」。它会按下面的节奏带你走（原文给的第一周排期）：

| 天 | 做什么 |
|---|---|
| Day 1 | 建独立文件夹，设好模型分工，接通数据源 |
| Day 2 | 写好 AGENTS.md，装好 seo-check，新开干净对话确认都加载了 |
| Day 3 | 让 AI 起草第一个词群的 BUILD.md，审完文件归属再批准 |
| Day 4 | `/swarm` 跑前 3 张页面，逐条读核验员的报告 |
| Day 5 | 自己读一遍成品，上线通过的页面，写交接文档，日历里记下 28 天后复查 |

数据源用什么都行，只要能查到你自己站点的 Search Console、真实搜索量和线上搜索结果——一个 MCP 服务，或者导出文件放进工作目录。原文作者用的是他自己公司的 ChatSEO，它是选项之一，这里不做推荐。

## 核验员的 8 项检查

| # | 类别 | 查什么 |
|---|---|---|
| 1 | 搜索规范 | Title 不超过 60 个字符，包含目标搜索 |
| 2 | 内容 | 只有一个 H1；正文头两句直接回答这个搜索 |
| 3 | 内容 | `research/<page>/questions.md` 里注明了来源的每个问题都答到了 |
| 4 | 内容 | BUILD.md 承诺的原创要素真的在页面上（实测、照片、表格本身，不是一句形容词；图片要打开看，和图注对得上） |
| 5 | 搜索规范 | 每个内链都能打开；至少 3 张页面链接到这一页（站上已有的页面也算；只出现在全站共用导航或页脚里的链接不算） |
| 6 | 搜索规范 | 有合法的 JSON-LD，类型和页面相符（商品、文章、游戏或应用；页面上有 FAQ 才要 FAQPage），且和页面可见内容一致 |
| 7 | 内容 | 没有残留的 `[CHECK]`；每个说法都有来源或自有数据。要判一句话「说错了」，必须把页面原句和依据两边都引出来；不精确但属实只记备注，不算失败 |
| 8 | 内容 | 桌面和手机尺寸下都能正常显示，首屏能看到这一页自己的标题，而不只是各页共用的区块 |

8 项全过才算完成，但每份报告把内容类失败（2、3、4、7、8）和搜索规范类失败（1、5、6）分开写，「每页都没过」时也能看出是哪一类问题。

核验员必须独立于写页面的那个 agent，只读不改。哪一项因为没有浏览器或网络跑不了，它报 BLOCKED 并给出人工核查步骤，不会当作通过。全部通过后，你自己仍要至少读一张成品：核验员是第一位读者，替不了你当最后一位。

## 排查已有的站

同一套 skill 也能用来审一个已经上线的站，比如排名上不去、或者广告联盟一直以「低价值内容」拒审的站。对 agent 说类似「用 seo-swarm 查一下 <你的网站> 为什么被判低质量」，它会照 `seo-swarm/references/audit.md` 走：

- **只读**：不改站上任何东西，也不动你已有的规则文件。产出全部放进一个审计目录。
- **数据**：Search Console 和线上搜索结果仍然必须有；搜索量不需要，因为不规划新页面。
- **倒推的 BUILD.md**：sitemap 里每个可索引 URL 一行，写这一页在 Search Console 里曝光最多的非品牌词、它的数据，以及页面自称的原创要素（可以写「无」）。标出抢同一个搜索意图的页面；同一页的翻译是一对，不算抢词。
- **检查**：撑起整站的那些页面跑满 8 项，翻译页做对照检查，再加一轮单页检查看不到的**全站检查**：各页首屏是否一模一样、模板化的页面、不执行脚本时 HTML 里有什么、sitemap 里的薄页、图片和 alt 文字对不上、自相矛盾的说法、导航把新访客带到空页面。
- **报告**：结论先行，一张页面 × 检查项的总表，按优先级排的修复清单（哪一页、哪个源文件、改什么、需要你提供什么一手材料），以及没能核实的事项。看到的事实和对审核方理由的推断分开写，不承诺照清单改完就能改变第三方的决定。报告交给你之前，总协调会自己抽样复测一部分发现。

## 不用 Antigravity 也能用

主流程按 Antigravity 写（Orchestrator 设置、`/swarm`、`.agents/skills/`）。在 Claude Code、Codex 这类支持 skill 和 subagent 的工具里：总协调就是主会话，两个工人和核验员是 subagent；核验员必须是全新上下文，不能让写稿的那个自己验自己。界面和配置细节按你所用工具的做法来，`seo-swarm/SKILL.md` 末尾有对照表。

## 局限

照原文作者自己交的底：

- Gemini 4 Neon 2026-11-18 才发布。原文里的流量曲线来自作者团队长期在跑的同一套流程，这支四个 agent 的战队本身还没有自己的排名成绩。
- Antigravity 里的 Neon 和 Orchestrator 需要付费的 Google AI Pro 或 Ultra；菜单路径、任务板、斜杠命令以 Google 当前文档为准。
- 全站只有二十来张页面的小站，四个 agent 未必比得过一个细心的真人。
- 原文贯穿全篇的越野跑鞋店是教学样板，不是真实客户；用在你的站上，出问题的环节会不一样。
- 本仓库第一次真实使用（审一个 56 个 URL 的线上站）显示：只跑单页检查，会漏掉各页之间的雷同，比如好几张页面首屏一模一样。排查模式里的全站检查就是为这个加的。

本仓库是对公开文章方法的独立整理，和原作者、ChatSEO、Google 都没有关联。

## License

MIT，见 [LICENSE](LICENSE)。
