# Test details and criteria (RESULTS)

This file expands the [README](README.md) scoreboards item by item: **which test, which platform, which score, when it was measured**. Scores belong to product lines (Lite / Pro / Ultra); each higher line fully inherits the lower one; for the same test we publish the highest measured score across versions.

## 0. How to read this

- **Wendy Lite** — the free base line.
- **Wendy Pro** — the advanced line; inherits everything in Lite.
- **Wendy Ultra** — the flagship line; inherits everything in Pro (measured 2026-12-02: 91.0% on the original LongMemEval 500).
- **RAG + memory layer** — the control system, built following common practice: 1,500 chars of retrieved source text plus a 400-char memory layer.
- **Full-history carry** — carries the entire chat history and only compresses once past ~40K chars (what mainstream clients do today).
- Self-built sets are **blind-judged**: the judge sees the question, the reference answer and the source text and scores by meaning, without knowing which system answered; differences use paired tests, p<0.05 to count as real.
- Self-built sets are drawn from one real user's chats and project records (anonymized).

---

## A. Wendy Lite · self-built test battery (measured 2026-10-21 to 10-22)

**Platform**: three systems (Wendy Lite / RAG+memory layer / full-history carry), **one local model**, one question set, ~2,000 chars of context each. Every test run twice (table: run 1 / run 2). Q&A blind-judged by meaning. Wendy normally answers fast; when the answering model finds no answer in memory, it first says "let me check the original records", reads the relevant raw records, then answers.

| Test | Full score | Wendy Lite | RAG+memory layer | Full-history carry | Verdict |
|---|---|---|---|---|---|
| Everyday Q&A | 241 | **189 / 185** | 160 / 162 | — | significant lead (p=0.00026 / 0.0038) |
| Remembering the rules | 78 | **49 / 48** | 5 / 5 | — | significant lead, ~10× (p≈1e-13) |
| Keeping the rules | 78 | **50 / 48** | 27 / 32 | — | significant lead (p=5.6e-6 / 0.00086) |
| Very long conversations | 360 | **290** (80.6%) | 268 (74.4%) | 288 (80.0%) | beats RAG (p=0.03); ties full-history carry with 1/16 the context |
| Image memory | 8 images with text | **7/8** | — | — | text-only control 0/8 |

**Implicit-constraint questions** deliberately pick situations where you fail without memory: for example, a rule set earlier in the project that the user does not repeat this time. "Remembering" = the rule actually made it into context (62.8% vs 6.4%); "keeping" = the answer actually follows the rule.

### Long-conversation breakdown (360 = early / middle / just-said × same window / new window)

| Window | Early (58) | Middle (60) | Just said (62) |
|---|---|---|---|
| Same window | 44 | 51 | 43 |
| New window | 47 | 51 | 54 |

### Context used (average per turn)

| System | Same window | New window |
|---|---|---|
| Full-history carry | **30,572 chars** | 1,924 chars |
| RAG+memory layer | 1,925 chars | 1,927 chars |
| Wendy Lite | **1,935 chars** | 1,874 chars |

### Image memory

Eight images with text were sent during a conversation; later, in a new window, we asked what the images said: **7/8 correct**. The text-only control: **0/8**.

## B. Wendy Lite · timeline and book library (2026-11, internal acceptance criteria)

| Test | Scale | Wendy Lite | Control |
|---|---|---|---|
| Timeline ("what happened on which day") | 61 questions | **82%** | RAG+memory layer cannot answer |
| Book library chapter hit | 60 questions | **98%** | acceptance bar 60% |

Internal acceptance criteria; these question sets are not published with this repo.

---

## C. Wendy Pro / Ultra · original LongMemEval 500-question set (measured 2026-12-02)

**Benchmark**: the official original LongMemEval set, 500 questions (the same official set fingerprint across all rounds).

**Platform**: Wendy Lite, Wendy Pro and Wendy Ultra, measured with one local answering pipeline; judging uses the official yes/no prompt, **two independent blind passes (A/B)**, completed 2026-12-01/02. Per-line scopes are listed in the table below.

**Scores**:

| Scope | Blind A | Blind B |
|---|---|---|
| Wendy Pro · 150-question round | **130/150 = 86.67%** | **130/150 = 86.67%** |
| Wendy Pro · full 500 | 421/500 = 84.20% | 422/500 = 84.40% |
| Wendy Ultra · full 500 | 454/500 = 90.80% | **455/500 = 91.00%** |
| Identical 200 questions · Wendy Pro | 163/200 = 81.50% | 164/200 = 82.00% |
| Identical 200 questions · Wendy Lite | 155/200 = 77.50% | 155/200 = 77.50% |

