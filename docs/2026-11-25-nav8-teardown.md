# Nav8 拆解：把浏览器做成 agent 的办公室

> 日期：2026-11-25 ｜ 方法：官网 SPA 无 SSR，从 `assets/index-*.js`（915KB）提取全部文案 + 交叉核对 `/compare` `/protocol` `/integrations` `/developers` `/faq` 页面。
> 证据等级：**[站点原文]** 官网/营销页 ｜ **[实测]** 我扒到的 bundle 内容 ｜ **[推断]** 我的判断

---

## 0. 一句话

**Nav8 = 一个跑在 Mac 上的 Chromium（CEF）浏览器，把「浏览器」本身做成 agent 的办公室。**
每个标签页是一个 agent 的工位，用的是你**已经登录的会话**，花的是你**已经付过的订阅**；任何花钱、发送、删除、授权都要你点一下。

主标语（比 MyClaw 更锋利）：

> **Everyone else sells you a worker. Nav8 is the workplace.**
> 别人卖你一个员工，Nav8 给你一间办公室。

立论依据（其官网引用）：arXiv 预印本 *The Delegation Divide*（2026-10）统计 18,796 个工作任务，只有 **2.5%** 能完全交出去、**35.2%** 可「共享着做」。行业在卖那 2.5%，Nav8 赌那 35%。

---

## 1. 六个组件

| 层 | 做法 | 关键细节 |
|---|---|---|
| **底座** | 自研 CEF 浏览器 | 官方理由：只有控制渲染引擎，才能做多窗格、共享标签、本地应用运行时、进程/内存级自动化。签名 + 公证 + Sparkle 自动更新 |
| **Agent** | 一个 workspace 一个 agent，一个 chat = 一个 agent | 每 agent 自选引擎：Anthropic / OpenAI / Google / Perplexity / xAI / 本地模型；代码走 Claude Code / Codex / OpenCode |
| **凭证** | 复用已登录的浏览器会话 | 用户自己登录，agent 不见密码；OAuth token 进 macOS Keychain；官方称「**没有 Nav8 服务器在链路里**」 |
| **审批** | 一张 approval card | 花钱/发送/删除/授权停住；卡片带金额、消费上限、收件人、批量条目；**Mac 与 iPhone 是同一张卡**；称「enforced in code」 |
| **持久化** | Skills → Apps | 跑过一次的流程右键存成 Skill；Skill 包一层 UI（输入框 / Run / 运行历史）发给同事装，即成 App。App = 磁盘上一个文件夹 + 数据库，**不部署、不托管** |
| **控制面** | iPhone + WhatsApp + Telegram + iMessage | 手机不是聊天窗，是遥控器：发起、看直播标签页、点审批，可跨多台 Mac |

### 两个技术主张

1. **NAP（Native Agent Protocol，专利申请中）**：浏览器给每个页面做结构化 PageMap（表单/按钮/链接/数据），agent 不看像素；整条工作流**一次模型调用编译成执行计划（NAPScript），执行期零模型调用**。宣称「80 步 180 秒、1 次模型调用」。NAP 承诺开放为规范，应用闭源。
2. **双向 MCP**：既是 MCP host（粘贴任意 MCP server，密钥进 Keychain），又是 MCP server（注册进 Claude Code，终端 agent 可驱动真实登录的浏览器，带 console / HAR / profiler / DOM 操作）。

### 定价与状态
- 免费 beta，**仅 Apple Silicon Mac**，分批放号；Windows/Linux「等有团队再交叉编译」；iPhone App 配套。
- Pro 未上线，现用户拿终身折扣；**模型费用走用户自己的 provider 账户**。
- 文案有一处自相矛盾：页脚写「Mac and Windows」，FAQ 与下载弹窗写「Apple Silicon only」。

---

## 2. 它做对的四件事

1. **把「复用用户真实环境」当架构原则，不是集成策略。**
   「API 有的用 API，没有的就开屏幕」——2011 年的内部系统、没 API 的供应商门户、有实卡的广告后台都能干活。这是对「只接厂商愿意暴露的接口」类产品（Zapier / Lovable）的结构性超越。

