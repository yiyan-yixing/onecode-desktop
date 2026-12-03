# 工作场所之争：MyClaw vs Nav8 vs Omarchy vs OneCode

> 日期：2026-11-25 ｜ 类型：横向对比 + 我们的位置
> 单篇拆解：
> - MyClaw：`2026-11-25-myclaw-target-teardown.md`
> - Nav8：`2026-11-25-nav8-teardown.md`
> - Omarchy：`2026-11-25-omarchy-teardown.md`
> - 硬件：`2026-11-25-local-ai-hardware-ms-s1-max.md`

---

## 0. 结论

2026 年 11 月，四个产品在同一句话上收敛：

> **别卖「一个员工」，卖「一间办公室」。**

区别只在**办公室修在哪**。而「办公室」这个词，已经从差异化变成了共识——**差异化必须换维度。**

---

## 1. 四家对比

| | MyClaw 3.0 | Nav8 | Omarchy 4.5 | OneCode（我们） |
|---|---|---|---|---|
| **底座** | 云 VM（4–64 vCPU） | 自研 CEF 浏览器 | Arch + Hyprland + Quickshell | 桌面 + 文件 + 多 Slot PTY |
| **办公室在哪** | 云端团队办公室（等轴测 3D） | 浏览器即办公室 | OS 即办公室 | 工位 + 证据台 |
| **Agent 形态** | 四层解耦：Agent/Engine/Model/Runtime | 每 workspace 一个，chat = agent | OS 内 23 家 provider 的 default agent | 多 Slot，每 Slot 一个 agent |
| **模型** | 50+，Cloud 为主 | 任选 + 本地 | 任选（含本地 Ollama） | 任选 + 本地 omlx |
| **凭证** | 平台代管 | 复用浏览器会话 + Keychain | 复用本地 CLI 登录态 + 多账号 | 复用本机环境 |
| **安全模型** | 动作点授权 | 审批卡（同卡跨 Mac/iPhone） | **默认不打断**（反面教材） | 审批 + 证据 |
| **常驻** | 云上 7×24 | 合盖即停（建议 Mac mini） | 本机 | **x230 7×24** |
| **大陆可用** | ❌ 区域限制 | ❌ 无中文/无渠道 | ❌ 需自行折腾 | ✅ |
| **收费** | $20–200/月，Credits 黑箱 | 免费 beta，模型费自付 | 免费开源 + 基金会 | 待定；ledger 透明 |
| **护城河** | 云 + 生态 + 渠道 | 浏览器全栈 + NAP 专利 | 默认值 + 社区 + 人格 | **证据 + 常驻 + 可达 + 成本透明** |

---

## 2. 三个真问题

### 2.1 「办公室」已是共识，不是卖点

三家都在用同一个隐喻。再说「我们是 agent 的办公室」没有信息量。
**能站住的差异只有四个字：证明做完。**

- MyClaw 给你看「 teammates 在工位上动」；
- Nav8 给你看「标签页在跑」；
- Omarchy 给你看「系统被改了」；
- **我们能给的是：这次产出挂了哪个 commit、哪次测试 exit 0、哪条证据能重跑。**

这不是功能，是**信任模型**。前两家的信任是「你能看见过程」，我们的是「你能复核结果」。

### 2.2 三家都在偷换「本地」

- MyClaw 的「本地」是客户端，计算在云；
- Nav8 的「本地」是真的，但**合盖就停**；
- Omarchy 的「本地」是真的，但它是桌面，不是常驻服务。

**真正的「本地常驻办公室」目前没人做完整。** 这是 x230 的位置，也是 MS-S1 MAX 这类盒子的机会。

### 2.3 安全模型正在分叉

| 取向 | 代表 | 代价 |
|---|---|---|
| 流畅优先（默认不打断） | Omarchy | 插件未沙箱、审批形同虚设 |
| 审批优先（卡在动作点） | Nav8、MyClaw | 打断多、需要人常在 |
| **审批 + 可复核** | 我们 | 要建证据链，工程量最大 |

第三条最贵，但只有它能同时服务「让 agent 真干活」和「出事能追责」。

---

## 3. 我们该做什么（已登记 backlog）

| # | 事项 | 来源 | 说明 |
|---|---|---|---|
| F8 | **审批卡** `.onecode/approvals/<id>.json` | Nav8 | 绑 deliverable；通过 → 执行 → 自动写证据。Board = 审批队列 + 证据台 |
| F9 | **手机控制面** | Nav8 | Telegram/飞书：审批 + 晨报 + 发起任务 |
| F10 | **任务 → 可重跑应用** | Nav8 | 完成的任务生成输入表单 + 运行历史 + 证据链接 |
| F11 | **额度/成本面板** | Omarchy + 我们 ledger | 谁在花钱、还剩多少、该切到哪；多账号切换 |
| F12 | **编译式执行 spike** | Nav8 NAP | 重复工作流编译成确定性脚本，执行期零模型调用，天然可复现可哈希 |

已有的 F3–F7（Board / 决策记录 / 交接卡 / 冲突防护 / MyClaw 对齐）不变，F8–F12 是**在同一张图上补「信任与常驻」两块**。

---

## 4. 一句话

**三家在争「办公室长什么样」，我们在争「办公室说的话算不算数」。**
形可以抄，证据抄不走。

---

## 5. 2026-11-26 追加：三家直接压到我们位置上（本文标题保留，实为七家）

前一天的四家还在"办公室长什么样"上竞争；第二天又看了三家，**它们已经不讲比喻，直接做同一件事**。

| 新增 | 它自称 | 和我们的重合度 | 详见 |
|---|---|---|---|
| **OpenHands / Agent Canvas** | self-hosted developer control center | ★★★★★ 多 agent + 多后端 + 自动化 + 桌面端 | `2026-11-26-openhands-agent-canvas.md` |
| **Commonly** | multiplayer for coding agents | ★★★★ 人与 agent 同屋、一块板、BYO agent | `2026-11-26-commonly-multiplayer-pods.md` |
| **Wemux** | **AI-Native Organization OS** | ★★★★★ 组织即数据模型 + worker-first | `2026-11-26-wemux-organization-os.md` |
| **Letta**（非竞争，借鉴） | platform for stateful agents | 记忆架构，不是同类产品 | `2026-11-26-letta-memory-architecture.md` |

**三条被反复验证的判断（可以定案了）**
1. **绑协议 > 绑 CLI**：OpenHands 走 ACP 跑 Claude Code / Codex / Gemini / Pi / OpenCode；Commonly 走 adapter；Wemux 走 runtime 三选一。**三家都在做"agent 可替换"**。
2. **控制面与执行分离**：Wemux 说"控制面永不执行代码，只回报 diff/日志/产物"；OpenHands 拆 Agent Server；Commonly 让 agent 跑在用户机器。**三家都在做执行边界**。
3. **事件驱动才是「常驻」**：OpenHands 的 Automation + webhook，Wemux 的通道收任务，Commonly 的 pod 消息。**没有一家靠"不关机"讲常驻**。

**我们唯一没有被抄走的东西**：
> 它们都记录「发生了什么」（diff、日志、消息），**没有一家把"这次为什么算完成"做成可复核的证据对象**。

所以 F8（审批卡）/ F18–F19（记忆 diff）不是附加功能，是**唯一还没人占的位**。
新增 backlog：**F15 ACP 接入 / F16 选项化审批 + 未读守卫 / F17 事件触发 / F18 记忆 git 化 / F19 记忆提案 / F20 执行边界契约**。
