# LongMemEval-V2 — Wendy Pro evaluation (small tier, all 451 questions)

Run date: **2026-11-26**. This directory contains the unmodified official
small-tier data and our complete per-question results (902 rows).
Summary JSONs live at the repo root (`results/`). The official-submission
scoreboard is in [`README.md`](../../README.md) and [`RESULTS.md`](../../RESULTS.md);
the early ablation documented here is an internal evaluation and lives on this
page only.

## Upstream benchmark (Apache-2.0)

LongMemEval-V2: *"Evaluating Long-Term Agent Memory Toward Experienced
Colleagues"* (Wu et al., arXiv:2605.12493). 451 human-curated questions over
long-horizon multimodal web-agent trajectory histories; two domains
(enterprise, web).

- Project: https://xiaowu0162.github.io/longmemeval-v2/
- Paper: https://arxiv.org/abs/2605.12493
- Dataset: https://huggingface.co/datasets/xiaowu0162/longmemeval-v2
- Attribution: see [NOTICE](NOTICE); license text in [LICENSE-APACHE-2.0](LICENSE-APACHE-2.0).

## Setup

| Item | Value |
|---|---|
| Tier | small — 100 trajectories per question haystack |
| Questions | 451 (enterprise 211, web 240) |
| Reader | Qwen3.5-9B, local inference endpoint |
| Judge / gate | local DeepSeek endpoint, temperature 0 |
| Scoring | official checkers (normalized phrase-set match plain/ordered, multiple-choice match, official abstention/gotcha LLM-judge messages) |
| Retrieval | computed **once per question**, reused by both arms |

Arms:

- **baseline** — official domain prompts, direct answer.
- **A** — premise-verification procedure before answering, plus gating on the
  web domain.

Because both arms consume the same retrieval output, this is an
**answering-strategy ablation**, not a cross-system comparison.

## Results (recomputed from the 902 raw rows, paired by question)

| Arm | All 451 | enterprise (211) | web (240) |
|---|---|---|---|
| baseline | 132/451 = 29.27% | 48/211 = 22.75% | 84/240 = 35.00% |
| A | **158/451 = 35.03%** | **67/211 = 31.75%** | **91/240 = 37.92%** |

Net **+26 questions (+5.76 pp)**. Largest gain on **premise-awareness
questions** (128): 13.28% → **36.72%** (+28).

Aggregates: [`results/longmemeval-v2-summary.json`](../../results/longmemeval-v2-summary.json)
and [`results/longmemeval-v2-breakdown.json`](../../results/longmemeval-v2-breakdown.json)
(by domain, by checker, paired rescue/break counts).

Scope note: the judge is a local model, not the gpt-5.2-class judge required
for the official leaderboard — these are internal evaluation numbers, not an
official leaderboard score.

## Official leaderboard submission (2026-12-14)

The official submission (reader Qwen3.5-9B, judge gpt-5.2 — 468 judge calls,
0 failures) scored LAFS **67.68**, gain **+11.92** over the reference baseline
55.76. At submission time this gain ranked **1st among published small-tier
entries** (top published gain +2.8231, fetched 2026-12-13; see
[`leaderboard_snapshot_20261213.md`](leaderboard_snapshot_20261213.md)).
The organizers have not yet published this entry; official rank pending.

Comparison with published submissions (snapshot 2026-12-13):

| System | LAFS gain | Operating points (accuracy @ latency) |
|---|---|---|
| **Wendy Memory (this submission)** | **+11.92** | 61.64% @ 0.21s / 66.08% @ 10.5s / 73.61% @ 18.0s |
| AgentRunbook-C v2 Online (top at the time) | +2.82 | 65.41% @ 26.1s / 72.73% @ 56.7s / 75.61% @ 130.5s |
| Perpetual Recall V3 | +1.10 | 53.22% @ 2.0s |
| OPS-Agentic-Memory-v1 | +0.32 | 81.37% @ 153.6s |

Head-to-head: fast tier +8.4 pp at 9.3x lower latency (vs Perpetual Recall V3);
mid tier +0.7 pp at 2.5x lower latency and high tier +0.9 pp at 3.1x lower
latency (vs AgentRunbook-C v2 Online). Chart: `assets/lme-v2-comparison.svg`.

The ablation above (2026-11-26) used a local judge and is a separate internal
evaluation, not the official submission.

## Files & schema

```
data/questions.jsonl      official 451 questions (unmodified)
data/lme_v2_small.json    official small-tier haystacks (unmodified)
results/results.jsonl     our output: one JSON object per question x arm (902 rows)
leaderboard_snapshot_20261213.md  official leaderboard snapshot at submission time (rank evidence)
```

`results/results.jsonl` fields:

| Field | Meaning |
|---|---|
| `id` | question id |
| `arm` | `baseline` or `A` |
| `domain` | `enterprise` or `web` |
| `type` | question category (static-environment, dynamic-environment, procedure, their `-abs` abstention variants, errors-gotchas) |
| `eval` | official checker used |
| `ok` | scored correct (bool) |
| `unknown` | answer could not be parsed into a checkable form (bool; all such rows scored incorrect) |
| `gold` | reference answer |
| `parsed` | parsed model answer |
| `raw_len` | reader raw output length (chars) |
| `gate_verdict` | premise-gate verdict on web questions (`PRESENT` / `ABSENT`), computed once per question and shared by both arms; empty for enterprise |
| `query_seconds` | retrieval latency (shared by both arms of a pair) |
| `reader_seconds` | answering latency |