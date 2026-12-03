# Backlog / 待办池

> 未排期的想法、需求、bug 记录于此。排期后移入 roadmap.md 或 active/。

---

## 功能

| # | 描述 | 来源 | 优先级 | 状态 |
|---|------|------|--------|------|
| F1 | 右侧边栏增加 tab 切换：[ file \| agents ]；file 为原有文件浏览器，agents 读取 .claude/agents/ 中的 agent 定义并以列表展示 | 用户需求 | 中 | ✅ 已完成 |
| F2 | agents 列表点击后自动 @mention 插入到终端输入（与 F1 的 agents tab 联动） | 用户需求 | 中 | ✅ 已完成 |
| F3 | **Board**：一屏看全「谁在干什么 / 等我拍板 / 卡住」，数据全部派生（Slot × cc_sessions × 任务 × 产出）。见 `docs/2026-11-25-concord-borrow.md` §3.1 | 董事长（Concord 借鉴） | 高 | 🔴 |
| F4 | **决策记录** `.onecode/decisions.jsonl`（追加式，必须有 reason 或 evidence）+ 协议注入 | 董事长（Concord 借鉴） | 中 | 🔴 |
| F5 | **结构化交接卡** `.onecode/handoffs/<id>.json` + Board「交接」动作 | 董事长（Concord 借鉴） | 中 | 🔴 |
| F6 | **冲突防护**：短期 Board 高亮同路径；长期 per-slot worktree / 真锁（对齐 spec §5.1，需 @architect） | 董事长（Concord 借鉴） | 中 | 🔴 |
| F7 | **目标形态对齐 MyClaw 3.0**：团队办公室视图（P0）→ 共享记忆 + Agent 间委派（P1）→ 渠道 Telegram/飞书（P2）。F3 是 P0 的第一片。见 `docs/2026-11-25-myclaw-target-teardown.md` | 董事长（目标产品） | 高 | 🔴 |
| F8 | **审批卡**：`.onecode/approvals/<id>.json` 一等持久对象，绑 deliverable；通过 → 执行 → 自动写证据。Board = 审批队列 + 证据台。**修正（2026-11-26）**：① 卡片给 2–3 个选项，手机可点；② **批准后由服务端重放原始调用，模型不能重打参数**；③ 文案写明「审批不是回滚按钮」。见 `docs/2026-11-25-nav8-teardown.md` §4、`2026-11-26-synapse-digital-team-runtime.md` §4.1、`2026-11-26-memoh-agent-own-computer.md` §3.3 | 董事长（Nav8/Synapse/Memoh 借鉴） | 高 | 🔴 |
| F9 | **手机控制面**：Telegram/飞书做审批 + 晨报 + 发起任务（不传完整内容，只传任务 id 与摘要） | 董事长（Nav8 借鉴） | 中 | 🔴 |
| F10 | **任务 → 可重跑应用**：完成的任务一键生成输入表单 + 运行历史 + 证据链接，可分享 | 董事长（Nav8 借鉴） | 中 | 🔴 |
| F11 | **额度/成本面板**：把 `ledger.rs` 的账本做成「谁在花钱、还剩多少、该切到哪」的同一处；多账号切换。见 `docs/2026-11-25-omarchy-teardown.md` §6 | 董事长（Omarchy 借鉴） | 中 | 🔴 |
| F12 | **编译式执行 spike**（研究态）：把重复工作流编译成确定性脚本，执行期零模型调用；量「调用次数 / 耗时 / 结果一致性」。对齐 Nav8 NAP 思路 | 董事长（Nav8 借鉴） | 低 | 🔴 |
| F13 | **外部技能加载 + 可解释**：兼容 Agent Skills 规范（name/description/scripts/references），支持 `npx skills add` 或 vendored 目录；加载时显示「来源仓库 / 许可 / 会执行哪些脚本 / 本次加载了哪几个」。见 `docs/2026-11-26-anthropic-skills-repo-study.md` §七 C | 董事长（技能标准） | 高 | 🔴 |
| F14 | **技能包合规体检与分发**：348 个 SKILL.md 矫正（`when_to_use`→并进 description、name 去空格/大写、anatomy description 1181→≤1024、3 个超长 body 拆分），再评估公开分发入口 | 董事长（@head-of-skills） | 高 | 🔴 |
| F15 | **ACP 接入 spike**：Slot 增一条 ACP（JSON-RPC/stdio）通道，先接一个非 Claude Code 的 agent 验证；PTY 路径不动。见 `docs/2026-11-26-openhands-agent-canvas.md` §4/§8 | 董事长（OpenHands 借鉴） | 高 | 🔴 |
| F16 | **审批卡选项化 + 未读守卫**：卡片给 2–3 个选项（手机可点），不是一段描述；agent 在有待读协作消息时先读再发。见 `docs/2026-11-26-commonly-multiplayer-pods.md` §3 | 董事长（Commonly 借鉴） | 高 | 🔴 |
| F17 | **事件触发**：`.onecode/triggers/*.json`，定时 / webhook → 任务；与 F9 手机控制面共用一条投递路径。见 `docs/2026-11-26-openhands-agent-canvas.md` §6 | 董事长（OpenHands 借鉴） | 中 | 🔴 |
| F18 | **记忆 git 化 + 分层**：`.onecode/memory/` 做独立 git 仓库；根层 3–5 个常驻文件，子目录各带 `MEMORY.md` 按需加载；`[[link]]` 当索引。见 `docs/2026-11-26-letta-memory-architecture.md` §5/§7 | 董事长（Letta 借鉴） | 高 | 🔴 |
| F19 | **记忆整理 = 提案 diff + 审批卡**：整理任务只产出 diff 不直接写，通过后再 commit。这是与 Letta「做梦自动改」的分岔点 | 董事长（Letta 借鉴） | 高 | 🔴 |
| F20 | **执行边界契约**：控制面不执行代码；worker 只回报 diff / 日志 / 产物；每任务一个 git worktree（与 F6 合并口径）。需 @architect 定接口。见 `docs/2026-11-26-wemux-organization-os.md` §3 | 董事长（Wemux 借鉴） | 高 | 🔴 |
| F21 | **凭据接管**：agent 撞到登录墙/验证码时，人接管画面自己输入密码/passkey，凭据不进 agent 上下文；会话留在工作区后续可用。见 `docs/2026-11-26-memoh-agent-own-computer.md` §3.4 | 董事长（Memoh 借鉴） | 中 | 🔴 |
| F22 | **无损归档链 + 相对窗口压缩阈值**：旧轮次折进 archive chains、live tail 继续长、压缩不改写历史；自动阈值按模型 context_window 取 50%/75%→40%；工具调用与其结果不被拆开。见 `docs/2026-11-26-synapse-digital-team-runtime.md` §4.6、Memoh §3.5 | 董事长（Synapse/Memoh 借鉴） | 中 | 🔴 |
| F23 | **最小单位之争：Slot → Conversation**（架构议题，非功能）：Synapse 以「对话」为运行时边界（参与者/可见性/唤醒/记忆交接都挂在它上面），我们以 PTY 进程为边界。需 @architect 判断是否升级抽象 | 董事长（Synapse 借鉴） | 高 | 🔴 |
| F24 | **原则层（Emissaries）**：在角色/人格之上加一层项目不可覆盖的行为原则——私下可反对、公开须背书且可追溯、被认真问到时不说自己是人、访问权不等于授权。见 `docs/2026-11-26-istota-personal-os.md` §4.4 | 董事长（Istota 借鉴） | 中 | 🔴 |
| F25 | **任务生命周期**：`.onecode/tasks` 增加 状态/重试/确认/取消/流式事件/用量 五态，并分前台（对话）与后台（定时）两个 worker 池，避免定时任务占死对话 | 董事长（Istota 借鉴） | 高 | 🔴 |

## Bug

| # | 描述 | 复现条件 | 严重度 | 状态 |
|---|------|----------|--------|------|
| B1 | 文件查看时等待一会就会自动退出 | 打开文件查看，闲置等待一段时间后窗口自动关闭 | 高 | ✅ 已完成 |

## 技术债

| # | 描述 | 影响 | 状态 |
|---|------|------|------|
| — | — | — | 🔴 |
