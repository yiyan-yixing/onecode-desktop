# Omarchy 拆解：把「判断」做成操作系统

> 日期：2026-11-25 ｜ 来源：omarchy.org 官网 / Doctrine / AI Manual / 4.5 发布说明 / GitHub `omacom/omarchy` 仓库结构 + 二手报道交叉核对。
> 证据等级：**[官网]** 一手文案 ｜ **[仓库]** 我看过的目录与文件 ｜ **[推断]** 我的判断

---

## 0. 一句话

**Omarchy 不是一个新的 Linux 发行版，而是一套「替你做决定」的 Arch 装配 + 一个把 agent 当一等公民的桌面 shell。**

- 自我描述：**Beautiful, fun & agentic Linux** / **The malleable OS for the age of agents.**
- DHH 的话：「当你能 vibe code 任何应用时，你也应该能 vibe code 你的操作系统。」
- 「Oma」= omakase（厨师发办）：**我们替你选工具、调细节，你直接开工；但这是你的电脑，你可以改掉一切。**

---

## 1. 事实卡

| 项 | 事实 |
|---|---|
| 作者 | DHH（Ruby on Rails 作者、37signals 联合创始人） |
| 首次发布 | 2025-06-26，最初只是「装完 Arch 后跑一遍的配置脚本」 |
| 底座 | Arch Linux + Hyprland（Wayland 平铺）+ Quickshell（QML 桌面 shell） |
| 当前版本 | **4.5 "Quattro RS"**（2026-11-04）：740+ PR、180+ 贡献者、12 周 |
| 许可 | Omarchy 本体 MIT；上游 Asahi 相关部分 2026-11-07 改为 GPLv2+ |
| 规模 | GitHub **4.76 万星**、首年 **141.5 万次 ISO 下载** |
| 组织 | Omacom 基金会（2026-08 成立），官网称 **$2,395 万认捐**，4 名全职（内核 / shell / 设计 / 社区） |
| 平台 | x86_64 / ARM（DGX Spark、RTX Spark）/ **Apple Silicon Mac（M1–M3 原生，M4–M6 在做）** |
| 装机 | 4.5 改为解预构建 root 镜像；官方称最快 **7 秒**（AMD 笔记本实测），多数机器 < 2 分钟 |

---

## 2. 它由什么组成（仓库结构）

```
config/        Hyprland / 状态栏 / 终端 / 编辑器 默认配置
shell/         Quickshell 写的桌面 shell（栏、面板、锁屏、OSD 全是插件）
install/       安装器
migrations/    升级迁移脚本
themes/        主题（一套主题同时改终端、状态栏、通知、壁纸）
agents/        给 agent 的技能
AGENTS.md / CLAUDE.md
test/ oligarchy-tests/
plans/
```

**秘密不在技术**：它把「一个开发者电脑该长什么样」的几百个决定，做成了可直接执行的文件。

### 自带的 7 个 agent 技能（`default/agents/skills/`）
```
omarchy                 总入口
omarchy-diagnose-crash  崩溃了，把 core dump 交给 agent 诊断
omarchy-make-plugin     描述一个插件，agent 写
omarchy-make-theme      描述一个主题，agent 做
omarchy-make-app        用 C++/Qt 写小应用
omarchy-make-game
omarchy-contribute      帮 agent 给 Omarchy 提 PR
```

### Agent 集成（4.5）
- 首启选默认 agent；`Super + ~` 呼出 Quake 式控制台；`Super+Shift+Ctrl+A` 直接开 default agent。
- **agents 面板聚合 23 家 provider 的额度**（Claude / Codex / Grok / Cursor / Copilot / OpenRouter / Ollama…），每个 5 小时与每周限额一个仪表，临近上限可通知或自动切号。
- **多账号**：同一 provider 可存多个订阅（个人/工作），切换后 `claude --continue` 仍可续；`omarchy agent account copy` 走 SSH 把登录态复制到另一台机器。
- **崩溃自诊断**：监听 systemd-coredump，点击通知即把 core dump + `diagnose-crash` 技能交给默认 agent。
- `omarchy agent prompt "..."` 直接把任务丢给 agent，**默认跑在「不打断」模式**。

---

## 3. Omarchy Doctrine（十条，官网原文摘要）

1. **Unite the nerds** — 把散在各处的能人聚到一个目标：让 Linux 赢得桌面。
2. **Hold the line** — 只认作品，不认身份；反对过度行为准则政治。
3. **Have some fun** — 严肃的人要有严肃的乐趣，彩蛋、小游戏、搞怪歌。
4. **Beauty is truth** — 好的工具因为「对」而美；圆角、留白、配色都要调准。
5. **Heritage is duty** — 尊重计算机史（vi、von Neumann 主题）。
6. **Command is service** — 不是民主，是「仁慈的独裁」；听所有人，但由一人拍板，错了就回退。
7. **Welcome the agents** — agent 出现在代码、issue、PR、基础设施里。
8. **Perfect the computer** — 追求「无需理由的卓越」。
9. **Own the machine** — 无收费站、无守门人，代码归你。
10. **You're somebody now** — 谁都能来改点什么。

