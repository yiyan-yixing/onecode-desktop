# Synapse 拆解：把「对话」当成运行时边界

> 日期：2026-11-26 ｜ 数据：GitHub API + README（中/英/西三语）+ docs.memoh 无关，Synapse 无 docs 站，README 即全部
> 结论一句话：**它的核心不是功能多，而是一个定义——「对话」不是聊天框，是运行时；权限、唤醒、记忆切换都长在这条边界上。**

## 一、事实卡（先说一个前提）

| 项 | 值 |
|---|---|
| 仓 | `zai-org/Synapse`（Z.ai / 智谱旗下），**2026-05-13 建** |
| 规模 | **568 stars / 43 forks / 1,732 commits / 12 未关 issue** |
| 许可 | **Apache-2.0** |
| **活跃度** | **主线最后一次提交 2026-07-29，已停约四个月**；此后只有若干外部 PR（依赖升级、少量修复）未合 |
| 状态 | README 自述「early design and implementation phase，schema 与运行时契约会快速变化，旧数据不保证兼容」 |
| 体量 | 4,440 个文件（单体 monorepo） |

**定位判断**：把它当**设计参考**，不是当竞争对手。它停下来这件事对我们反而有利——可以放心抄设计，不用追版本。

## 二、它的一句话

> **Build AI teams, not chatbots.**
> 把 AI 变成有角色、记忆、权限、协作关系的数字团队。

## 三、核心模型（这张表值得整张抄进我们的设计文档）

| 概念 | 它的定义 | 我们的对应物 |
|---|---|---|
| `Workspace` | 所有权与治理边界：队友、插件、运行时、事件源都在里面 | 项目 / 工作区 |
| **`Conversation`** | **共享运行时**：参与者协作、工作在这里持久化 | **我们的 `Slot` 目前只是一个 PTY 进程** |
| `Actor` | 平台自己托管的原生队友 | Agent 定义 |
| `Remote agent` | 被桥接进来的外部运行时，**不变成原生 actor** | Claude Code（我们唯一的执行体） |
| `Runtime` | 受治理的执行面：已配对设备或沙箱，能力可按对话授予 | Slot 的执行环境 |
| `Resource layer` | 插件 / 技能 / 运行时能力 / 事件源 / 记忆空间，走**同一个授权账本** | `.onecode/` 下的各类对象 |

**最值得盯的一行**：Conversation 是**运行时边界**——参与者、transcript 可见性、actor 会话、唤醒、记忆交接**全部以它为作用域**，而且**没有独立于对话的 API 会话**。

## 四、六个机制（按对我们的价值排序）

### 1. 一次性授权：批准后由服务端「重放」原始调用
> **Consume-once approvals.** Approving replays the exact original call server-side; **the model never retypes it**, and the one-time grant is consumed after use.

这一条解决了一个我们没意识到的问题：**批准的到底是"那个动作"，还是"模型复述的那句话"？**
重放原始调用，等于把"模型可以借批准偷偷改参数"这个漏洞从根上堵掉。

### 2. 单一授权账本
`workspace_resource_grants`：actors / plugins / skills / runtime capabilities / memory spaces / event sources —— **一种对象一种授权，全部一个账本，统一强制**。
好处不是省代码，是**能回答"它能碰什么"**——一个查询就能列出。

### 3. Actor 之间互相唤醒
> An actor's message lands as a **durable wakeup** for another actor.

多 agent 交接**发生在同一份 transcript 里**，不是私聊。谁叫醒谁、为什么叫醒，全员可见。

### 4. 事件与人消息走同一条路径
schedules / webhooks / GitHub / GitLab → **同一个 durable session wakeup**，**没有独立的 job system**。
- actor 可以给自己排下一次唤醒，然后闲置
- 唤醒以"会话可见通知"落地，团队看得见它为什么动
→ 比"另建一个调度器"干净得多，也解释了为什么"事件驱动"才是常驻的正解。

### 5. 远程 agent 是「拉」不是「推」
`packages/remote-agent-daemon` 把 Claude Code / Codex 通过**出站 WebSocket** 桥进对话：
- **Pull, not push**：agent 通过 per-conversation 的 **reverse-MCP 工具面**取消息、发回复；平台**不向它推送未经请求的内容**
- **Granted, not assumed**：插件与运行时能力经同一授权门投射给它
- 需要输入或批准计划时，**任务卡落进对话，任何合格参与者都能答**

### 6. 记忆：不是"压缩掉"，是"归档起来"
> **Lossless context.** Older turns fold into **archive chains** while a **live tail** keeps growing — nothing is silently dropped from the record.

- 记忆存在**权限化 memory spaces** 里，走同一个授权账本
- 每轮都检索（词法 + embedding），一条记忆在一个对话里存下，在共享同一空间的后续对话里浮出来
- 压缩**只做折叠，不改写历史**

## 五、其它值得记的

- **8 个 IM 传输**：飞书 / 微信 / 企微 / 钉钉 / QQ / Telegram / WhatsApp Cloud / WhatsApp 网页协议。**首次接触即绑定**：一个外部会话一对一映射成一个 Synapse 对话。
- **设备即运行时**：只出站拨号，每个操作走**签名信封**；设备会**探测本机装了哪些 CLI**并广告能力目录——不是假设。
- **沙箱**：会话级，turn 开始建、闲置销毁；**计算短暂、文件长存**（content-addressed 快照，别的 actor 能接手）；三档 provider：本地进程 / Docker / 离机 E2B 兼容（CubeSandbox）。

## 六、风险

1. **停了四个月**，且自述处于早期设计期——代码可读性不能当成熟度。
2. **面太宽**：对话运行时 / 设备 / 沙箱 / 8 个 IM / 授权 / 记忆 / 事件，4,440 个文件，单团队很难都做深。
3. 跨工作区协作还是 roadmap 上的空条目（现在只做发现与名册）。

## 七、对我们的启发

| # | 抄什么 | 落到哪 |
|---|---|---|
| 1 | **服务端重放原始调用**（模型不能重打） | **F8 修正**（已回写 backlog） |
| 2 | 卡片的「任何合格参与者都能答」 | F16（选项化审批） |
| 3 | 事件与人消息共用 wakeup，不另建调度器 | F17（事件触发） |
| 4 | 记忆空间走同一个授权账本 | F18/F19（记忆 git 化 + 提案） |
| 5 | **无损归档链 + live tail** | F22（新增） |
| 6 | **Conversation 作为运行时边界** | 需 @architect：我们的 Slot 是否该升级成"对话"这一级对象 |

第 6 条是真正的问题：我们现在的最小单位是**一个 PTY 进程**，Synapse 的最小单位是**一段对话**。前者回答"谁在跑"，后者回答"谁和谁在一件事上"。**这个抽象层级差异，决定了后面所有功能好不好长。**

---

出处：`https://api.github.com/repos/zai-org/Synapse`（含 commits/pulls）、README（English / 简体中文 / Español 三语）、`packages/*` 布局说明。
