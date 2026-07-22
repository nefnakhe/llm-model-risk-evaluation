# Control Mapping — Model-Risk Evaluation

The evaluation and routing controls mapped to NIST AI RMF, the EU AI Act, and ISO/IEC 42001. Framework references indicate where a control fits; they are not a formal conformity assessment.

---

## 1. Reproducible model evaluation (quality / latency / cost on a live corpus)

| Framework | Where it maps |
|---|---|
| NIST AI RMF | **MEASURE 2.x** (evaluate for trustworthy characteristics), MEASURE 1 (appropriate methods) |
| EU AI Act | Art. 15 (accuracy & robustness), Art. 9 (risk management system) |
| ISO/IEC 42001 | Clause 9 (performance evaluation), Annex A.6.2 (V&V) |

## 2. Grounding as an accuracy/robustness criterion

| Framework | Where it maps |
|---|---|
| NIST AI RMF | MEASURE 2.3 (accuracy/reliability), MANAGE 1 |
| EU AI Act | Art. 15 (accuracy) |
| ISO/IEC 42001 | Annex A.6.2 |

## 3. Model-routing policy (authorized model tier per job)

| Framework | Where it maps |
|---|---|
| NIST AI RMF | MANAGE 1 (risk response), **MANAGE 2.2 (sustain controls)** |
| EU AI Act | Art. 9 (risk management), Art. 15 |
| ISO/IEC 42001 | Clause 8 (operational control) |

## 4. Configuration-aware authorization (a model is authorized *as configured*)

| Framework | Where it maps |
|---|---|
| NIST AI RMF | MEASURE 2, MANAGE 2.2 |
| EU AI Act | Art. 15 (robustness under real config) |
| ISO/IEC 42001 | Clause 8, Annex A.6 |

## 5. No-silent-swap change control

| Framework | Where it maps |
|---|---|
| NIST AI RMF | MANAGE 2.2, GOVERN 1.5 (continuous improvement) |
| EU AI Act | Art. 9 (iterative risk management) |
| ISO/IEC 42001 | Clause 8 (change control), Clause 10 (improvement) |

## 6. Cost tracked per tier (explicit trade-offs)

| Framework | Where it maps |
|---|---|
| NIST AI RMF | MEASURE 2, MANAGE 1 |
| EU AI Act | Art. 9 (proportionate risk measures) |
| ISO/IEC 42001 | Clause 9 |

---

The distinguishing move across all six: model choice is treated as a **governed, evidence-backed, change-controlled decision**, not a preference. See [BENCHMARK-RESULTS.md](./BENCHMARK-RESULTS.md) and [MODEL-ROUTING-POLICY.md](./MODEL-ROUTING-POLICY.md).
