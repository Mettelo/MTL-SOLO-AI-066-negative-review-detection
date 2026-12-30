# Validation evidence

Populate test_results.csv with actual outcomes; keep independent spot-check files and test outputs. Compute negative precision, recall, F1, recall difference and confusion matrices; report cohort sizes and review five errors including cross-domain cases.

| Test | Procedure | Expected evidence |
|---|---|---|
| T1 — Split integrity | Intersect normalized text hashes across splits/domains. | No overlaps after documented exclusions. |
| T2 — Label semantics | Verify 0 negative and 1 positive in 5 source examples. | Correct mapping with explicit positive class for metric. |
| T3 — Preprocessing | Check trained vectorizer and threshold data provenance. | Fit train only; threshold validation only. |
| T4 — Metric check | Recompute confusion matrix and five predictions. | Counts and derived metrics agree. |
| T5 — Rerun | Repeat using frozen IDs/seed. | Same predictions or documented deterministic tolerance. |