**Conclusion**: on identical questions Wendy Pro beats Wendy Lite by **+4.0 to +4.5 pp**; Wendy Ultra adds another **+6.6 pp** over Wendy Pro (91.0% vs 84.4%, full 500); Wendy Pro's best single round is **86.7%** (both blind passes identical).

Criteria: local run, official set + official judging prompt; not an official leaderboard submission. The raw blind-judging sheets are kept locally; every question can be re-checked.

---

## D. Wendy Pro · LoCoMo public benchmark (measured 2026-12)

**Benchmark**: the public LoCoMo-Refined set — 10 very long conversations, 1,382 questions (single-hop 802 / multi-hop 213 / temporal 299 / open-domain 68).

**Platform**: **Qwen4-Max answers and judges**, using the official ACCURACY_PROMPT (each phrasing judged separately, any CORRECT counts; over-answering a list question counts wrong; gold in absolute time but the answer only relative counts wrong). The set's sha256 was verified; 1,382/1,382 answered — no errors, no empty answers.

**Score (1269/1382 = 91.82%)**:

| Single-hop (802) | Multi-hop (213) | Temporal (299) | Open-domain (68) |
|---|---|---|---|
| **95.26%** | **79.81%** | **91.97%** | **88.24%** |

Criteria: local run, official set + official judging prompt; not a LoCoMo official leaderboard submission. This run uses the Agent Memory Leaderboard competition's reference memory format with one-shot answering (memory returned once, one answer, no re-checking the source); section I reports the same format with a stand-in answering model.

## E. Wendy Pro · LongMemEval-V2 official submission (2026-12-14)

**Benchmark**: LongMemEval-V2 (*Evaluating Long-Term Agent Memory Toward Experienced Colleagues*, Wu et al., arXiv:2605.12493), small tier, all 451 questions.

- Project: https://xiaowu0162.github.io/longmemeval-v2/
- Paper: https://arxiv.org/abs/2605.12493
- Dataset: https://huggingface.co/datasets/xiaowu0162/longmemeval-v2

**Submission**: filed through the official form on 2026-12-14 (display name: Wendy Memory); LAFS computed with the official `compute_lafs.py` (small tier, fixed reference frontier):

| Item | Value |
|---|---|
| Reference baseline LAFS | 55.76 |
| **Submitted LAFS** | **67.68** |
| **Gain** | **+11.92** |

Three operating points (accuracy / average memory-query latency):

| Tier | Accuracy | Latency |
|---|---|---|
| fast | 61.64% | **0.21 s** |
| balanced | 66.08% | 10.51 s |
| accurate | 73.61% | 18.00 s |

**Rank at submission time (small tier, by LAFS gain; live official-leaderboard snapshot 2026-12-13):**

| Entry | LAFS gain | Operating points (accuracy @ latency) |
|---|---|---|
| **Wendy Memory (this submission)** | **+11.92** | 61.64% @ 0.21s / 66.08% @ 10.5s / 73.61% @ 18.0s |
| AgentRunbook-C v2 Online (top at the time) | +2.82 | 65.41% @ 26.1s / 72.73% @ 56.7s / 75.61% @ 130.5s |
| Perpetual Recall V3 | +1.10 | 53.22% @ 2.0s |
| OPS-Agentic-Memory-v1 | +0.32 | 81.37% @ 153.6s |

**Same-tier head-to-head (higher accuracy at lower latency):**

| Tier | Wendy | Rival | Result |
|---|---|---|---|
| Fast | 61.64% @ 0.21s | Perpetual Recall V3: 53.22% @ 2.0s | **+8.4 pp, 9.3× faster** |
| Mid | 66.08% @ 10.5s | AgentRunbook-C v2 Online: 65.41% @ 26.1s | **+0.7 pp, 2.5× faster** |
| High | 73.61% @ 18.0s | AgentRunbook-C v2 Online: 72.73% @ 56.7s | **+0.9 pp, 3.1× faster** |

Chart: `assets/lme-v2-comparison.svg` (gain bars + latency-accuracy scatter; every number comes from the snapshot).

Reference-frontier comparison: RAG baseline 51.0% @ 0.2s; AgentRunbook-R 58.6% @ 26.9s; AgentRunbook-C 74.9% @ 108.3s. Wendy's fast tier reaches 61.64% in 0.21s; the accurate tier reaches 73.61% in 18s (the reference needs 108.3s for 74.9%).

