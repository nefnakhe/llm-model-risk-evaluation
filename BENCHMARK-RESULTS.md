# Benchmark Results — Model Evaluation on a Live Corpus

Measured findings from evaluating candidate LLMs for a retrieval-grounded agent over a live knowledge base of ~560 documents. The goal was a governed model choice: which model can answer *correctly grounded in the corpus*, within the *latency budget* of its channel, at acceptable *cost*.

These are real measured relationships, taken on the running system, sanitized for public reference. The point is the method and the findings a governance function should produce — not a leaderboard.

---

## Finding 1 — Fast and grounded are in tension (measured, not assumed)

When retrieval was left to the model (a discretionary grep/read loop), a clear split appeared:

| Behavior | Models observed | Latency | Grounded? |
|---|---|---|---|
| **Reason, then retrieve** | Heavy-reasoning models (a frontier chat model at ~8 tool calls / ~29s; a large reasoning model at ~44s; another at ~28s) | 28–44s | ✅ grounded |
| **Skip retrieval, answer anyway** | Every fast model (a fast Flash-class model ~1.1s; a small fast model ~7s; several others) | 1–7s | ❌ ungrounded |

**Conclusion.** The reasoning that makes a model *bother to retrieve* is the same reasoning that costs 20–40 seconds. "Just use a faster model" does not buy fast + grounded — it buys fast + ungrounded. Proven across models from every major lab tested.

## Finding 2 — The fix is architectural, not a model swap

Instead of leaving retrieval to the model, retrieve in code and inject the selected documents into the prompt. Then grounding no longer requires a reasoning model.

- Given the context directly, the **fast Flash-class model grounded in ~1.7s** — the same model that answered ungrounded when left to retrieve on its own (it even cited a specific name from the injected document).
- End-to-end (fast selector picks files → warm answerer responds): grounding *better* than the ~29s baseline, at **~13× lower cost per answer** than the multi-call discretionary loop.

**Governance reading:** the risk (ungrounded answers) was removed by changing the *system design*, not by chasing a model. A model-risk evaluation that only compares models would have missed the actual fix.

## Finding 3 — Retrieval method matters as much as the model

A keyword baseline (BM25) was too blunt for a semantically dense ~560-file corpus: it produced a flat score distribution (an irrelevant document scored ~0.85× of the top result for an unrelated query). A **fast model reading a catalog of every file's metadata and picking the top files in one call** selected bullseye documents where the keyword baseline grabbed noise — at ~1–3s and a fraction of a cent per call, with hallucinated file paths filtered out.

## Finding 4 — The "thinking mode" trap (a real deployment risk)

A capable open-weights candidate was **unusable as a fast selector until reasoning was explicitly disabled**:

| Configuration | Latency per call | Output |
|---|---|---|
| Thinking **on** | **~395 seconds** | Wrapped picks in prose → 0 usable selections |
| Thinking **off** (`reasoning: {enabled: false}`) | **~1.4–2.3 seconds** | Clean, usable selections |

**Governance reading:** the same model is either a viable control or a total failure depending on one runtime flag. This is exactly the kind of configuration risk a model-risk review must catch — a model isn't "fast" or "slow" in the abstract; it's fast or slow *as configured*, and the configuration has to be part of the record.

---

## Method notes

- Evaluated on the **live corpus** (~560 docs), not a toy set — so the findings reflect real semantic density.
- Multiple rounds per candidate to check run-to-run stability; a fast closed reference model was used as the comparison baseline.
- Measured on the running system (latencies taken from the box, not estimated).
- Separated concerns: the **selector** (picks files, never speaks to the user) can be fast/cheap; the **answerer** (writes the reply) is chosen for quality. Decoupling them let each be optimized against its own risk.

## What this produced

A model-routing policy (see [MODEL-ROUTING-POLICY.md](./MODEL-ROUTING-POLICY.md)) that authorizes specific model tiers for specific jobs, with the measured rationale attached — so a future "let's just swap the model" change has to answer to the evidence.
