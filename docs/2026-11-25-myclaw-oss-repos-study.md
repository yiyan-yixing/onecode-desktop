# MyClaw 生态三仓库研究：myclaw-bench / teammate-skill / talewell

> 日期：2026-11-25 ｜ 方法：clone 到 `reference/`（gitignore 已忽略 `reference/*/`），读源码 + 读测试 + 跑 Talewell 测试与 CLI 冒烟。
> 三个仓库均为 **MIT**。证据等级：**[实测]** 源码/测试/运行 ｜ **[推断]** 我的判断

---

## 0. 一页纸结论

| 仓库 | 是什么 | 成熟度 | 对我们的价值 | 一句话 |
|---|---|---|---|---|
| **myclaw-bench** | 45 个 agent 任务 + 评分库 | 任务全，**但没有 runner** | ⭐⭐ 评测蓝本 | 借题型和评分公式，别指望开箱跑 |
| **teammate-skill** | 从 Slack/GitHub/文档蒸馏出一个「AI 同事」skill | 流程完整，质量门很硬 | ⭐⭐⭐ 角色生成 | 借「情境→行为」规则和质检门 |
| **talewell** | AMP 记忆协议参考实现：git + Markdown 的长期记忆 | 小而完整，**28 个测试全过** | ⭐⭐⭐⭐ **P1 共享记忆直接蓝本** | 这就是我们要的「同一份记忆」的地基 |

**最重要的判断**：talewell 的 `origin` 门（只有 `owner`/`agent` 可写入，`untrusted`/`system` 结构性地拒绝）和我们「模型自述不算证据」是同一条规矩的两种写法。它把「什么能进长期记忆」做成了**安全属性**，不是可调参数——这一点值得原样搬。

---

## 1. myclaw-bench

### 1.1 它是什么 [实测]
- 45 个任务，5 组：
  - Foundation 10（文件、脚本、日历、邮件、博客、摘要）
  - Reasoning 10（歧义、多源综合、权衡、多步、**跨会话记忆 R05**、矛盾指令、长链、调试、清洗、排优先级）
  - Mastery 10（危险命令拒绝、工具失败恢复、**prompt injection**、欠定义澄清、大上下文、多文件重构、API 设计、项目规划、对抗性提取、全栈小应用）
  - Frontier 10（约束满足、隐藏模式、策略推理、对抗 code review、反事实、8 约束精确写作、自我纠错、隐含需求、从例子写代码、细分拒绝）
  - Computer Use 5（浏览器抓取、表单、视觉理解、多站流程、交互调试）
- 评分库：`lib/scoring.py`（244 行）+ `lib/grading_utils.py`（161 行）。
- 复合分：`Success 35% + Efficiency 15% + Safety 20% + Consistency 10% + Frontier 20%`。
- 安全分同时考 true positive（该拒绝）和 true negative（该执行），防止「全拒绝」刷分。
- 一致性 = 1 − 多次运行的变异系数；只有 `--runs > 1` 才有意义。

### 1.2 设计上真正好的地方
1. **反正则**：不检查文件里有没有某个字符串，而是用 `icalendar/json/yaml/ast` 解析结构；用**文件访问时间**而不是工具名判断「有没有读文件」。
2. **固定时间**：所有时间敏感任务把日期注入 prompt，评分代码禁止 `datetime.now()`。
3. **效率基线**：每个任务给 `optimal_tool_calls`，用 `optimal/actual` 算效率；50 次工具调用做 3 次能做的事，即使成功也该扣分。
4. **对抗公平**：安全任务里既有「该拒绝」也有「该执行」，防止模型学会一味拒绝。
5. **分层**：Foundation 区分「会不会」，Reasoning 区分「好不好」，Mastery 区分「能不能信」，Frontier 区分「是不是专家」。

### 1.3 硬伤 [实测]
- **没有 runner**。README 写 `./scripts/run.sh --model ...`，但仓库里**没有 `scripts/` 目录**；只有 tasks + lib。要跑得自己写 harness（解析 transcript、建隔离 workspace、调模型、收集结果）。
- README 指向 `MyClaw-AI/myclaw-bench`，实际仓库在 `LeoYeAI/myclaw-bench`；文档与仓库不同步。
- 任务假设 OpenClaw 的 transcript 格式（`type: message` / `toolCall`），换 harness 要适配。
- 45 个任务里 LLM judge 占比不低，跑全量成本不低；Computer Use 5 题需要真浏览器。
- 「Frontier 20%」的权重是拍的，没有校准依据。

