# Memoh 拆解：MyClaw 目标形态，已经有人做出来了

> 日期：2026-11-26 ｜ 数据：GitHub API + README + docs.memoh.ai（memory / compaction / approvals / acp 四篇原文）
> 结论一句话：**「每个 agent 一台云电脑 + 长期记忆 + 大陆渠道全通」= 我们定下的 MyClaw 3.0 目标形态。它是那个形态的实现版。**

## 一、事实卡

| 项 | 值 |
|---|---|
| 仓 | `felinics/Memoh`，**2026-01-12 建**（十个月） |
| 规模 | **2,828 stars / 268 forks / 1,897 commits / 31 未关 issue** |
| 许可 | **AGPL-3.0**（⚠️ 强 copyleft，抄代码要开源；抄设计不受限） |
| 语言 | **Go** |
| 活跃度 | 2026-11-22 仍在推，**活跃** |
| 部署 | Cloud（app.memoh.net）＋ 自托管 `curl -fsSL https://memoh.sh \| sh`，**带 CN 镜像开关** |
| 生态 | Twilight（Go AI SDK，对标 Vercel AI SDK）/ **Connect-It**（凭据网关，一个 MCP 端点接所有 SaaS）/ **Supermarket**（技能市场）/ UI（Vue 3 + 教 agent 用的 skills） |

## 二、它是什么

> **每个 AI agent 拥有自己的云电脑**：独立文件系统、桌面、浏览器、网络、长期记忆；**合盖也不下线**。
> 可以用自己的 key 跑它内置的 agent，也可以把现成的 **Claude Code / Codex 托管进工作区**。

对话渠道：Telegram / Discord / **飞书 / 微信** / Web UI。还有 MCP 工具、定时任务、浏览器操作。

## 三、六个机制

### 1. 每 bot 一个容器工作区
`/data` 隔离，**bot 之间互相看不见**。这是 MyClaw「一个 agent 一个云电脑」的最小实现。

### 2. 分级授权（按人、按渠道）
`chat` → `read files` → `write files` → `execute commands` → `manage`。
**一个任务给需要的级别，不多给**；两张名单（渠道成员 / 工作区成员）决定谁能给到哪一级。

### 3. 工具审批：动作前批准，且诚实说明它不是什么
> Approval always happens before the action, so reviewing the request is **your moment of control, not damage control**.
> **An approval gates the proposed action — it does not undo work that already ran, and it cannot retract a message that was already sent. … it is not a rollback button.**

这一句值得原样抄进我们 F8 的文案：**审批不是回滚按钮**。它防的是"还没发生的事"，不是"已经发生的后果"。

### 4. 凭据接管（credential takeover）
bot 在可见桌面里撞到**登录墙 / 验证码**时：
1. **人接管屏幕**，自己输入密码 / passkey / 验证码
2. 交回控制权
3. **凭据从你的键盘进站点，agent 从头到尾没拿到**
4. 浏览器会话留在工作区，后续任务仍是登录态

这是"人不是审批员、而是操作员"的一个具体形态——比"把密码给 agent"高一档。

### 5. 压缩策略：按模型窗口的相对值，零配置
- 可压缩历史超过 **50%** 窗口 → 本轮结束**后台**压缩
- 超过 **75%** 还没压完 → 下一轮前**同步**压
- 目标：压回约 **40%**
- 前提：模型必须声明 `context_window`
- **typed records** 保证：工具调用与其结果**永不被拆开**；媒体降级为 `[image]` / `[file]` 标记

对比 Letta 的"靠 agent 自己判断"，这是**工程默认值**路线——更笨，但不会忘。

### 6. 记忆是 provider 层，且与"会话压缩"明确分开
- Provider 三选一：**Built-in 记忆图 / Mem0 / OpenViking**
- 三个操作：**新建**（手输，或**从对话里抽取**）、**搜索/编辑/删除**、**Compact**（给 `ratio` 0.3–0.8 与 `decay days`，重写记忆集）、**Rebuild**（换 embedding 模型后重索引）
- 原文强调：**memory compaction ≠ context compaction**（前者重写记忆库，后者压当前 prompt）

### 7. ACP 接 Claude Code / Codex（又一家）
三种 setup：**API Key / OAuth / self-managed**。
- Codex 支持 **device code**（显示验证 URL + 一次性码）
- Claude Code 支持粘贴 `claude setup-token` 的 token
- **adapter 是 npm 包，每次 server 启动解析最新版**——平台不用升级就能拿到适配器修复；失败回退到镜像内置版本
- **reasoning effort 按会话选**（Codex 默认 medium，Claude Code 默认 high）

## 四、风险

1. **AGPL-3.0**：任何代码级复用都会传染。**只抄设计，不抄实现。**
2. Go 技术栈与我们的 Rust/TS 不重合，工程经验可迁移性有限。
3. 「每个 agent 一台云电脑」的成本结构重——这正是我们判断"抄人不抄云"的原因。
4. 记忆依赖外部 provider（Mem0 等），**自有记忆模型不是它的护城河**。

## 五、对我们的启发

**1. 目标形态已经被验证了**
我们 11-25 定的「抄人不抄云」，前提是"人做对了、云做错了"。Memoh 证明了**云这条路也能做对**——只是要付容器成本与运维成本。我们的差异必须更锋利：
> **不是"每个 agent 一台电脑"，是"每个任务一份可复核的账"。**

**2. 三条可直接抄的机制**

| 机制 | 落到哪 |
|---|---|
| **审批不是回滚按钮**（文案与边界） | F8 |
| **凭据接管**（人输密码，agent 从不经手） | **F21 新增** |
| **压缩用相对窗口的固定阈值**（50/75/40） | F18/F22 |

**3. 它把大陆渠道全做了**：飞书 / 微信 / 企微 / 钉钉 / QQ / LINE。我们 F9 的通道选型不必再论证，**照着做就是及格线**。

**4. adapter 版本策略很聪明**：npm 包 + 每次启动解析最新版 + 失败回退内置。这解决了"平台发版跟不上 CLI 变化"的老问题，值得进 F15 的设计。

---

出处：`https://api.github.com/repos/felinics/Memoh`、README、`docs.memoh.ai/guides/{memory,compaction,approvals,acp}.md`、`docs.memoh.ai/llms.txt`。
