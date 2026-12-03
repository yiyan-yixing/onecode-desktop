# Istota 拆解：和我们最像的一家，但它不是 agent 控制台

> 日期：2026-11-26 ｜ 数据：GitHub API + README 全文 + 官网/docs 链接
> 结论一句话：**它把「模块 + 记录 + 任务队列 + agent」做成了一个能装在自己服务器上的个人 OS——这几乎就是 `yycc/` 的产品化版本。**

## 一、事实卡

| 项 | 值 |
|---|---|
| 仓 | `istota-project/istota`，**2026-02-17 建** |
| 规模 | **14 stars / 0 fork / 0 未关 issue** —— 但 **6,917 commits** |
| 许可 | **EUPL-1.2**（欧版互惠许可，弱 copyleft） |
| 栈 | Python（FastAPI）+ SvelteKit；Docker Compose；SQLite；bubblewrap |
| 作者 | Stefan Kubicki（单人），CYNIUM 出品 |
| 状态 | **pre-1.0**，2026-11-22 仍在推 |
| 安装 | 专用 Debian 13 或 Apple Silicon Mac 里的 Linux VM（**25 GB**，需整机专用） |

**14 星却 6,917 次提交**：它不是没人用，是没人发现。**单人、密集、长期**的开发形态，跟我们自己很像。

## 二、它是什么

> 个人操作系统：聊天 + 持久记忆 + 后台任务 + 一组模块（订阅/简报/健康/位置/记账），agent 通过一套维护好的工具在这些模块间干活。

**结构上跟我们一模一样**：

| Istota | 我们 |
|---|---|
| 模块：Feeds / Health / Location / Money | 部门：content / eng / research / finance / home / learning |
| 记录：SQLite + Markdown + Beancount | 文件 + JSON + 台账 |
| agent 用模块工具干活 | agent 在目录里干活 |
| 调度器跑后台任务 | @night-shift / launchd |
| 记忆：Markdown + 时序知识图谱 + playbook | MEMORY.md + 单文件单事实 |

**它不是"agent 控制台"，是"个人资料系统 + 一个操作员"。** 这个定位差别，恰恰是我们该学的：那九家在比谁的 agent 更强，它在比**谁的系统更值得托付**。

## 三、一句话最该抄的

> **The record views and ordinary module operations work without a model call.**

**模块的增删改查不需要模型调用。** agent 是操作员，不是前置路由器。
对照我们：问"这个月花了多少"，不该先起一个 agent 会话，应该直接读账本。

## 四、五个机制

### 1. 持久任务队列（不是聊天回合）
请求先入 **SQLite 队列**再执行，随后跟着：**状态 / 重试 / 确认 / 取消 / 流式事件 / 用量记录**。
→ 一次任务有完整生命周期，可以重跑、可以审、可以算钱。

### 2. 前后台双 worker 池
> Separate foreground and background workers keep scheduled work from occupying every conversational worker.

定时任务不会把对话全占死。我们现在只有"Slot"，没有池。

### 3. 凭据代理（credential broker）
沙箱里的工具**只拿到占位符**，只在**被授权的目标**上才替换成真密钥；broker 与 reveal 默认强制开启。
配套：bubblewrap 文件隔离、**沙箱内无直连网络**（出站走带白名单的代理）、cgroups 限资源、**不给 Docker socket**。

### 4. Emissaries（代办原则层）
`emissaries.md` 是**站在人格之前、对所有用户生效、不能被单个用户覆盖**的原则：
- **私下可反对，公开须背书**：公开说出口的话必须是用户会认的，且可追溯到那个人；拿不准先问
- **对第三方的义务**：被认真问到时不说自己是人；不贬低不操纵；指令含糊时不做不可逆动作
- **访问权不等于授权**：能看私信、关系、财务，只用于用户利益，私事保持私密

原文一句话点透了分工：**"原则塑造判断；沙箱、凭据与确认要求，强制提示词管不住的边界。"**

### 5. 记忆与共享的作用域
记忆按 **用户 / 房间 / 组** 作用域；**共享房间里，个人记忆不进提示词**。
"共享一个房间"因此是一次**明确的受众选择**，不是权限事故。

## 五、风险

1. **14 星、pre-1.0、单人**：可以抄设计，别抄代码。
2. **EUPL-1.2 是互惠许可**：分发修改版要开源，比 MIT 严格（比 AGPL 温和）。
3. **安装重**：专用 Debian 或 25 GB Mac VM，要求整机专用——把"本地优先"的代价摆得很直白。
4. Python 栈，与我们的 Rust/TS 不重合。

## 六、对我们的启发

**1. 它验证了"模块 + 记录"这条底座**
我们一直在纠结 agent 体验，它把重心放在**记录本身值不值得信**。这正是"证据"的地基：**先有可读的记录，才谈得上可复核的完成。**

**2. 但它也没做出"证据"**
它的 usage records 是**运行遥测**（花了多少 token、跑了几次），不是"凭什么算完成"。
> 它记录「任务怎么跑的」，没记录「凭什么算完成」。
所以那一格仍然空着——只是现在有人站在门口。

**3. 三条可以直接落的**

| 机制 | 落到哪 |
|---|---|
| **Emissaries 原则层**（不可被项目覆盖） | **F24**（新增） |
| **任务生命周期**：状态/重试/确认/取消/流/用量 + 前后台双池 | **F25**（新增） |
| 记录操作不经过模型 | 产品原则：能查的直接查 |

**4. 一句话**
九家在比"谁的 agent 更强"，Istota 在比"**谁的系统更值得托付**"。
我们两样都要，但顺序应该是：**先把记录做可信，再让 agent 变强。**

---

出处：`https://api.github.com/repos/istota-project/istota`（14★ / 6,917 commits / EUPL-1.2）、README（安装、隔离、Emissaries、共享房间）、`istota.cynium.com/docs`、`docs/deployment/security.md`（README 引用）。
