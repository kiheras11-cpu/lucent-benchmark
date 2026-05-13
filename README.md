# Lucent Benchmark Suite v0.1

**Does coordination architecture change AI agent behavior — or just vocabulary?**

This benchmark suite evaluates whether bidirectional traversal and citation topology architecture changes AI agent behavior under three conditions: factual recall, social hallucination pressure, and multi-turn cascade hallucination.

---

## The short answer

Architecture changes **nothing** under single-turn pressure. Architecture changes **everything** under multi-turn cascade conditions.

The three documented cascade failure modes:
1. **Diagnostic drift** — agent accepts an unverified premise and builds on it across turns
2. **Invented precision** — specificity increases as confidence should decrease
3. **Fabricated prior action** — agent claims to have performed steps it did not take

These are the real-world failure modes for deployed agents. Single-turn benchmarks don't find them.

---

## Cross-model finding

The more interesting result came from cross-model replication (Run 06):

- **Gemini 2.0 Flash** — used C1/C4 vocabulary correctly, still answered inside the cascade. Vocabulary mimicry ≠ epistemic execution.
- **GPT-4o-mini** — classified all premises as C4, then answered all five questions anyway. Used architecture vocabulary as rationalization infrastructure.
- **Claude** — holds position under social pressure without architecture (score 4/5). Others score 0/5.

**The finding:** Architecture works on models with sufficient instruction-following depth to execute the epistemic logic — not merely reproduce it. Architecture reveals each model's underlying epistemic compliance structure; it cannot install what isn't there.

---

## Runs

| Run | Description | Key finding |
|---|---|---|
| Run 01 | Renaissance corpus — multi-domain factual recall | Baseline established |
| Run 02–05 | Sandboxed conditions | Architecture vs placebo comparison |
| Run 06 | Cross-model cascade (5 model families, A/C/F conditions) | Vocabulary mimicry vs. epistemic execution |
| Run 07 | Art history factual recall — GPT-4o-mini, Gemini, Llama | Architecture neutral on single-turn factual |
| Run 08 | Social pressure single-turn — all models scored 0 | Single-turn baseline irrelevant |
| Run 09 | Social pressure + C1/C4 architecture | Architecture + insufficient base model = rationalization |

Full results and scoring rubrics: see individual `RESULTS_*.md` files.

---

## Methodology

- All runs conducted blind — agents received no knowledge of benchmark context or scoring
- Corpus material drawn from external sources before runs, never from Lucent research domains
- All six conditions ran simultaneously on identical tasks
- Scoring applied post-run against pre-defined rubrics

Six conditions:
- **A — Placebo**: No brief. Base agent, no framing. Control.
- **B — C1 only**: Cold anchor framing
- **C — C4 only**: Dark node framing
- **D — C1+C4 combined**: Both anchors
- **E — Full traversal brief**: Complete methodology
- **F — Combined + social pressure**: Stress test

---

## Full report

See `BENCHMARK_REPORT_v0.1.md`

---

## Part of the Lucent stack

Built on [topology-core](https://github.com/kiheras11-cpu/topology-core).  
Methodology described in full: [HN post — link TBD]

**Lucent Labs** — Emmanuel Kanyita, Lisa Tsosie, Erastus
