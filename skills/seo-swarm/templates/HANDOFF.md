<!-- 交接文档模板：一轮通过后立刻写，存为 handoff/<YYYY-MM>-<cluster>.md。下一轮开工前先读它。
     方法出自 Nicholas Dulait：https://x.com/NicholasDulait/status/2128793177666593131 （本模板为独立重写） -->

# Handoff: <词群名> — <日期>

## Pages shipped

| URL | 目标搜索 | 原创要素 | 上线日期 |
|---|---|---|---|
| <…> | <…> | <…> | <…> |

## Pages blocked

- <page>：<卡在哪一项、为什么、下一步>

## Checks that failed most

| 检查项 | 失败次数 | 能防住它的规则 |
|---|---|---|
| Check <n> | <…> | <…> |

## Coordinator decisions not yet in AGENTS.md

- <裁定> — 提议进 AGENTS.md：<是 / 否，理由>（用户同意前不改 AGENTS.md）

## AI answers today（原话，不要改写）

5 个核心问题，每个都记 ChatGPT 和 Claude 的原文回答；对方引用了来源就一并记下。

### Q1: <问题>
- ChatGPT（<日期>）：<原话> 来源：<… 或 none>
- Claude（<日期>）：<原话> 来源：<… 或 none>

### Q2–Q5: <同上格式>

## Run metrics

- 耗时：<…>
- 出动工人数：<…>
- 模型：<coordinator / workers / verifier 各用什么>
- 未通过的检查：<…>
- 额度消耗：订阅 <界面显示的数字>；API 账单 <…>（分开记）

## Day 28 re-check — <上线日期 + 28 天>

- [ ] Search Console：每条新 URL 的点击、展示、平均排名
  - <URL>：clicks <…> · impressions <…> · avg position <…>
- [ ] 同样 5 个问题再问 ChatGPT 和 Claude，和上面原话逐字对比
  - 站点被点名了吗：<…>
  - 页面被引用了吗：<…>
- [ ] 结论和要带进下一轮的规则：<…>
