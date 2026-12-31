# Official leaderboard snapshot — 2026-12-13 (small tier)

Fetched live on **2026-12-13 23:23 (UTC+8)** from the official project page
<https://xiaowu0162.github.io/longmemeval-v2/> (page data: `static/data/leaderboard.json`).
Preserved as audit evidence for the ranking statement in [`RESULTS.md`](../../RESULTS.md) section E.

Ranking metric: **LAFS gain** — accuracy x latency frontier gain over the fixed
reference frontier (log-latency integral, T in [1s, 200s]). Reference systems are
**not** ranked submissions.

## Published submissions (small tier, role = submission)

| System | Team | LAFS gain | Accuracy (%) | Latency (s) |
|---|---|---|---|---|
| AgentRunbook-C v2 Online | LongMemEval-V2 team | **+2.8231** | 65.41 / 72.73 / 75.61 | 26.1 / 56.7 / 130.5 |
| Perpetual Recall V3 | Equinox Labs | +1.0955 | 53.22 | 2.0 |
| OPS-Agentic-Memory-v1 | Alibaba Cloud | +0.3223 | 81.37 | 153.6 |

## Reference baselines (role = reference, not ranked)

| System | Accuracy (%) | Latency (s) |
|---|---|---|
| RAG: query -> slice + notes | 51.0 | 0.2 |
| AgentRunbook-R | 58.6 | 26.9 |
| AgentRunbook-C | 74.9 | 108.3 |
| Codex | 69.9 | — |

## Wendy Memory submission (submitted 2026-12-14 via the official form)

- Reader: Qwen3.5-9B; judge: **gpt-5.2** (official requirement). Judging run
  2026-12-08/09: **468 judge calls, all gpt-5.2, 0 failures**.
- Operating points: 61.64% @ 0.214 s / 66.08% @ 10.511 s / 73.61% @ 18.004 s.
- LAFS **67.68**, gain **+11.916** (conservative variant +10.110), computed with
  the official `compute_lafs.py`.
- **+11.916 > +2.8231** (top published submission at fetch time) -> rank 1 among
  published entries at submission time; the conservative +10.110 also exceeds it.
- The official leaderboard had not been updated since 2026-11-30; this submission
  has not yet been published by the organizers. Official rank pending publication.

Provenance: fetch output recorded in the project's submission log (chat export
dated 2026-12-14; 2026-12-13 23:23 terminal records, kept locally);
submission package metadata (`operating_point_metadata.json`, `run_args.json`)
records the reader/judge models; `submission_overview.json` records the LAFS values.
