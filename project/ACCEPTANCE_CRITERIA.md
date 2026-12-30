# Acceptance criteria — MTL-SOLO-AI-066

Use NOT RUN, PASS, FAIL or BLOCKED. Do not conflate assignment acceptance with a proposed performance target. Critical defects block acceptance.

| Gate | Pass evidence |
|---|---|
| AC1 / D1 | Scope frozen, original source/version/date/hash, rights and attribution, data profile/field mapping, actual exclusions and assumptions recorded. |
| AC2 / D2 | R2–R3 implementation runs locally or refreshes in editable tools; output contract fulfilled; errors visible. |
| AC3 / D3 | All K1–K4 computed correctly or explicitly blocked with evidence; denominators, units, source reconciliation and decision evidence. |
| AC4 / D4 | All T1–T5 executed and recorded; critical integrity issues fixed/retested. |
| AC5 / D5 | Sponsor question answered using at least three measured findings, two next actions and one material limitation; no unsupported outcome claims. |
| AC6 / D6 | Evidence index, actual commands/GUI steps, final tag and reviewer access, assistance disclosure and contributions complete. |

## Required domain tests
| Test | Procedure | Expected evidence |
|---|---|---|
| T1 — Split integrity | Intersect normalized text hashes across splits/domains. | No overlaps after documented exclusions. |
| T2 — Label semantics | Verify 0 negative and 1 positive in 5 source examples. | Correct mapping with explicit positive class for metric. |
| T3 — Preprocessing | Check trained vectorizer and threshold data provenance. | Fit train only; threshold validation only. |
| T4 — Metric check | Recompute confusion matrix and five predictions. | Counts and derived metrics agree. |
| T5 — Rerun | Repeat using frozen IDs/seed. | Same predictions or documented deterministic tolerance. |

Record all in [test-results template](../docs/03-validation/test_results.csv). Label self-testing; no imaginary reviewer. If source unavailable, mark blocked with evidence. Use [rubric](ASSESSMENT_RUBRIC.md) for threshold score.
