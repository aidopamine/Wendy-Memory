# Wendy Memory

**Wendy Memory · 为 LLM 与 Agent 打造的长期记忆层**

[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](LICENSE)
[![Results: measured](https://img.shields.io/badge/results-measured%2C%20blind--judged-brightgreen.svg)](RESULTS.md)
[![Benchmark data: Apache-2.0](https://img.shields.io/badge/benchmark%20data-Apache--2.0-green.svg)](benchmarks/longmemeval-v2/NOTICE)
[![Source: not open yet](https://img.shields.io/badge/source-not%20open%20yet-lightgrey.svg)](#许可)

> **Wendy Memory is a long-term memory layer for LLMs and agents.** It remembers
> what happened between you and it — verbatim details, your rules, and the order
> of events — instead of public documents (RAG) or model behavior (fine-tuning).
> Three product lines: **Lite** (free), **Pro** (advanced), **Ultra** (flagship). This repository hosts the introduction
> and **measured scores per line**, plus public benchmark data with per-question
> results for audit. **Source code is not open at this time.**

> 📌 本仓库包含**介绍、按产品线分的测试成绩单（什么测试 × 测试平台 × 什么成绩）、公开基准数据与逐题结果**。源代码暂未开源。

---

## 它记的是什么

现有两条主流路线，记的都不是「你和它之间发生过的事」：

- **RAG 检索**记的是「资料」—— 这个世界的公共知识。
- **LoRA / 微调**改的是「行为」—— 不是企业的记忆。
- **Wendy Memory** 记的是**你和它之间发生过的事**。

| | RAG 检索 | LoRA / 微调 | Wendy Memory |
|---|---|---|---|
| 上线周期 | 周级 | 周级 | **当天可用** |
| 日常维护 | 要人：索引、清洗、调参 | 要人：数据、训练、评测 | **不需要** |
| 新增一份资料 | 重切、灌库、重建索引 | 再训一轮 | **直接写入，立即生效** |
| 换一个新模型 | 检索管道重新适配 | 全部重训 | **记忆不动，只换大脑** |
| 改一条 / 删一条 | 改库，再重建 | 重训，且难精确删除 | **直接改，直接删** |
| 记的是谁的 | 资料（公共知识） | 习惯（模型行为） | **你和它之间发生过的事** |
| 交付形态 | 一个项目 | 一条产线 | **一个产品** |
| 数据在哪里 | 通常在云上 | 训练数据要出机器 | **本地，可离线** |

## 五条「更像人」

1. **记细节，不记摘要** —— 原话、数字、日期、参数，存的是原文，不是被压缩七次的摘要。
2. **记规矩，不记知识** —— 「别用表格、先给结论」这类话不在问题里，在背景里。我们每次都带到。
3. **记顺序，不只记相似** —— 「第几天发生了什么」「先改的还是后改的」—— 相似度永远答不出来。
4. **不浪费注意力** —— 每轮只把真正相关的极小一部分交给模型，不是把整个历史倒进去。
5. **越用越准** —— 不是越聊越薄。用得越久，它越知道你是谁。

## 三条产品线

| 线 | 配置 | 定位 |
|---|---|---|
| **Wendy Lite** | 基础版 · 免费 | 当天可用，数据留本地 |
| **Wendy Pro** | 高级版 · 继承 Lite 全部能力 | 长历史、大语料下更高的召回与成绩 |
| **Wendy Ultra** | 旗舰版 · 继承 Pro 全部能力 | 召回与成绩最高 |

**高级线完整继承低级线的全部能力。** 成绩按线归属；同一项测试取各版本实测的最高分。

## Wendy 的分数

每项的平台、口径、日期见 [RESULTS.md](RESULTS.md)。

### Wendy Lite（实测 2026-10 / 11）

| 测试 | 规模 | Wendy Lite | 对照 |
|---|---|---|---|
| 常规问答 | 241 题 × 2 遍 | **189 / 185** | RAG+记忆层 160 / 162（p<0.01） |
| 隐性约束 · 想起规矩 | 78 题 × 2 遍 | **49 / 48（62.8%）** | RAG+记忆层 5 / 5（6.4%），约 10 倍 |
| 隐性约束 · 守住规矩 | 78 题 × 2 遍 | **50 / 48** | RAG+记忆层 27 / 32（p<0.001） |
| 超长对话 | 360 轮 | **290/360 = 80.6%** | RAG 74.4%；全量历史携带 80.0%（Wendy 只用 1/16 上下文） |
| 图片记忆 | 8 张带字图 | **7/8** | 只发文字对照 0/8 |
| 时间轴 | 61 题 | **82%** | RAG+记忆层无法作答 |
| 书库章节命中 | 60 题 | **98%** | 验收线 60% |

![Wendy Lite vs RAG + memory layer](assets/scoreboard-chart.svg)

### Wendy Pro（实测 2026-11 / 12，继承 Lite 全部能力）

| 测试 | 规模 | Wendy Pro | 说明 |
|---|---|---|---|
| LongMemEval（原版 500 题集） | 150 题轮 · 双盲判 | **86.7%**（130/150） | 全 500 题 84.4%；同题对比关键词版 **+4 pp** |
| LoCoMo（公开基准） | 10 段长对话 · 1382 题 | **91.82%**（1269/1382） | 单跳 95.26 / 时间 91.97 / 开放 88.24 / 多跳 79.81 |
| LongMemEval-V2 官方提交 | small 档 · 451 题 | **LAFS 67.68** | 增益 **+11.92**＝提交时已公布条目**第 1**（当时榜首 +2.82）；官方 gpt-5.2 判分，官方尚未公布本提交 |
| LongMemEval-V2 回答策略消融 | 全 451 题 | **35.03%** | 同检索基线 29.27%，**+5.76 pp**；前提类 13.28% → 36.72% |
| BEAM 10 万字档（自建） | 20 段 · 400 题 | **53.39** | 同场公平对比最高分，rubric 盲判 |

### Wendy Ultra（实测 2026-12-02，继承 Pro 全部能力）

| 测试 | 规模 | Wendy Ultra | 说明 |
|---|---|---|---|
| LongMemEval（原版 500 题集） | 全 500 题 · 双盲判 | **91.0%**（455/500） | 答题时思考；盲判 A 90.8%，同题集向量版 84.4% |

### 三个要点

- **盲判**：裁判看问题、参考答案和出处原文按意思判对错，不知道是哪个系统答的；差距用成对检验，p<0.05 才算真有差别。
- **1/16 的上下文**：超长对话打平「带全部历史」的方案（80.6% vs 80.0%），平均每轮只用 **1,935 字**，对方 **30,572 字**。
- **公开基准数据全公开**：LongMemEval-V2 的题目、记忆库、902 行逐题结果都在 [`benchmarks/longmemeval-v2/`](benchmarks/longmemeval-v2/)，可逐题审计。

## 与已公布对手对比（LongMemEval-V2 官方榜 · small 档）

榜单指标＝**LAFS 增益**（准确率×延迟前沿，官方 compute_lafs.py）。下表为 2026-12-13 官网榜单实测快照；Wendy 于 2026-12-14 提交，官方尚未公布本提交。

| 系统 | LAFS 增益 | 运行点（准确率 @ 延迟） |
|---|---|---|
| **Wendy Memory（本提交）** | **+11.92** | 61.64% @ 0.21s ／ 66.08% @ 10.5s ／ 73.61% @ 18.0s |
| AgentRunbook-C v2 Online（当时榜首） | +2.82 | 65.41% @ 26.1s ／ 72.73% @ 56.7s ／ 75.61% @ 130.5s |
| Perpetual Recall V3 | +1.10 | 53.22% @ 2.0s |
| OPS-Agentic-Memory-v1 | +0.32 | 81.37% @ 153.6s |

**同档正面对比（准确率更高、延迟更低）：**

| 对比 | Wendy | 对手 | 结果 |
|---|---|---|---|
| 快档 | 61.64% @ 0.21s | Perpetual Recall V3：53.22% @ 2.0s | **+8.4 pp，快 9.3 倍** |
| 中档 | 66.08% @ 10.5s | AgentRunbook-C v2 Online：65.41% @ 26.1s | **+0.7 pp，快 2.5 倍** |
| 高档 | 73.61% @ 18.0s | AgentRunbook-C v2 Online：72.73% @ 56.7s | **+0.9 pp，快 3.1 倍** |

![LongMemEval-V2 comparison](assets/lme-v2-comparison.svg)

参考基线（RAG / AgentRunbook-R / AgentRunbook-C / Codex）不参与排名。快照与出处见 [leaderboard_snapshot_20261213.md](benchmarks/longmemeval-v2/leaderboard_snapshot_20261213.md)。

## 测试平台（概要）

- **Lite 电池（2026-10）**：三个系统用同一个本地模型、同一批题，上下文都约 2000 字；每项跑两遍；盲判＋成对检验。题目背景为单一用户的真实聊天与项目记录（脱敏），对照系统按常见做法自行实现。
- **LongMemEval 原版 500 题（2026-12-02）**：关键词（Lite）／关键词＋向量双路（Pro）／答题时思考（Ultra）三配置；官方 yes/no 判分提示，A/B 两次独立盲判。
- **LoCoMo（2026-12）**：公开题集 10 段 1382 题；44k 向量底栏＋挑句；Qwen4-Max 答题与判分，官方 ACCURACY_PROMPT 判法。
- **LongMemEval-V2 官方提交（2026-12-14）**：small 档，官方 compute_lafs.py 计算 LAFS；三档运行点 fast / balanced / accurate；reader Qwen3.5-9B、judge gpt-5.2（官方要求，468 次判分 0 失败）。
- **LongMemEval-V2 消融（2026-11-26）**：reader 为 Qwen3.5-9B（本地端点），judge 为本地 DeepSeek（温度 0），官方检查器计分；非官方榜单分。
- **BEAM（2026-12-18）**：自建 10 万字档 20 段 400 题；同语料各自 live 学习、同向量服务、同答题模型、同 rubric 盲判。

## 三种记忆 · 六种形态

| 主导 | 记什么 | 应用端 | 谁需要 |
|---|---|---|---|
| 人物主导 · 对话型记忆 | 你的偏好、你说过的话、你的上下文 | **私密助理**：就装在手机里，数据留本地，断网可用 | 个人 · 家庭 · 高管 · 律师 · 医生 |
| 项目主导 · 项目型记忆 | 目标、决策链、为什么这么定、谁负责 | **企业平面化管理**：上下层看同一份项目上下文 | 企业 · 团队 · 长周期工程 |
| 事件主导 · 工程事件型记忆 | 哪台设备、什么时候、什么现象、怎么处置 | **生产任务直接对接**：事件→工单→处置→归档一条线 | 工业 · 运维 · 制造 · 能源 |

六种部署形态：私密终端 · 家庭记忆中枢 · 云隐私平台（密钥在你手里，网盘只看到密文）· 企业项目型 · 工业工程事件型 · 三型混合部署（一套内核，权限分级，互不越界）。

## 知识产权

截至 2026-12-25：已提交中国发明专利申请 **15 件**，其中 **13 件**已获受理通知书。
（仅公开数量；专利名称与申请号不公开。）

## 仓库内容

```
README.md                              本文件（介绍＋三线成绩单）
RESULTS.md                             每项测试的平台、口径、数字、日期
LICENSE                                GPL-3.0（本仓库文档与结果）
assets/scoreboard-chart.svg            Lite 主成绩对比图
assets/lme-v2-comparison.svg           LongMemEval-V2 对手对比图（增益＋延迟-准确率）
results/longmemeval-v2-summary.json    LongMemEval-V2 汇总（451 题 × 2 臂）
results/longmemeval-v2-breakdown.json  从原始逐题行重算的分域/分题型/配对统计
benchmarks/longmemeval-v2/
  README.md                            方法、口径、成绩（英文）
  NOTICE / LICENSE-APACHE-2.0          官方基准数据署名与许可
  data/questions.jsonl                 451 题（官方原版，未改动）
  data/lme_v2_small.json               small 档记忆库（官方原版，未改动）
  results/results.jsonl                902 行逐题原始结果（451 题 × 2 臂）
  leaderboard_snapshot_20261213.md   提交时官方榜单快照（第 1 名依据）
```

## 许可

- 本仓库的文档与测试结果：**GPL-3.0**（见 [LICENSE](LICENSE)）。
- `benchmarks/longmemeval-v2/data/` 基准数据：**Apache-2.0**，© LongMemEval-V2 原作者，署名与来源见 [NOTICE](benchmarks/longmemeval-v2/NOTICE)。
- **源代码暂不开源**，不在本仓库发布。

## 联系

欢迎通过 [GitHub Issues](https://github.com/aidopamine/Wendy-Memory/issues) 交流测试口径与复现问题。
