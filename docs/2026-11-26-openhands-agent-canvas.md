# OpenHands / Agent Canvas 拆解：离我们最近的正面竞争者

> 日期：2026-11-26 ｜ 数据：GitHub API + 浅读 README/架构文档 + docs.openhands.dev（ACP / Critic）+ 官网定价
> 结论一句话：**它已经不是「开源 Devin」，而是「多 agent 自托管控制台」——这正好是 OneCode Desktop 的位置。**

## 一、事实卡

| 项 | 值 |
|---|---|
| 仓 | `OpenHands/OpenHands`（原 OpenDevin），2024-03-13 建 |
| 规模 | **94,342 stars / 12,645 forks / 9,252 commits / 1,254 未关 issue** |
| 许可 | **MIT**（全生态四仓都是 MIT） |
| 主语言 | **TypeScript**（已从 Python 迁过来，Python 拆进 SDK） |
| 版本 | **v1.46.0**（2026-11-25）；一周发 6 个 minor（1.41→1.46） |
| 产品线 | **Agent Canvas**（前端控制台）／ Cloud ／ Agent Control Plane ／ SDK ／ Enterprise |
| 桌面端 | **Electron 45 + React 19 + TypeScript** |
| 定价 | Free（自托管 MIT）／ **Teams $500/月含 10 人**（+$50/人/月，5,000 会话/月上限）／ Enterprise 定制 |
| 能力参考 | SWE-bench Verified 约 **72%**（自家 SDK + Claude Sonnet 4.5，带 critic 的推理时扩展）；全开源配置约 32–47%（口径来自二手报道，仅作量级参考） |

## 二、它一年内换了两次身份

```
2024  OpenDevin / OpenHands：一个「开源版 Devin」，agent 本体是产品
2025  拆出 software-agent-sdk（V1）：agent 变成库，Agent Server 提供 REST
2026  Agent Canvas：agent 变成可替换件，前端变成「控制中心」
```

**Agent Canvas 的四句话定位**（README 原文改写）：
- 自托管、常驻的「开发控制中心」（不只是聊天）
- 一个前端，**切换多个 Agent Server 后端**：本机 / Docker / VM / K8s(Helm) / Modal / DigitalOcean
- 跑**任何** agent：自家 OpenHands、Claude Code、Codex、Gemini CLI、Pi、OpenCode（走 ACP）
- 定时 + 事件触发（Slack / GitHub / Linear / Jira / Teams / Notion）

## 三、架构（四仓分工这件事本身值得学）

| 仓 | 职责 |
|---|---|
| `OpenHands` | Canvas 前端、控制台、后端选择、本地栈编排 |
| `software-agent-sdk` | Python SDK + **Agent Server**（REST，机器的唯一真相） |
| `typescript-client` | 浏览器可用的 TS 客户端 |
| `automation` | 调度、webhook、运行历史、派发 |

一句话：**前端只画，Server 只跑，Automation 只决定「什么时候跑」。** 三者靠 HTTP/事件解耦，所以同一套前端能指向本机也能指向云。

## 四、ACP：它最该被我们抄的一个决定

**Agent Client Protocol**：JSON-RPC over stdio。Agent Server 把厂商自己的 CLI 当子进程拉起来，Canvas 只负责发消息、渲染回来。

| Provider | 默认命令 |
|---|---|
| Claude Code | `npx -y @agentclientprotocol/claude-agent-acp` |
| Codex | `npx -y @zed-industries/codex-acp` |
| Gemini CLI | `npx -y @google/gemini-cli --acp` |
| OpenCode | `npx -y opencode-ai acp` |
| Pi | `npx -y --package=pi-acp … pi-acp` |

**凭据这一段是硬工程知识，直接能用**：
- **订阅登录优先于 API key**——CLI 已登录时，环境里的 key 根本不生效；onboarding 的 key 字段可以留空
- macOS 上 Claude Code 的凭据在**系统 Keychain**（Linux 是 `~/.claude/.credentials.json`）
- `CLAUDE_CONFIG_DIR` **只挪配置目录，不挪 token**，还会让 SDK 剥掉冲突的 `ANTHROPIC_API_KEY` / `ANTHROPIC_BASE_URL`

