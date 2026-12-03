# Wemux 拆解：「AI 原生组织 OS」——和我们撞得最狠的一家

> 日期：2026-11-26 ｜ 数据：GitHub API + README + wemux.ai 首页
> 结论一句话：**它把「一人公司 OS」这个词直接当产品名，而且用「控制面永不执行代码」解决了我们正在纠结的执行边界。**

## 一、事实卡

| 项 | 值 |
|---|---|
| 仓 | `wemux-ai/wemux`，**2026-08-25 建**（三个月） |
| 规模 | **187 stars / 47 forks / 25 未关 issue** —— 早期 |
| 许可 | **Apache-2.0**（社区版）；`wemux` 商标与域名不在开源授权内 |
| 语言/栈 | TypeScript：React + Vite + TanStack Start（web）、Hono（控制面）、Postgres（Drizzle）+ S3/R2、pnpm monorepo |
| 客户端 | **Electron 桌面 + React Native（Android/iOS）** |
| 状态 | **Alpha**，官网自述「快速迭代，UI 与能力会持续变」 |
| 商业 | 托管服务 + 模型网关 + 云节点池 + 计费（这些**不在**本仓） |

## 二、它是什么

> **The AI-Native Organization OS** — 一个系统里，团队与 agent 一起干活：项目、任务、会话、文档共享在同一处。

五个数据层：**Workspaces / Projects / Tasks / Sessions / Docs / Drive / Agents / Workers / Organization**。
换句话说，它把「公司」直接做成了数据模型——不是"给 agent 一个聊天框"，是"给组织一张表"。

## 三、最关键的设计：Worker-first

```
web console → server(控制面 Hono) → worker(daemon)
                                     ├─ repo prepare
                                     ├─ worktree（每个任务一个独立 git worktree）
                                     ├─ agent runtime（OpenCode / Claude Code / Codex，用你的凭据）
                                     └─ git delivery
```

四条硬规则：
1. **控制面永不执行你的代码**——它只调度。
2. **代码不出你的机器**——worker 只回报 **diff / 日志 / 产物**。
3. **每个任务一个隔离 worktree/分支**，先审 diff 再合并。
4. **模型 key 留在 worker**，控制面不碰。

这四条几乎就是我们该写下来的执行契约。

## 四、其它可借的五个点

| 机制 | 做法 | 价值 |
|---|---|---|
| **多节点 mesh** | 多个 worker 用 easytier 组网，**按能力路由** | 一台机器不够时不用改架构 |
| **通道即入口** | 飞书 / 钉钉 / 企业微信 / 微信 / WhatsApp / Slack 收任务 | 大陆可达性，正是我们缺的 |
| **一键配对** | 控制台生成 `curl … \| bash -s -- --pairing-code …`，安装+配对+注册+启动一条命令 | worker 接入体验的标杆 |
| **开源/商业边界** | 商业能力在代码里是 **no-op 空实现**——"never a gate, never a paywall" | 比"功能阉割"体面，也比"双仓库"简单 |
| **遥测白名单** | 只报版本/OS/5 个累计计数，schema 公开可审计，`WEMUX_USAGE_REPORTING_DISABLED=1` 一键关 | 「可复核」的好样板 |

## 五、风险

1. **三个月、Alpha、187 星**——现在看的是设计意图，不是成熟度。
2. 控制面 + worker + 网格 + 桌面 + 移动，**运维面很宽**，小团队容易顾此失彼。
3. **运行时许可**：平台 Apache-2.0，但它编排的 Claude Code / Codex 是专有工具（README 里自己写明了）。
4. 与 Commonly 同样的问题：**功能面太宽**（聊天/看板/文档/网盘/通道/移动端），每一项都不深。

## 六、对我们的启发

**1. 我们的 F6「冲突防护」它已经做成默认**
> 每个任务一个 git worktree —— 不是"高亮同路径"，是物理隔离。
这比我们原计划（先高亮、长期再 worktree）更直接，可以直接改口径。

**2. 「代码不出机器」是比「证据台」更早的一层**
我们一直在讲"证据"，它的表述是**"只回报 diff / 日志 / 产物"**——这就是证据的最小定义。两者的关系是：
```
worker 产 diff/日志/产物  →  控制面收下并落盘  →  Board 里可复核
（执行边界）                    （我们的证据台）
```
**先有执行边界，证据才有内容可证据。**

**3. 通道不该只做 Telegram/飞书**
它把飞书、钉钉、企微、微信、WhatsApp 全做了。我们在大陆，F9 的通道选型应该以**飞书 + 企微**为主，Telegram 为辅。

**4. 组织即数据模型**
Workspaces → Projects → Tasks → Sessions 这条层级，比我们现在的"Slot × 任务 × 产出"更完整，也更像客户脑子里已有的东西（他们用过 Jira / 飞书项目）。**命名要贴着客户认知走。**

**5. 开源/商业边界的做法**
「商业能力在开源版里是空实现，绝不设闸」——这条值得我们照抄。它让"社区版"诚实，也让"托管版"卖的是运维而不是阉割。

## 七、一句话

**它和我们的差别不是方向，是顺序：它先做组织与执行边界，我们先把证据做实。**
两家都会走到对方的位置——所以先把自己那条做深，别在功能清单上打平。

---

出处：`https://api.github.com/repos/wemux-ai/wemux`、README（架构/FAQ/遥测）、wemux.ai 首页。
