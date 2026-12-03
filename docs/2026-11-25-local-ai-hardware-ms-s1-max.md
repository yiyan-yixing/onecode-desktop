# MS-S1 MAX（Strix Halo）评估：128GB 统一内存能买到什么

> 日期：2026-11-25 ｜ 对象：Minisforum MS-S1 MAX，AMD Ryzen AI Max+ 395
> 证据等级：**[实测]** 社区第三方实测（llama.cpp）｜ **[官网]** 厂商规格 ｜ **[推断]** 我的判断
> 关联：[[local-model-3-tier-config]]、`eng/onecode-desktop` 目标形态（本地办公室）

---

## 0. 一句话

**它不是「更快的大模型机器」，是「更便宜的大内存机器」。**
能装下 120B 级 MoE，但 dense 模型被 256 GB/s 带宽锁死在 5–7 tok/s。**买它 = 买容量，不是买速度。**

---

## 1. 规格

| 项 | 规格 |
|---|---|
| APU | Ryzen AI Max+ 395：16C/32T Zen5 + Radeon 8060S（40 CU RDNA3.5）+ 50 TOPS NPU，合计 126 TOPS |
| 内存 | 128GB LPDDR5X-8000，四通道统一内存（UMA），**带宽 256 GB/s（实测有效约 215 GB/s）** |
| 显存上限 | Windows 默认约 96GB 可作显存；Linux 新内核可推到 ~110GB（GTT） |
| 存储 | 2× M.2 PCIe 4.0 |
| 网络 | 2× 10GbE + Wi-Fi 7 |
| 扩展 | 全长 PCIe x16（电气 x4）、2× USB4 v2 80Gbps |
| 功耗 | 130W 持续 / 160W 峰值，内置 320W 电源 |
| 尺寸 | 222 × 206 × 77 mm，2.8 kg，可立可上 2U 机架 |
| 价格 | 64GB ≈ $2,599（促销）/ 128GB ≈ $2,900–3,900；P495（192GB）$7,399 |
| 生态位 | 厂商另有 Windows 11 Pro 预装版；无 ECC |

对比：M4 Max **546 GB/s**、M3 Ultra **819 GB/s**。Strix Halo 的带宽约为 M4 Max 的 47%。

---

## 2. 能跑什么、多快（社区实测，Q4 为主）

**算速公式：**
```
tok/s ≈ 215 GB/s ÷ 权重体积(GB)
MoE 只看激活参数，不看总参数
```

| 模型 | 类型 | 权重 | decode | 体感 |
|---|---|---|---|---|
| 8B dense | dense | ~4.7GB | 40–55 tok/s | 流畅 |
| Gemma 4 12B | dense | ~7GB | 25–30 | 流畅 |
| gpt-oss-20B | MoE 3.6B 激活 | ~12GB | ~72 | 很快 |
| Qwen3-30B-A3B | MoE 3B 激活 | ~18GB | 72–87 | 很快，甜点 |
| Qwen3-32B | dense | ~19GB | 12–16 | 可用但慢 |
| Qwen3.8-125B-A6B | MoE 6B 激活 | ~70GB | ~27 | 可用 |
| gpt-oss-120B | MoE 5.1B 激活 | ~60–65GB | 31–56（看构建） | 可用，它的存在理由 |
| Qwen3-235B-A22B | MoE 22B 激活 | 80–95GB（Q2/Q3） | ~17 | 勉强，量化太低 |
| 176B MoE | MoE | ~111GB | 24–28 | 仅 Linux 能装下 |
| **Llama 3.3 70B** | **dense** | ~40GB | **5–7** | **慢到难受** |

两条反直觉结论：

1. **同样 ~70GB：125B MoE 跑 27 tok/s，70B dense 只有 5 tok/s，差 5 倍。** MoE 每次只走 6B 激活参数，dense 每次把 40GB 全读一遍。**买这台机器，选型比硬件重要。**
2. **长上下文 prefill 是强项**：gpt-oss-120B 的 pp512 可到 727 tok/s（Vulkan），与 M4 Max 打平或略好。**但超过约 80K token 后，大 batch prefill 会打爆 amdgpu ring 直接崩**（社区已复现的「88,000 token 崩溃」）。

数据源：[visorcraft/strix-halo-llm-perf](https://github.com/visorcraft/strix-halo-llm-perf)、[Presenc 基准汇总](https://presenc.ai/research/amd-strix-halo-local-llm-benchmarks-2026)、[llamaperf M4 Max vs Strix Halo](https://llamaperf.com/compare/m4-max-128gb-vs-strix-halo-128gb)、[TopCPU Mac Studio 实测](https://www.topcpu.net/pl/news/mac-studio-m4-max-local-ai-decode-throughput-beats-gb10-and-strix-halo)。各家数字分歧大（同模型可差 40%），引用时必须带 backend 与构建号。

---

## 3. 和我们现有基线比

我们实测（M4 Max，MLX/omlx）：
- Qwen3.8-27B 4bit：**64K TTFT 5–6 分钟，decode 19–20 tok/s**
- Inkling 2 Mini：8K 44.7 / 64K 31.7 tok/s

对照：
- **dense 27B 这一档，它打不过 M4 Max**（约 12 vs 19–20 tok/s），因为带宽只有一半。
- **但它能装下 M4 Max 装不下的东西**：120B 级 MoE。M4 Max 128GB 也装得下，但更贵，且没有双万兆/机架/PCIe。
- **代价是换引擎栈**：我们 engine 是 MLX/omlx（Apple 专用）。上这台等于再养一条 ROCm/Vulkan + llama.cpp 的路——两套量化、两套 kernel、两套调优。这是真实工程税。

---

## 4. 三层的判断

1. **日常本地大模型 —— 不换。** 90% 负载是 27B 级 + 长上下文 agent 编排；这一档 M4 Max 更快、更省电、MLX 已踩平。
2. **7×24 办公室服务器 —— 非常对口。** Linux + 128GB + 双万兆 + 2U + 320W，正是 MyClaw 卖云 VM、Nav8 只能建议「抽屉里放台 Mac mini」的位置。它能同时跑多 Slot、MCP server、浏览器自动化，再挂一个 120B 做重活。
3. **产品叙事 —— 是弹药。** 它证明「本地办公室」不需要云，一台 ~$3k 的盒子就够。可直接进对比页。

---

## 5. 买不买

| 目的 | 结论 |
|---|---|
| 本地跑 120B 级 | **买 128GB 版**（每美元容量最高） |
| 替代 M4 Max 做日常推理 | **别买**（dense 全面更慢，还要多养一套引擎） |
| 7×24 常驻 agent 服务器 | **值得评估**，先验证三件事（见下） |
| 跑 671B / 训练 | **别买**（前者要 4 台集群，后者不是训练卡） |

采购前必须验证：
- **96GB 是 Windows 默认上限**，不是 128GB；要跑 110GB 级模型必须 Linux + 调 GTT。
- **>80K token prefill 会崩**，长上下文场景要压 batch。
- **没有 ECC**，统一内存要分给系统与显存，128GB 不是全给模型。
- **OS 选择**：桌面可用 Omarchy（Arch/Hyprland），**常驻建议 Debian/Ubuntu LTS**——滚动发行版不适合当 always-on 底座。
