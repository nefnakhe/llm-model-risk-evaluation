# LLM Model-Risk Evaluation

Treating model selection as a governed risk decision, not a preference. A case study in evaluating candidate LLMs on quality, latency, and cost with reproducible runs, then encoding the result as a **model-routing policy** — the hands-on side of NIST AI RMF's MEASURE and MANAGE functions.

I'm a third-party risk / GRC professional. Most AI-risk practitioners can name "model risk" as a category. This repo shows the actual work: a real benchmark on a real corpus, a decision with numbers behind it, and a policy that governs which model is allowed to do which job.

---

## The governance question

"Which model should this system use?" is usually answered by vibes or by whatever's newest. Framed as risk, it's three questions with evidence:

1. **Quality** — does the model actually do the job correctly (here: ground its answers in the corpus)?
2. **Latency** — does it meet the real-time constraint of the channel it serves?
3. **Cost** — what does each call cost at the expected volume?

A model that's cheap and fast but ungrounded is a *risk*, not a saving. This evaluation exists to make that trade explicit and to prevent a silent swap from re-introducing a risk that was already measured away.

## What's in this repo

- **[BENCHMARK-RESULTS.md](./BENCHMARK-RESULTS.md)** — the measured findings on a live ~560-file knowledge corpus: which models ground vs. skip retrieval, real latencies, the thinking-mode trap, and the architectural fix. Real numbers.
- **[MODEL-ROUTING-POLICY.md](./MODEL-ROUTING-POLICY.md)** — the resulting policy: which model tier is authorized for which task, and the guardrails on changing it.
- **[CONTROL-MAPPING.md](./CONTROL-MAPPING.md)** — mapped to NIST AI RMF (MEASURE / MANAGE), EU AI Act, ISO/IEC 42001.

## The headline finding (why this is worth reading)

> **You cannot get fast + grounded by "just swapping the model."** Across every major lab tested, the reasoning that makes a model bother to retrieve *is* the 20–40 seconds of latency. Fast models skip retrieval and answer ungrounded; grounded models are slow. The fix wasn't a better model — it was an **architectural** change (retrieve in code, inject context) that let a fast model ground in ~1.7s. That's a model-risk finding you can only get by measuring, and it's the kind of result a governance function should be producing.

*Sanitized. Model names are generalized where a specific vendor slug isn't the point; the measured relationships are real. Framing is engineering-for-risk-expertise, not commercial.*