Criteria: official answering model Qwen3.5-9B, official judge **gpt-5.2** (judging run 2026-12-08/09: **468 calls, all gpt-5.2, zero failures**); LAFS computed with the official compute_lafs.py. **Gain +11.92 = rank 1 among published entries at submission time** (~4.2× the top entry then; the conservative variant +10.11 still ranks 1st). Snapshot and provenance: [`benchmarks/longmemeval-v2/leaderboard_snapshot_20261213.md`](benchmarks/longmemeval-v2/leaderboard_snapshot_20261213.md). The official leaderboard has not been updated since 2026-11-30 and this submission has not been published yet; the official rank awaits publication. The strength is the latency-accuracy combination: 73.61% at 18.0s in the accurate tier (the reference frontier's highest-accuracy point needs 108.3s), and 61.64% at just 0.21s in the fast tier.

## F. Wendy Pro · LongMemEval-V2 early internal evaluation (2026-11-26)

Before the official submission, an early answering-strategy ablation was run on the full 451-question small tier with a local stand-in judge. Those are internal R&D measurements, not leaderboard scores, so they are not listed on the scoreboard. The full method, criteria, aggregates and all 902 per-question rows are published for audit in [`benchmarks/longmemeval-v2/`](benchmarks/longmemeval-v2/README.md) (official data unmodified; aggregate JSONs under `results/`).

## G. Wendy Pro · BEAM 100K tier (measured 2026-12-18)

**Set**: self-built BEAM 100K tier — 20 long conversations, 400 questions.

**Platform**: a fair same-run comparison — identical 400 questions, identical corpus learned live by each system, identical retrieval service, identical answering model, identical rubric, blind judging (temperature 0), zero judging errors.

**Score: 53.39** (the highest among configurations in the same run).

---

## H. Wendy Ultra · answer-time thinking

Thinks before answering; inherits everything in Pro. **Measured 2026-12-02**: the original LongMemEval full 500 at **91.0%** (blind B 455/500; blind A 454/500 = 90.8%), **+6.6 pp** over Wendy Pro. Details in section C.

## I. Wendy Pro · Agent Memory Leaderboard — local rehearsals (not an official entry)

**The competition.** The Agent Memory Leaderboard (agentmemoryleaderboard.ai) is a public competition for agent memory systems. Participants build only the memory side — store and retrieve. The platform answers each question with its own locked, undisclosed model: memory is returned once, the answer is given once, and there is no going back to re-check the source. Retrieval returns at most 100 items; the answer window's input budget is 117,760 tokens. **We did not enter officially.** Everything below is a local rehearsal under the competition's format.

**Rehearsal 1 (2026-12-04/05).** LoCoMo with the adversarial questions removed, 1,540 questions; Qwen4-Max answers and judges.

| Memory layout | Score |
|---|---|
| 44,000-character memory context | 78.77% (1213/1540) |
| + competition-style memory layout | **81.49%** (1255/1540) |

Paired by question: +83 / −41, p=0.0002 — the layout gain is real.

**Rehearsal 2 (2026-12-22).** LoCoMo-Refined, 1,382 questions. The competition reference system's stored memory format was copied verbatim (1,352 + 30 items verified character-by-character), with its official answering prompt and official judging method (each acceptable phrasing judged separately; any CORRECT counts).

| Answering model | Score |
|---|---|
| Qwen4-Max | **91.82%** (1269/1382) — the LoCoMo-Refined row in the scoreboard |
| Self-hosted fast open model (DeepSeek-V4.1-Flash class), standing in for the platform's undisclosed model | **80.68%** (1115/1382) |

Breakdown of the 80.68% run: single-hop 90.27 / multi-hop 60.09 / temporal 72.58 / open-domain 67.65. The only difference between the two runs is the answering model: **−11.14 pp**.

**Why these rehearsal scores are lower than our headline scores.**

1. **One-shot answering.** Our own pipeline may re-check the original records before answering ("let me check the original records"); the competition forbids that. On a separate 92-question probe, re-checking rescued 18 of 46 previously wrong answers and turned no correct answer wrong — that capability is switched off in this format.
2. **The answering model is a stand-in.** The platform's real answering model is locked and undisclosed. Simulating it with a cheap self-hosted fast model costs 11.14 pp on identical memory, prompt and judging (measured above). With Qwen4-Max answering, the same rehearsal reaches 91.82%.
3. **Different question sets.** 1,540 (original LoCoMo minus adversarial) and 1,382 (LoCoMo-Refined) are different sets; scores across them are not directly comparable.

These are self-tests under the competition format, not official rankings; because the platform's answering model is unknown, they cannot be directly compared with published competition scores. For reference: the best published LoCoMo-Refined score is 82.65% (MemoraX, 2026-04-26). Our 91.82% run is 9.17 pp above it — with the condition that we use Qwen4-Max to answer and judge (official strict prompt), while that entry does not state its answering model.
