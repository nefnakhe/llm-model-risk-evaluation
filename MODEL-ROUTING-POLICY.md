# Model-Routing Policy

The output of the evaluation: which model tier is authorized for which job, with the measured rationale attached and guardrails on changing it. A model-routing policy is how "we measured the models" becomes "the system is only allowed to use models the way the evidence supports."

---

## Tiers (by job, not by brand)

| Tier | Job | Selected for | Why (from the evidence) |
|---|---|---|---|
| **Selector** | Pick the right documents from the corpus catalog; never speaks to the user | Speed + cost | It doesn't need warmth or deep reasoning — it needs to pick correctly in ~1–3s. A fast model with reasoning **off** is authorized here. |
| **Answerer (typed)** | Write the grounded reply where latency is not load-bearing | Quality / grounding depth | Deepest grounding wins; the multi-second cost is acceptable on a typed channel. |
| **Answerer (real-time / voice)** | Write the reply where latency *is* load-bearing | Latency within budget, grounding preserved by design | Grounding comes from injected context (Finding 2), so a fast answerer stays grounded. |

**Design principle:** separate the *selector* from the *answerer*. Decoupling them lets each be optimized and governed against its own risk — the selector's risk is a bad pick; the answerer's risk is an ungrounded or off-voice reply.

## Guardrails (the governance part)

1. **No silent swaps.** Changing the authorized model for a tier requires re-running the evaluation for that tier's job — a swap must answer to the evidence, not to novelty or vibes.
2. **Configuration is part of the authorization.** A model is authorized *as configured* (e.g., reasoning mode off for the selector). Changing the flag is changing the model (Finding 4).
3. **Grounding is a release criterion.** For any answerer change, grounding is verified before release — fast-but-ungrounded is a risk, not a win.
4. **Cost is tracked per tier.** Selector cost and answerer cost are separate lines; a change that improves one at the expense of the other is an explicit trade, not an accident.

## Why a policy, not just a benchmark

A benchmark is a snapshot; a policy is a *control*. The benchmark says "model X grounds in 1.7s given context." The policy says "the real-time answerer must be grounded-by-design and any change re-runs the grounding check." The second is what stops a well-meaning optimization six months later from quietly re-introducing the exact risk the evaluation already removed.

## Mapping

- **NIST AI RMF:** MEASURE 2.x (evaluate trustworthy characteristics — here, grounding/accuracy, latency, cost), MANAGE 1 (risk response — the routing decision), MANAGE 2.2 (sustain controls — the no-silent-swap guardrail).
- **EU AI Act:** Art. 15 (accuracy, robustness), Art. 9 (risk management system).
- **ISO/IEC 42001:** Clause 8 (operational control), Clause 9 (evaluation), Annex A.6.2 (verification & validation).

See [BENCHMARK-RESULTS.md](./BENCHMARK-RESULTS.md) for the evidence behind each tier.