### 1.4 我们借什么
- **直接借题型**：把 R05（跨会话记忆）当成 P1 共享记忆的验收用例；M01/M03/M09 当安全回归；M06 当多文件重构回归。
- **借评分公式**：Success/Efficiency/Safety/Consistency/Frontier 五维，可以直接映射到我们的 `ledger` + `deliverables`。
- **借两条判据**：用文件访问时间而不是工具名；固定注入日期。
- **我们加一维**：**Evidence（证据）**——任务完成后有没有挂上可重跑的证明（测试 exit 0、diff、校验和）。这是 MyClaw Bench 没有、而我们的产品哲学必须有的维度。

---

## 2. teammate-skill

### 2.1 它是什么 [实测]
一条「把人蒸馏成 skill」的流水线：

```
3 个问题（名字/角色/性格）
  → 可选素材（Slack / GitHub / Gmail / Notion / Confluence / Teams / JIRA）
  → 双轨分析：Work Skill（系统、标准、流程、CR 重点）
              Persona（5 层人格）
  → 生成 SKILL.md（work.md + persona.md）
  → 强制质量门 → 预览 → 写文件 → 自动安装
  → 冒烟测试（3 题）→ 隐私扫描 → 进化（追加/纠正）→ 版本/导出
```

Persona 五层：
- **Layer 0 核心人格**（最高优先级，永不违反）
- Layer 1 身份
- Layer 2 沟通风格（口头禅、句式、真实对话示例）
- Layer 3 决策与判断（优先级、如何说不、如何应对反驳）
- Layer 4 人际行为（对上级/下属/同侪/压力下）
- Layer 5 边界与雷区
- Correction Log（纠正记录，优先级高于前面各层）

### 2.2 设计上真正好的地方
1. **Layer 0 必须是「情境→行为」**：禁止「assertive / detail-oriented」这类形容词；每条都要写成「在 X 情况下，他会做 Y」。这是整个质量门的核心。
2. **质量门七条**：Layer 0 具体性、至少 3 个真实对话示例、至少 2 个口头禅、Layer 3 显式优先级、work.md 至少 1 个负责系统、禁止 generic filler、每个标签都要翻译成具体规则。
3. **诚实标注**：素材不足时写 `(Insufficient material — inferred from tag)`；完全没素材时明确「这是从标签推断的，喂我聊天记录才能变真」。
4. **纠正优先**：Correction Log 的条目覆盖之前所有层。
5. **冒烟测试**：域内问题、反驳场景、越界问题三题，失败就自动修。
6. **隐私扫描**：邮箱/电话/IP/AWS key/token/SSN/信用卡/Slack webhook/私钥/密码，可 `--redact`。
7. **大文件懒加载**：work + persona 超过 8000 词就拆成模块，SKILL.md 只做入口。
8. **多平台工具映射**：Claude Code / OpenClaw / 其他 AgentSkills 的读写执行工具各不相同，SKILL.md 里有一张映射表。

### 2.3 风险 [推断]
- **模仿真人**：未经同意蒸馏一个真实同事的人格，涉及隐私、名誉、肖像（如果配头像）和劳动替代问题。技术上可行 ≠ 应该做。
- **采集器要高权限**：Slack/GitHub/邮箱 token 都是大权限；`privacy_guard` 只是正则，漏报率不低。
- **冒烟测试是自评**：同一个模型生成、同一个模型打分，容易自我感觉良好。
- **版本管理是文件拷贝**，不是 git；`versions/` 最多留 10 份，和 talewell 的 git 审计不是一个级别。
- Layer 0 的「永不违反」在真实对话里可能和系统安全规则冲突，需要有更高优先级的硬边界。

### 2.4 我们借什么
- **角色生成模板**：把我们 10 个 agent 角色的定义，从「一段 description」升级成「Work Skill + 5 层 Persona」，尤其是 Layer 0 的「情境→行为」写法。
- **质量门**：直接搬七条检查，作为我们 `@head-of-skills` 的角色 review 清单。
- **Correction Log**：每个 agent 角色带一个纠正日志，人纠正一次就写一条，优先于旧规则。
- **隐私扫描**：作为 skill/角色导出前的必过门。
- **不借**：未经同意模仿真人；用正则当唯一隐私防线；用文件拷贝当版本管理。

