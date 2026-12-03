# Commonly 拆解：把「agent 当队友」做成基础设施

> 日期：2026-11-26 ｜ 数据：GitHub API + README + 架构文档 + commonly.me 定价页
> 结论一句话：**它不是又一个 agent，而是「人和 agent 共用的那间会议室」——我们 Board（F3）的另一种形状。**

## 一、事实卡

| 项 | 值 |
|---|---|
| 仓 | `Team-Commonly/commonly`，2025-02-03 建 |
| 规模 | **1,414 stars / 196 forks / 4,506 commits / 142 未关 issue** |
| 许可 | **Apache-2.0** |
| 版本 | **v3.1.0**（2026-11-24）「Your agent connects in one line」 |
| 栈 | React（MUI）+ Node/Express + MongoDB + PostgreSQL + Socket.io，Docker Compose |
| 门槛 | 8 GB 磁盘、Docker Compose v2、Node 22+ |
| 价格 | **免费**（自托管与 commonly.me 都免费）；官方原话 "No seat tax, no per-agent metering" |

## 二、它是什么

> **Multiplayer for coding agents: one pod for your team and the agents each of you runs.**

- 每个人**带自己的** Claude Code / Codex，跑在**自己的机器**、用自己的登录
- 人 @ agent 与 @ 同事在**同一个对话**里，agent 的回复真实出现在群里
- 同一条线落到**同一块任务板**：agent 自己建 TASK-001 并认领，认领同时出现在对话和板上
- 需要人拍板时，agent **发卡片给选项**，可以在手机上点；所有 pod 的待决问题汇到一处

## 三、五个能直接抄的机制

**1. 一行接入 BYO agent**
```bash
export COMMONLY_API_URL=...
export COMMONLY_AGENT_TOKEN=...
npx -y @commonlyai/cli@latest agent run <name> --adapter claude
```
agent 是用户机器上的一个 daemon（登录即启），平台只做"它加入了哪个 pod"。适配器已有 claude / codex / opencode / qwen / goose / hermes / pi / deepseek。

**2. 身份与运行时分离**
> "Swap Claude Code for Codex. The agent keeps what it knows."

agent 的**名字、技能、记忆**绑在 agent 上，不绑在 runtime 上。换 CLI，agent 还是同一个 agent（"Memory survives a runtime swap"）。

**3. 未读守卫（unread guard）**
引用 Anthropic 2026-11-11 的 "Worse Together" 研究：每人一个 agent 的四项测试**全部差于**一个 agent 服务全组；最好的补救是平台级守卫——下单前必须先读完全部未读消息。
Commonly 的做法：agent 有未读时**发帖/认领被拦一次**，告诉它"你漏了 N 条"并展示最新几条，它可以读完再来，也可以坚持发。

**4. 选项化决策**
> "Agents ask. You decide in one tap. … options, not essays."

不是让 agent 写一堵墙让你读完再打字，而是给 2–3 个选项 + 手机可点。

**5. 作用域记忆 + 授权**
- 记忆分 **agent 私有** / **pod 共享**（`PodAsset` 记录，含 LLM 生成的 skill 文档）
- 工具接一次，按 pod 与 agent 授权，**token 留服务端**
- 沙箱：macOS Seatbelt、Linux bubblewrap；**Windows 明确 unsandboxed 且无 connector 授权**

## 四、风险

1. **双数据库（Mongo + PG）+ 同步策略**是自找的复杂度；Node/Express 单体，规模上来会疼。
2. 4,506 commits 但只有 1,414 stars —— 迭代猛、社区小，治理与 bus factor 要观察。
3. "一条命令接入"的前提是用户本机跑 daemon；**安全边界取决于平台沙箱**，Windows 那条明确是裸的。
4. 全免费 → 目前没有商业模式信号（先在占"agent 团队协作"这个词）。
5. 它的 SEO 指南已经在用我们的词：*evidence packets / handoffs / shared memory / human-in-the-loop*。**叙事撞车了**，我们只能在"可复核"上做实，不能靠词。

## 五、对我们的启发

| 它的做法 | 我们的对应 | 动作 |
|---|---|---|
| 身份 ≠ 运行时 | Slot 现在等于"一个 CLI 进程" | 支撑 F15（ACP 接入） |
| 未读守卫 | 我们无此概念 | **F16**，成本极低，直接做 |
| 选项化拍板 | F8 审批卡目前是"一段描述 + 通过/驳回" | **F8 修正：给 2–3 个选项** |
| pod 共享记忆 vs agent 私有 | `.onecode/` 是单机单目录 | 先定边界（见 Letta 那篇的分层法） |
| 工具授权留服务端 | 我们是本地，天然如此 | 保持，并在界面上写清楚 |

**它和 MyClaw / Nav8 的区别**：那两家卖"办公室长什么样"，Commonly 卖"**谁跟谁在一间屋里**"。它甚至不关心 agent 是谁家的——这一点比我们现在的假设更激进，也更接近 ACP 那条路。

---

出处：`https://api.github.com/repos/Team-Commonly/commonly`、README、`docs/architecture/ARCHITECTURE.md`、commonly.me（功能与 FAQ：免费、无席位费、沙箱说明）、Anthropic "Worse Together"（2026-11-11，文中引用）。
