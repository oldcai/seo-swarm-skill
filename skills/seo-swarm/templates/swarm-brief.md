<!-- /swarm 团队简报模板：BUILD.md 批准后填好 <…>，在 Antigravity 输入框键入 /swarm、从补全里选中，再接上下面的正文发出。
     其他工具里把正文作为给主会话的指令。方法出自 Nicholas Dulait：https://x.com/NicholasDulait/status/2128793177666593131 （本模板为独立重写） -->

/swarm 按 BUILD.md 做 <词群名> 这一组页面。

Team（模型必须点名写出，工人默认会继承主对话的模型）：

- coordinator — Gemini 4 Neon。维护 BUILD.md，分配文件，裁决分歧；唯一可写 BUILD.md、<links.json> 和 <sitemap 路径>。
- research — Gemini 4 Hydrogen。只写 `research/<page>/`：每张页面的相关搜索、前 3 名的结构、人们会问的问题（必须写进 `research/<page>/questions.md`）、ChatGPT 和 Claude 今天怎么回答。所有数据来自 <数据源>，不许估。
- pages — Gemini 4 Hydrogen。依据 `research/<page>/` 写 `pages/<page>.md`（代码站则写 <真实页面路径>），只改分配给自己的文件。
- verifier — 独立核验员，不是写稿的那个。对每张写完的页面跑 seo-check skill，把失败经 coordinator 报给该页负责人。

Rules：
- 每份文件只有一个负责人；开写之前在任务板上确认。
- 修完只重验那一页；8 项全过才算完成。
- 卡住时，说清是哪位工人、卡在什么问题上。

先做 <品类页 slug>、<指南页 slug 1>、<指南页 slug 2> 这 3 张。核验员让 3 张全部通过后停下，向我汇报。
