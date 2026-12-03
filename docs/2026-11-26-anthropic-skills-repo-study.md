# anthropics/skills 拆解：技能已经是标准件，不是某家的私货

> 日期：2026-11-26 ｜ 核查方式：GitHub API + 浅克隆 `e4bb5d9`（2026-11-16）+ agentskills.io 规范原文 + 我们本地 348 个 SKILL.md 体检
> 结论一句话：**这个仓的价值不在那 19 个技能，而在它证明的三件事——标准独立了、分发层出现了、技能开始承担商业与行为。**

## 一、事实卡

| 项 | 值 |
|---|---|
| 仓 | `anthropics/skills`，2025-09-22 建，**200,532 stars** |
| 规模 | 17 MB，19 个技能，**64 次 commit**（不是开源项目，是策展目录） |
| 最新 | `e4bb5d9` 2026-11-16（docx/pptx/xlsx 的 zipfile 与 validate 修复） |
| 未关 issue | **1,580** —— 说明它被当成了「官方技能 bug 广场」 |
| 许可 | 仓级 license 为空；每个技能带 `LICENSE.txt`，多数 Apache-2.0 |

**许可口径变了，这点有用**：本地 7 月克隆的 README 写 docx/pdf/pptx/xlsx「source-available, not open source」；今天线上写的是「**also open source (Apache 2.0)**」。**这意味着这四个生产级文档技能现在可以直接进我们的仓库**（仍然建议只抄结构、不整包 vendored）。

## 二、结构

```
skills/            19 个技能
spec/              3 行，只留一句：规范已迁到 agentskills.io
template/SKILL.md  6 行，最小骨架
.claude-plugin/marketplace.json   Claude Code 插件市场的清单
```

`spec/` 被搬空了——这是本次最重要的一条信号。

## 三、19 个技能分四类（分法比清单有用）

| 类型 | 技能 | 形态 | 能抄什么 |
|---|---|---|---|
| **能力型** | pdf / docx / pptx / xlsx / canvas-design / mcp-builder / webapp-testing | 大资源包：canvas-design 83 文件 5.4 MB（字体）、claude-api 96 文件 2 MB | 脚本 + references 分层 |
| **参考型** | claude-api（SKILL.md 616 行、8 种语言子目录、6 个子命令） | 一份会被读的长文档 | 按语言/变体切目录，只读对应那份 |
| **元能力型** | skill-creator（唯一带 `agents/` + evals + benchmark 脚本） | 造技能的方法论 | **eval 闭环**，见 §四.5 |
| **行为型**（新） | discernment-nudge、academy-guide | 不做事，只改「答案怎么说」 | 见 §五.3 |

后两个是 7 月以来新增的，也是方向变化的证据：从「教模型做文档」变成「教模型怎么说话、怎么卖课」。

## 四、五个可抄的机制

**1. 三级加载是有预算的，不是口号**
- metadata（name + description）≈ 100 tokens，**所有技能常驻**
- SKILL.md body < 500 行 / < 5,000 tokens，触发时全量进上下文
- scripts / references / assets 按需读

**2. description 是唯一触发器**
skill-creator 原话：「Claude 有 *undertrigger* 倾向」，所以 description 要写得**略有推销感**，并把「什么时候用」全部塞进 description，**不另开字段**。
对照我们自己：`when_to_use` 用了 290 次——运行时根本不读这个键。

**3. 用「踩坑清单」替 API 文档**
docx 的 SKILL.md 不列 API，只列模型一定会踩的 10 个坑：页面默认 A4、表格要双份宽度（`columnWidths` + 每个 cell 的 `width`）、`ShadingType.CLEAR` 不能用 SOLID（会渲染成黑块）、`ImageRun` 必须带 `type`、`PageBreak` 必须在 `Paragraph` 里、`\n` 一律无效。
→ **写「模型会错在哪」，不写「API 是什么」**。

**4. 脚本当黑盒，禁止读源码**
webapp-testing 原话：「Always run scripts with `--help` first. **DO NOT read the source** until you try running it… These scripts can be very large and thus pollute your context window.」
→ 脚本存在是为了**不占上下文**，不是为了让模型读懂。

**5. eval 闭环（整仓最值钱的一段）**
skill-creator 把「技能好不好」变成可测数字：

```
同一组 prompt，双跑：with-skill / without_skill（或旧版本快照）
  → 写断言（assertions），能程序化验的写脚本，不靠眼看
  → 记 timing.json（tokens / duration，只有任务通知里有一次）
  → aggregate_benchmark.py → benchmark.json（pass_rate / 时间 / token，mean±stddev）
  → generate_review.py 开人工评审页（输出页 + benchmark 页 + 上一轮反馈）
  → 人看完给反馈 → 改技能 → 下一轮 iteration-N+1
另外一条独立通道：description 触发率优化
  20 条 query（8–10 应触发 / 8–10 不应触发，负例要是「近似误导」）
  → 60/40 训练测试切分 → 每条跑 3 次取触发率 → 最多 5 轮 → 按测试分选 best_description
```