> 与「一人公司」的治理同构：**意见可以广，拍板必须唯一**。这是产品速度的来源，也是继任风险的来源。

---

## 4. 它做对的四件事

1. **纯文本 = agent 可操作。** 配置是文本、主题是文本、技能是 Markdown，仓库里有 `AGENTS.md`，有 `migrations/` 和测试。所以 agent 能读、能改、能跑测试、能提 PR。不是「给 OS 加聊天框」，而是**OS 本身成了 agent 的工作对象**。
2. **omakase 是产品，不是风格。** 用户买的不是功能列表，是「有人替我把这些破事决定好了」。**默认值的质量就是产品力。**
3. **发版即营销。** 7 秒装机、浏览器试玩、Mac 双击安装、换主题整站跟着变、50 种语言、插件市场数千个——每一步都能拍 30 秒。
4. **新的开源活法。** 非营利基金会 + 企业赞助（1Password、37signals、Beelink 每年 10 万美元）+ AI 公司以 token 形式赞助（Anthropic/OpenAI/Meta）+ 4 个全职。

---

## 5. 三个真实风险

1. **插件在 shell 进程里未沙箱运行。** Quattro 把桌面（栏、面板、锁屏、OSD）重写成单进程 Quickshell；插件以用户身份加载，**无权限弹窗**。官方 `verify-plugin` 技能写明「审查是唯一的门」，而市场装的是**可变的上游 HEAD**，不是审过的提交。社区已有 `omarchy-plugin-guard`、`omarchy-plugin-gate`；踩坑清单包括 TOCTOU、读 `~/.ssh`、`curl|bash`、PATH 劫持。
2. **默认「不打断」模式。** 与我们「审批卡」完全相反：它拿安全换流畅，我们拿流程换可审计。没有对错，但要清楚在选什么。
3. **治理与许可的政治风险。** Asahi Linux 在 4.5 发布三天后（2026-11-07）从 MIT 改为 GPLv2+，理由是有人拿其代码「替换并商业化 Linux on Apple Silicon」，并提到「用 LLM 改写掩盖来源」。DHH 回应「不影响，内核本来就是 GPL」。Omarchy 的 Mac 支持依赖 Asahi 的 fork（Aurora）。**人格驱动的项目，路线会随人走。**

---

## 6. 对我们的启发

### 四家收敛图
| | 底座 | 「办公室」在哪 | 信任怎么建立 |
|---|---|---|---|
| MyClaw | 云 VM | 云端团队办公室 | 平台代管 + 动作点授权 |
| Nav8 | 浏览器 | 浏览器即办公室 | 复用真实会话 + 审批卡 |
| **Omarchy** | **操作系统** | **OS 即办公室** | **可读可改的文本 + agent 自诊断** |
| OneCode | 桌面 + 文件 + PTY | 工位 + 证据台 | 审批 + 可重跑的证明 |

结论：**agent 是一等公民，不是插件**——这条不用再讨论。

### 可借
1. **`.onecode/` 全文本化，并让 agent 能安全地改我们自己的配置。** 它敢说 malleable，是因为有 `migrations/` + 测试 + 回滚。我们已有 `.onecode/{tasks,deliverables,memory}`，缺迁移与校验。
2. **额度面板搬进 Board。** 23 家 provider 限额仪表 + 自动切号；我们的 `ledger.rs` 已有账本，应做成「谁在花钱、还剩多少、该切到哪」的同一个位置（backlog F11）。
3. **技能要能改产品本身。** 它的 7 个技能全在「让 agent 改 Omarchy」；我们的技能都在「让 agent 干活」，缺 `onecode-make-plugin` 这类自我扩展。
4. **onboarding 是转化率。** 7 秒装机 / 浏览器试玩，是我们要补的「下载→能跑」时间。
5. **反面清单**：不做默认自动批准；不做「agent 审过 = 安全」；不拿滚动发行版当常驻服务器。

### 和硬件的关系
若买 MS-S1 MAX（Strix Halo）当 7×24 办公室服务器：**Omarchy 适合当它的桌面，不适合当常驻底座**（Arch 滚动 + 单进程 shell，一次插件更新可能起不来）。常驻建议 Debian/Ubuntu LTS；Omarchy 留给「人坐在前面干活」的那台。

---

## 7. 一句话结论

Omarchy 是「**把判断做成产品**」的最佳样本，也是「agent 原生 OS」目前最完整的实现；它赢在默认值与传播，输在安全边界与治理稳定性。**抄它的「文本可改 + 额度可见 + 自我扩展」，不抄它的「默认自动批准」。**