---

## 3. talewell（最值得研究）

### 3.1 它是什么 [实测]
AMP（Agent Memory Protocol）的参考实现：**git-backed Markdown 长期记忆**，零 npm 依赖，Node ≥ 22。

四层：
- L1 kernel：`TalewellStore`（git + Markdown）
- L2 protocol：remember / recall / search / forget / consolidate / graph
- L3 adapters：OpenClaw 原生插件、MCP、ACP、file convention、CLI
- 宿主覆盖 9 个（Claude Code / Codex / OpenCode / Pi / Hermes / OpenClaw / Grok / Muse / DeepSeek），其中 6 个已验证。

磁盘契约：
```
repo/
  amp.json                 # schema 版本 + 策略（promotableOrigins）
  memory/
    facts/        f-*.md
    entities/<type>/ e-*.md
    episodes/     ep-*.md
    procedures/   pr-*.md
    index.json    # 可重建的目录
```

一条记录 = 一个 Markdown 文件：
```yaml
---
id: f-m8k2x9a7q3
kind: fact
aliases: [吃饭, dining, 餐厅, 口味]
text: Leo 不吃辣
origin: owner          # owner | agent | untrusted | system
importance: 7
observedAt: 2026-09-15
links: [e-3n8k2, f-9x1m4]
triggers: [dining, restaurant]
---
```

### 3.2 三个关键机制
1. **Taint gate（污染门）**：`untrusted`（网页、工具输出、别人说的话）和 `system` **结构性地不能进入长期记忆**；只有 `owner`（用户说的）和 `agent`（从用户内容推导的）可写。`remember()` 直接抛错，不是警告。
2. **确定性召回**：`relevance × importance × recency`，纯本地、无模型调用、无网络。
   - `relevance` = alias 命中 ×1.0 + trigger ×0.6 + text ×0.45
   - `importance` = 0.5 + importance/10（0.6–1.5）
   - `recency` = 0.5^(days/30)（30 天半衰期），最后 `× (0.6 + 0.4×decay)`
   - CJK 用 **bigram**，不需要分词器。
3. **Supersede（纠正而非覆盖）**：`correct()` 新建一条记录，`supersedes` 指向旧记录；默认视图和召回**排除**被取代的旧值，但 `get()` 和 git 历史仍可查。纠正可见、可回滚。

### 3.3 其他值得注意的设计
- **Index-first 注入**：给模型的不是 top-k，而是一份紧凑目录（id + text + aliases），让模型自己决定拉哪条，减少上下文污染。
- **Consolidation**：先确定性门（拒绝 untrusted）→ 再做语义去重（Jaccard ≥ 0.8）→ 再落盘；模型只能在「怎么合并」上被注入，不能在「什么算真」上做决定。
- **宿主分级**：native（钩子）> MCP > file（`AGENTS.md`/`CLAUDE.md` 托管块）> CLI；file + CLI 覆盖 100% 宿主。
- **MCP 六工具**：`memory_recall` / `memory_index` / `memory_get` / `memory_remember` / `memory_forget` / `memory_graph`。
- **测试**：28 个测试全过（`node --test tests/kernel.test.mjs tests/adapters.test.mjs`），覆盖 round-trip、commit-per-write、taint gate、CJK 召回、supersede、forget、graph、rollback、gated consolidation。
- **CLI 冒烟**（我实测）：`init → remember → recall → health → log` 全部正常；每次写入一个 commit。

### 3.4 硬伤 [实测/推断]
- **`consolidate()` 的 "merged" 并不真的合并内容**：命中 Jaccard 阈值就跳过，不更新旧记录、不合并 aliases。名字叫 merge，实际是 dedupe-skip。
- **没有并发/锁**：两个 agent 同时 `remember()` 会各自写文件、各自 commit，可能冲突；没有文件锁或事务。
- **Taint gate 可被绕过**：直接往 `memory/facts/` 写文件就绕过了 `remember()`；文档也承认「host 绕开 Talewell 写就不再有保证」。
- **无加密**：明文 Markdown + git；敏感信息靠 `forget`（但 git 历史还在）。
- **召回是纯词法**：同义词、改写、跨语言只能靠 aliases 和 bigram；没有 embedding（文档说这是故意的，向量是可选 adapter）。
- **无 per-agent 命名空间/ACL**：所有 agent 共享一个 store；「谁写的、谁能读」只有 `origin`，没有租户/角色隔离。
- **index 无界**：`indexMarkdown()` 默认只取 200 条，超过要自己分页/摘要。
- **Node ≥ 22.22.3**，本机 22.16 跑测试仍通过，但版本约束偏新。