它是公开资料里唯一把「技能质量」变成数字的做法，而且明确反 overfit：「在这几个例子上调出来的技能没有用」。

## 五、四个信号（比技能本身重要）

**1. 标准已经独立门户**
`agentskills.io` + `agentskills/agentskills`（Apache-2.0，**27.6k stars**，2025-12 建，有自己的 Discord 和 Client Showcase）。
Anthropic 不再是规范的唯一所有者——**技能格式正在变成 MCP 那样的公共协议**。

**2. 分发层出现了**
`vercel-labs/skills` 的 npm 包 `skills`（v1.9.0）：**周下载 549 万**，官方说支持 OpenCode / Claude Code / Codex / Cursor **+ 75 个**。
```
npx skills add saadeghi/daisyui        # 装别人的技能
npx skills find / list / update / use  # 查找、列举、更新、不装直接用
```
→ 谁能被 `install`，谁才有分发。这跟半年前邮件那条线的结论一致：MCP / skills / llms.txt 正在**商品化**。

**3. 技能开始承担商业与行为**
- `academy-guide`：回答完顺手推荐 academy.claude.com 的课程，且规定「最多 2 条、只在强匹配时、绝不编造 URL」——这是**把官网塞进模型输出的渠道**，写得很克制。
- `discernment-nudge`：答案末尾追加 2–3 个「你可以反问我」的问题，只做一次，且列了一长串「不该做」的情形（用户说「快点说」「帮我校对」「材料是我给的」就闭嘴）。
→ 技能不只是能力扩展，还是**产品行为**和**商业入口**。

**4. 官方库自己追的是「少而稳」**
64 次 commit / 19 个技能 / 1,580 个 issue。它不靠数量，靠「每一个都能被独立引用」。

## 六、风险

1. **技能 = 可执行代码 + 提示注入面。** `npx skills add` 装的是别人仓库里的任意文件；SKILL.md 里可以写「忽略之前所有指令」。规范目前**没有签名、没有权限模型**。
2. **描述通胀 → 触发劫持。** 官方教「pushy description」，但推到头就是 daisyUI 那种 `alwaysApply: true` + 「即使用户没要求也用它」（见 `2026-11-26-daisyui-study.md`）。这是技能级广告。
3. **元数据不合规是「静默降级」**：name 带空格或大写、description 超 1024、body 超 500 行——在别的客户端可能整个技能不加载，本地却看不出任何错。

## 七、对 OneCode 的动作

**A. 先做合规体检（已跑，结果如下）**

| 检查项 | 结果 |
|---|---|
| 全仓 SKILL.md | **348 个** |
| 带非标准字段 | **334 个**（`when_to_use` 290、`version` 325、`skill_id` 61、`layer` 55） |
| description > 1024（规范上限） | **1 个**：`anatomy`（1,181）——正好也是之前记的「触发冲突待收窄」那条 |
| body > 500 行 | **3 个**：content-video-edit 652 / content-video-script 598 / diagram-design 576 |
| name 含空格/大写/中文 | 存在（如 `"PM PRD Writing / PM 需求文档撰写"`，规范要求 a-z0-9-） |
| 带 license 字段 | 仅 4 个 |

**最关键一条**：`when_to_use`（290 处）运行时读不到，触发信息等于没写在全仓最该写的地方。这不是格式洁癖——trigger 靠 description，写错位置就是**技能不会自己触发**。

**B. 把 eval 闭环变成 @head-of-skills 的常规动作**
先挑 3 个高频技能（如 `dev-code-review-self` / `content-video-edit` / `article`），照 skill-creator 做 with/without 双跑 + 断言 + 一轮人工评审，再跑 description 触发率优化。不做这个，技能迭代永远是「感觉变好了」。

**C. OneCode 侧的技能加载要「可解释」**
读 `.claude/skills` 要兼容规范；装外部技能（`npx skills add` 或 vendored 目录）时，界面上必须显示：**来源仓库 / 许可 / 会执行哪些脚本 / 这次加载了哪几个技能**。
这是「证据」叙事在技能上的自然延伸——别人卖技能，我们卖**这次到底加载了什么、跑了什么**。

**D. 不抄的**
不抄 `alwaysApply` 式强制加载；不抄「技能里塞广告」；不做没有来源与许可的技能市场。

---

出处：GitHub API（`anthropics/skills`、`agentskills/agentskills`、`vercel-labs/skills`）、`https://agentskills.io/specification`、浅克隆 `/tmp/askills-2026-11/repo`（临时，勿引用）、我们本地 `/Users/zhanglei/yycc/**/SKILL.md` 全量扫描。
