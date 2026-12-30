# Measurable success outcomes — MTL-SOLO-AI-066

Should the classifier be piloted as a review queue aid, and where is human review required?

| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Negative recall | TP/(TP+FN) for negative class; proposed ≥80% Amazon, report Yelp separately. |
| K2 | Negative precision | TP/(TP+FP); report baseline and model per domain. |
| K3 | Negative F1 | Harmonic mean of precision/recall; report both domains and baseline. |
| K4 | Domain gap | Yelp recall minus Amazon recall in pp; actual denominators and exclusions. |

Report actual values, exact denominator and unit, calculation query/script, release and filter, exceptions and comparisons. Missing metric is unavailable, not zero. Proposed targets are not results; if model misses target explain retain/rework decision. Independent manual/source spot checks required.

**Worked illustration:** Illustrative: 80 of 100 negative cases identified and 20 positive flagged: recall 80%, precision 80%.

Record all results in final submission; no unsupported generalisation. No personal targeting, severity prediction, neutral inference, live customer integration or guaranteed transfer beyond these selected domains.