2. **把不可逆动作收成一个原子对象。**
   不是设置里一堆开关，而是「一张卡、一次点击、跨设备同一张卡」。财务场景卡片直接写 `Pay Northwind $4,280 · spend cap $5,000`。**权限被产品化了**，比 MyClaw 的「动作点问一次/始终允许」更可展示、更可审计。

3. **把一次性劳动变成可分发的资产。**
   个人跑两次的流程 → Skill → 带 UI 的 App → 同事每周装五次。**没有席位费，靠工具传播**。这是它绕开「按人头收费」的答案。

4. **把「诚实」做成营销资产。**
   `/compare`、`/vs/dia` 明写「Dia 那列是 mock-up，不是实录」「依据 diabrowser.com 2026-11-05 发布说明」「测试 2026-10-19，真实计时器，7:12 vs 32:46，6/6 vs 4.5/6，0 vs 2 次登录」。演示统一标「虚构公司/数据」。

---

## 3. 硬伤

- **浏览器是重资产**：CEF 全栈 + 签名公证 + 自动更新 + 多标签协作，这是浏览器公司的工程量。
- **「零额外 token」靠消费级订阅**：用 ChatGPT Plus / Claude Pro 会话跑自动化，多数厂商 ToS 禁止，属法律与封号风险，不是成本优势。
- **本地优先 = 合盖就停**：官方承认，并建议「抽屉里放台 Mac mini」。
- **审批卡是应用内策略，不是 OS 沙箱**：能直接写文件的进程照样绕过（与 talewell 的 taint gate 同源问题）。
- **NAP 只适用于可编译的流程**；2.7× 快是自测、样本小。

---

## 4. 对我们的启发

### 战略
一周内 MyClaw、Nav8 用几乎同一句话立论：「卖办公室，不卖员工」。**「工作场所」正在变成共识，不再是差异点。** 差异化必须挪到三家都没有的三件事：

- **证据**：产出挂可重跑的证明，不是「你看我开了几个标签页」
- **常驻**：x230 是真 7×24，他们只能建议你买台 Mac mini
- **可达 + 成本透明**：大陆可用 + ledger 账本，不是 Credits 黑箱

### 产品：四个可落地机制

| Nav8 机制 | 我们的对应物 | 动作 |
|---|---|---|
| **Approval card** | Board 只到「ready for review」 | 审批做成一等持久对象 `.onecode/approvals/<id>.json`，绑 deliverable；通过 → 执行 → 自动写证据。Board = 审批队列 + 证据台（backlog F8） |
| **手机是控制面** | 只有桌面 Board | Telegram/飞书做审批 + 晨报 + 发起任务（F9） |
| **Skill → App** | 有 task.json / deliverables，跑完就完 | 完成的任务可「再跑一次」→ 输入表单 + 运行历史 + 证据链接（F10） |
| **编译一次、执行零模型调用** | 引擎在打 prefix cache / MTP 的延迟账 | 研究 spike：重复工作流编译成确定性脚本，执行期不调模型。天然可复现、可哈希，与证据哲学同源（F12） |

### 工程原则（可贴墙）
> **不要把用户搬进你的环境，把 agent 搬进用户的环境。**

MyClaw 违反（云 VM），Nav8 遵守（浏览器），我们遵守（桌面 + PTY + 本地文件）。这条原则同时解释为什么「复用真实会话」强于「OAuth 联邦一切」：**能登录的地方就能干活，不必等厂商开 API**。

### 市场：两件便宜的 GTM
- **岗位落地页**：它有 9 个（sales/IT/finance/exec/product/analyst/ops/legal/marketing），每页一个具体任务 + 静默演示。我们有 10 个 agent 角色，素材用真实跑批录屏 + 产出物，比它的「虚构公司演示」更硬。
- **带协议的对比页**：测试日期、真实计时器、哪一列是 mock-up 写在页面上，并挂可下载的 transcript / diff。

---

## 5. 一句话结论

Nav8 证明了「**本地工作场所**」这条路成立，并把「审批」和「手机」做成了产品骨架；但它证明不了工作做完了——那是留给我们的位置。
