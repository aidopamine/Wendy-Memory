# Wendy Memory

> [!IMPORTANT]
> **From the founder.** Anthropic banned my Claude account with **$2,000 of prepaid balance still inside** — money I cannot get back. The ban made it hard for me to continue my work. I'm putting this on the public record. And one more promise on that same record: **the day the LongMemEval-V2 leaderboard updates with our submission, I will open-source everything — the full codebase, every line.**

**Wendy Memory · the long-term memory layer for LLMs and agents**

[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](LICENSE)
[![Results: measured](https://img.shields.io/badge/results-measured%2C%20blind--judged-brightgreen.svg)](RESULTS.md)
[![Benchmark data: Apache-2.0](https://img.shields.io/badge/benchmark%20data-Apache--2.0-green.svg)](benchmarks/longmemeval-v2/NOTICE)
[![Source: not open yet](https://img.shields.io/badge/source-not%20open%20yet-lightgrey.svg)](#license)

> **Wendy Memory is a long-term memory layer for LLMs and agents.** It remembers
> what happened between you and it — verbatim details, your rules, and the order
> of events — instead of public documents (RAG) or model behavior (fine-tuning).
> Three product lines: **Lite** (free), **Pro** (advanced), **Ultra** (flagship).
> This repo hosts the introduction, **measured scores per line** (test × platform × score),
> and public benchmark data with per-question results for audit.
> **Source code is not open at this time.**

---

## What it remembers

The two mainstream approaches both remember something other than *what happened between you and it*:

- **RAG retrieval** remembers *documents* — the world's public knowledge.
- **LoRA / fine-tuning** changes *behavior* — not your memory.
- **Wendy Memory** remembers **what happened between you and it**.

| | RAG retrieval | LoRA / fine-tuning | Wendy Memory |
|---|---|---|---|
| Time to deploy | weeks | weeks | **same day** |
| Daily upkeep | people: indexing, cleaning, tuning | people: data, training, evals | **none** |
| Add a document | re-chunk, re-ingest, re-index | another training run | **write it in, effective immediately** |
| Switch to a new model | re-adapt the retrieval pipeline | retrain everything | **memory stays, only the brain changes** |
| Edit or delete one item | edit the store, then rebuild | retrain — and precise deletion is hard | **edit directly, delete directly** |
| What it remembers | documents (public knowledge) | habits (model behavior) | **what happened between you and it** |
| Delivered as | a project | a production line | **a product** |
| Where the data lives | usually the cloud | training data leaves the machine | **local, works offline** |

## Five ways it's more human

1. **Details, not summaries** — the original words, numbers, dates and parameters are stored verbatim, not summaries that have been compressed over and over.
2. **Your rules, not general knowledge** — instructions like "no tables, conclusion first" don't live in the question; they live in the background. We bring them along every turn.
3. **Order, not just similarity** — "what happened on day three", "which change came first" — similarity search can never answer these.
4. **No wasted attention** — each turn hands the model only the small slice that actually matters, not the entire history.
5. **Sharper with use** — it doesn't get thinner as you chat. The longer you use it, the better it knows who you are.

## Three product lines

| Line | Edition | Positioning |
|---|---|---|
| **Wendy Lite** | Base · free | usable the same day, data stays local |
| **Wendy Pro** | Advanced · inherits everything in Lite | higher recall and scores on long histories and large corpora |
| **Wendy Ultra** | Flagship · inherits everything in Pro | the highest recall and scores |

**Each higher line fully inherits the lower one.** Scores are listed per line; for the same test we publish the highest measured score across versions.

## Scores

Platforms, criteria and dates for every test: [RESULTS.md](RESULTS.md).

### Wendy Lite (measured 2026-10 / 11)

| Test | Scale | Wendy Lite | Control |
|---|---|---|---|
| Everyday Q&A | 241 questions × 2 runs | **189 / 185** | RAG+memory layer 160 / 162 (p<0.01) |
| Remembering the rules | 78 questions × 2 runs | **49 / 48 (62.8%)** | RAG+memory layer 5 / 5 (6.4%), ~10× |
| Keeping the rules | 78 questions × 2 runs | **50 / 48** | RAG+memory layer 27 / 32 (p<0.001) |
| Very long conversations | 360 turns | **290/360 = 80.6%** | RAG 74.4%; full-history carry 80.0% (Wendy uses 1/16 the context) |
| Image memory | 8 images with text | **7/8** | text-only control 0/8 |
| Timeline | 61 questions | **82%** | RAG+memory layer cannot answer |
| Book library chapter hit | 60 questions | **98%** | acceptance bar 60% |

![Wendy Lite vs RAG + memory layer](assets/scoreboard-chart.svg)

### Wendy Pro (measured 2026-11 / 12, inherits everything in Lite)

| Test | Scale | Wendy Pro | Notes |
|---|---|---|---|
| LongMemEval (original 500-question set) | 150-question round · dual blind judging | **86.7%** (130/150) | 84.4% on the full 500; **+4 pp** vs Wendy Lite on identical questions |
| LoCoMo-Refined (public benchmark) | 10 long conversations · 1,382 questions | **91.82%** (1269/1382) | single-hop 95.26 / temporal 91.97 / open 88.24 / multi-hop 79.81 |
| Agent Memory Leaderboard format · local rehearsal (not an official entry) | LoCoMo 1,540 questions · one-shot answering | **81.49%** (1255/1540) | 78.77% without the competition memory layout; on LoCoMo-Refined 1,382 with a stand-in answering model: 80.68% (91.82% with Qwen4-Max, row above). Lower than our headline scores because the competition answers once with no re-checking and its real answering model is undisclosed — details in RESULTS |
| LongMemEval-V2 official submission | small tier · 451 questions | **LAFS 67.68** | gain **+11.92** = **rank 1** among published entries at submission time (top then +2.82); judged by official gpt-5.2; not yet published by the organizers |
| BEAM 100K tier (self-built) | 20 conversations · 400 questions | **53.39** | highest score in the same fair run; rubric blind judging |

### Wendy Ultra (measured 2026-12-02, inherits everything in Pro)

| Test | Scale | Wendy Ultra | Notes |
|---|---|---|---|
| LongMemEval (original 500-question set) | full 500 · dual blind judging | **91.0%** (455/500) | answer-time thinking; blind judge A 90.8%; Wendy Pro 84.4% on the same set |

### Three things worth knowing

- **Blind judging** — the judge sees the question, the reference answer and the source text, and scores by meaning without knowing which system answered. Differences are tested with paired tests; p<0.05 to count as real.
- **1/16 the context** — on very long conversations Wendy matches full-history carry (80.6% vs 80.0%) while averaging **1,935 chars** per turn against **30,572**.
- **Open data** — the LongMemEval-V2 questions, haystacks and all 902 per-question rows are in [`benchmarks/longmemeval-v2/`](benchmarks/longmemeval-v2/). Audit every question.

## Head-to-head vs published submissions (LongMemEval-V2 official leaderboard · small tier)

The leaderboard metric is **LAFS gain** — the accuracy × latency frontier, computed with the official `compute_lafs.py`. The table below is a live snapshot of the official leaderboard fetched on 2026-12-13. Wendy was submitted on 2026-12-14 and has not yet been published by the organizers.

| System | LAFS gain | Operating points (accuracy @ latency) |
|---|---|---|
| **Wendy Memory (this submission)** | **+11.92** | 61.64% @ 0.21s / 66.08% @ 10.5s / 73.61% @ 18.0s |
| AgentRunbook-C v2 Online (top at the time) | +2.82 | 65.41% @ 26.1s / 72.73% @ 56.7s / 75.61% @ 130.5s |
| Perpetual Recall V3 | +1.10 | 53.22% @ 2.0s |
| OPS-Agentic-Memory-v1 | +0.32 | 81.37% @ 153.6s |

**Same-tier head-to-head — higher accuracy at lower latency:**

| Tier | Wendy | Rival | Result |
|---|---|---|---|
| Fast | 61.64% @ 0.21s | Perpetual Recall V3: 53.22% @ 2.0s | **+8.4 pp, 9.3× faster** |
| Mid | 66.08% @ 10.5s | AgentRunbook-C v2 Online: 65.41% @ 26.1s | **+0.7 pp, 2.5× faster** |
| High | 73.61% @ 18.0s | AgentRunbook-C v2 Online: 72.73% @ 56.7s | **+0.9 pp, 3.1× faster** |

![LongMemEval-V2 comparison](assets/lme-v2-comparison.svg)

Reference baselines (RAG / AgentRunbook-R / AgentRunbook-C / Codex) are not ranked entries. Snapshot and provenance: [leaderboard_snapshot_20261213.md](benchmarks/longmemeval-v2/leaderboard_snapshot_20261213.md).

## Test platforms (summary)

- **Lite test battery (2026-10)** — three systems, one local model, one question set, ~2,000 chars of context each; every test run twice; blind judging + paired tests. Questions come from one real user's chats and project records (anonymized); the control systems were built following common practice.
- **LongMemEval original 500 (2026-12-02)** — Wendy Lite, Wendy Pro and Wendy Ultra (per-line scopes in RESULTS.md); the official yes/no judging prompt; two independent blind judging passes (A/B).
- **LoCoMo (2026-12)** — public set: 10 long conversations, 1,382 questions; Qwen4-Max answers and judges with the official ACCURACY_PROMPT.
- **LongMemEval-V2 official submission (2026-12-14)** — small tier; LAFS computed with the official `compute_lafs.py`; three speed tiers (fast / balanced / accurate); answering model Qwen3.5-9B, judge gpt-5.2 (the officially required judge; 468 judging calls, zero failures).
- **Agent Memory Leaderboard rehearsals (2026-12-04/05, 12-22)** — local runs under the competition's one-shot format (memory returned once, one answer, no re-checking the source); Qwen4-Max answers and judges; the 12-22 run copies the competition reference system's memory format verbatim and uses its official answering prompt and judging method. Not an official entry.
- **BEAM (2026-12-18)** — self-built 100K tier: 20 conversations, 400 questions; identical corpus learned live by each system, identical retrieval service, identical answering model, identical rubric, blind judging.

## Three memory types · six deployment forms

| Lead | What it remembers | Application | Who needs it |
|---|---|---|---|
| People-led · conversational memory | your preferences, your words, your context | **Private assistant** — lives on your phone, data stays local, works offline | individuals · families · executives · lawyers · doctors |
| Project-led · project memory | goals, decision chains, why calls were made, who owns what | **Flat enterprise management** — every level reads the same project context | enterprises · teams · long-cycle engineering |
| Event-led · engineering-event memory | which device, when, what symptom, what fix | **Direct production integration** — event → ticket → action → archive in one line | industrial · ops · manufacturing · energy |

Six deployment forms: private endpoint · family memory hub · cloud-private platform (the keys stay with you; the drive only ever sees ciphertext) · enterprise project memory · industrial event memory · a hybrid of all three (one core, permission tiers, no crossing).

## Intellectual property

As of 2026-12-25: **15** Chinese invention patent applications filed, **13** accepted (receipts issued).
Counts only; patent titles and application numbers are not public.

## Our bet

The way you teach an agent your preferences today is skills: packaged instruction files you write, maintain and load. It's a workaround for one simple problem — the agent forgets.

That won't last. When your assistant actually remembers what you told it — your rules, your preferences, how you like things done — packaging those instructions into files stops making sense. You say it once. It stays.

That's where we're headed: **skill files fade away, because Wendy remembers everything you've told it.** The rule tests above are the first sign — 62.8% vs 6.4% on remembering your rules. We intend to finish the job.

## What's in this repo

```
README.md                              this file (introduction + per-line scoreboards)
RESULTS.md                             platform, criteria, numbers and dates for every test
LICENSE                                GPL-3.0 (docs and results in this repo)
LICENSING.md                           the three licence tracks for the day the source opens
RESEARCH_LICENSE.md                    free licence for research and space missions
CLA.md                                 contributor licence agreement (individual + entity)
CONTRIBUTING.md                        how to contribute
CONTRIBUTORS.md                        contributors who have signed the CLA
.github/PULL_REQUEST_TEMPLATE.md       pull-request checklist (CLA sign-off)
assets/scoreboard-chart.svg            Lite headline comparison chart
assets/lme-v2-comparison.svg           LongMemEval-V2 rival comparison (gain + latency-accuracy)
results/longmemeval-v2-summary.json    LongMemEval-V2 aggregate (451 questions × 2 arms)
results/longmemeval-v2-breakdown.json  per-domain / per-type / paired stats recomputed from the raw rows
benchmarks/longmemeval-v2/
  README.md                            method, criteria, scores
  NOTICE / LICENSE-APACHE-2.0          attribution and license for the official data
  data/questions.jsonl                 451 questions (official, unmodified)
  data/lme_v2_small.json               small-tier haystacks (official, unmodified)
  results/results.jsonl                902 raw per-question rows (451 questions × 2 arms)
  leaderboard_snapshot_20261213.md     official leaderboard snapshot at submission time (rank-1 evidence)
```

## License

- Docs and test results in this repo: **GPL-3.0** (see [LICENSE](LICENSE)).
- Benchmark data under `benchmarks/longmemeval-v2/data/`: **Apache-2.0**, © the LongMemEval-V2 authors; attribution and sources in [NOTICE](benchmarks/longmemeval-v2/NOTICE).
- **Source code is not open at this time** and is not published in this repo. The licence plan for the day it is released — AGPL-3.0 in public, a paid commercial licence, a free research-and-space licence — is in [LICENSING.md](LICENSING.md).
- Contributions: [CLA.md](CLA.md) · [CONTRIBUTING.md](CONTRIBUTING.md).

## Contact

Questions about methodology or reproduction? Open an issue: [GitHub Issues](https://github.com/aidopamine/Wendy-Memory/issues).