→ 这套"谁的机器、谁的登录、谁的 key"的判断，跟我们多 Slot 的实现是同一个问题域。

## 五、Critic：把「会不会成」做成产品功能

- 额外一道评估：读 agent 的工作，**预测成功率**，在时间线里给出分数 + 问题标签（改动不完整 / 缺验证 / 基础设施问题 / 用户会追问）
- **迭代精修**：低于阈值（默认 **0.6**）就把 agent 打回去重做，最多 **3 轮**
- 默认托管 critic 目前免费（用 OpenHands Provider key 认证）

## 六、值得抄的五条

1. **用协议接入，不用 CLI 绑定**。ACP 客户端/适配器生态已经出现（`claude-agent-acp`、`codex-acp`），绑协议才接得住下一个 agent。
2. **后端抽象**：前端不关心 agent 跑在哪。这条我们完全没做——Slot 目前只认本机 PTY。
3. **事件即入口**：自动化的本质是「事件 → 会话」。这是「常驻」的真身，比"7×24 不关机"更准确。
4. **Critic 的用法**：不审内容，审**成功率**，低分自动回炉。跟我们的证据台是互补面。
5. **定价锚点**：自托管按「用户 + RBAC + 预算控制」收费（$500/10 人），**不按 agent 数量计费**。

## 七、它的弱点 = 我们的机会

| 它的现状 | 代价 | 我们的位置 |
|---|---|---|
| Electron + 必须跑 Python agent server（Node 24 + `uv` + Docker 三选一） | 安装链重，首启慢，本地体验"像个 web 服务" | **Tauri + Rust，单二进制** |
| 验收靠 Critic 概率分（模型自评） | 分数高不等于产物对；模型互评不能替代证据 | **产物 + 状态 + 可复核**（证据台） |
| 全栈绑 Slack / Linear / Jira / Teams / Notion | 大陆基本不可用；Cloud 也不在大陆 | 本地优先 + 飞书/微信可达 |
| 团队向：RBAC / SSO / 席位 / 5,000 会话 | 一人公司用不上 | 单用户深度 + **预算控制**（F11 反而更要紧） |
| 一周 6 个 minor，API 与配置在动 | 集成成本高，踩坑文档追不上 | 稳定优先，改动要有迁移 |

## 八、对我们的动作（已登记 backlog）

| # | 事项 | 理由 |
|---|---|---|
| F15 | **ACP 接入 spike**：Slot 增加一条 ACP（JSON-RPC/stdio）通道，先接一个非 Claude Code 的 agent 验证；PTY 路径不动 | 绑 CLI 只能接住一家，绑协议能接住一类 |
| F16 | **审批卡「选项化」+ 未读守卫**：卡片给 2–3 个选项而非一段话；agent 在有待读消息时先读再发 | 见 Commonly 那篇，更轻的协调原语 |
| F17 | **事件触发**：`.onecode/triggers/*.json`，定时 / webhook → 任务，与 F9 手机控制面共用投递路径 | 常驻 = 事件驱动，不是不关机 |

**未登记但需 @architect 评估**：Slot 的后端抽象（本机 / 远程 / 容器）。这是架构级决定，不该由一篇竞品分析直接拍。

## 九、一句话

**它证明我们方向对，也照出我们缺三块：协议层、后端抽象、事件触发。**
它用模型给自己打分，我们用产物说话——这条路更贵，但只有它能被复核。

---

出处：`https://api.github.com/repos/OpenHands/OpenHands`（含 releases / commits）、README、`docs/architecture.md`、`docs.openhands.dev/.../acp-agents`、`.../critic`、`openhands.dev/pricing`、`electron-builder.config.mjs` + `package.json`（Electron 45.3.4 / React 19.3.1）。
SWE-bench 数字为二手汇总（[tensorfeed](https://tensorfeed.ai/harnesses/openhands) 等），仅作量级参考，未采信单一来源。