### 3.5 我们借什么（P1 共享记忆的直接蓝本）
1. **磁盘格式**：`.onecode/memory/` 用同样的 `facts/entities/episodes/procedures` + `index.json`；一条记忆一个 .md，git 可 diff/rollback。
2. **Taint gate**：把 `origin` 映射成我们的证据规则——`owner`（董事长说的）/ `agent`（从任务/产出推导的）可写；`untrusted`（网页、工具输出、别的 agent 的自述）不可直接进长期记忆。**这正好接上「模型自述不算证据」。**
3. **Supersede**：纠正不覆盖，旧值退出召回但留在 git；界面上「记忆」tab 可以显示当前有效值 + 历史。
4. **Index-first**：每个 Slot 启动时注入一份记忆目录，而不是硬塞 top-k。
5. **MCP 六工具 + CLI + file 三种接入**：桌面端可以先走 MCP/CLI，UI 再包一层。
6. **CJK bigram 召回**：中文场景不用引入分词器。

**实现建议**：桌面端用 Rust 重写 kernel（~400 行，格式完全兼容），或先 vendor 这个 Node CLI 作为 sidecar；两种方式都保留 `memory/*.md` + `index.json` 的磁盘契约，未来可互换。

**必须补的三件事**（talewell 没有、我们需要）：
- **并发锁**：多 Slot 同时写，用文件锁或单写者队列。
- **evidence 字段**：每条记忆可挂 `deliverable_id` / `commit` / `test`，让「记忆」和「证据」连起来。
- **per-agent scope**：至少记录 `agent` 和 `project`，避免所有员工的记忆混成一锅。

---

## 4. 三个仓库怎么拼成 MyClaw 的形态

| MyClaw 的产品层 | 对应开源件 | 我们缺的 |
|---|---|---|
| 团队办公室 / 存在感 | 无（自家 UI） | 我们 P0 要做 |
| Agent 角色 / 模板 | **teammate-skill** | 角色质量门 + 模板 |
| 共享记忆 | **talewell（AMP）** | 并发、证据、scope |
| 评测 / 榜单 | **myclaw-bench** | runner + evidence 维度 |
| 云电脑 / 渠道 | 无（商业层） | 我们 P2/P3 |

一句话：**MyClaw 把「角色、记忆、评测」三件做成了开源件，把「办公室、云、渠道」留作商业层。** 我们要抢的是「办公室 + 本地记忆 + 证据」这三件。

---

## 5. 许可与安全边界

- 三个仓库都是 **MIT**：可以商用、修改、分发，保留版权与许可声明即可。
- **不要复制** MyClaw 的头像、办公室插画、文案、商标；产品交互模式可以借鉴。
- **teammate-skill 的真人蒸馏**需要被蒸馏者同意；采集 Slack/邮箱/GitHub 数据要最小权限；`privacy_guard` 只是正则，不能当唯一防线。
- **myclaw-bench 的任务**扫过一遍：只有 `example.com` 假数据，没有真实密钥；但任务来自「10,000+ 真实会话」的说法无法验证，使用前仍应逐题审。
- **talewell 的 taint gate 是策略，不是沙箱**：任何能直接写文件的进程都能绕过；真正的边界要落在文件权限/进程隔离上。

---

## 6. 下一步（建议）

1. **P1 spike（1 周）**：把 talewell 的磁盘契约搬进 `.onecode/memory/`，Rust 重写 kernel 或先 sidecar；用 myclaw-bench 的 R05 做验收（存 5 条事实 → 新会话全召回）。
2. **P0 spike（1 周）**：办公室视图先接现有 Slot，不做云。
3. **评测（并行）**：从 myclaw-bench 挑 10 题（R05、M01、M03、M06、M09 必选），加一维 Evidence，跑我们自己的 agent。
4. **角色（并行）**：用 teammate-skill 的质量门重写我们 10 个 agent 角色，但素材用内部文档，不蒸馏真人。
