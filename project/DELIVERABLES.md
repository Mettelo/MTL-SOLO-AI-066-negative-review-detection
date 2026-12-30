# Deliverables — MTL-SOLO-AI-066

## Mandatory data readiness gate (part of acquisition/discovery deliverable)

Before analysis, include the actual file name(s), source URL/edition, access date, byte size/hash, field mapping, five-row/cell inspection and scope/filter counts in `data/metadata/SOURCE_MANIFEST.md`. Demonstrate the approved source was opened and the required fields exist. Follow [download and access guide](../data/DOWNLOAD_GUIDE.md). If blocked, log the URL, problem and attempted equivalent route and obtain reviewer approval before using a different dataset. No screenshot-only deliverable or fabricated result.


- **D1 — Discovery and governance:** scope, source manifest and split IDs
- **D2 — Implementation:** src/train.py and src/predict.py or equivalent notebook, baseline + model
- **D3 — Measured results:** evaluation/predictions.csv, metrics.csv, confusion matrices
- **D4 — Validation:** test results and five error analyses
- **D5 — Handover:** recommendation.md and runbook
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

| ID | Minimum evidence |
|---|---|
| D1 | Actual source links/version/date/hash/licence; scope, stakeholder, grain, field mapping, actual input counts and assumptions; predeclared sample/splits/thresholds where relevant. |
| D2 | Runnable implementation or editable project; reproducible configuration, input/output paths, transformation decisions and clear failure messages. Implement the specific contract below. |
| D3 | Actual measured K1–K4, numerator/denominator/units and quality exceptions; editable table and labelled visual(s), no invented values. |
| D4 | Executed T1–T5, expected vs observed evidence, independently recomputed checks, defects and retest. |
| D5 | One-page sponsor decision, 3 measured findings, 2 next actions, one uncertainty, scope boundary, runbook with instructions for source acquisition, setup, run/refresh and checks. |
| D6 | Evidence index D1–D6, AC1–AC6, T1–T5, K1–K4; review access, exact commit/tag, assistance attribution. |

## Contract
config/splits.csv: id,source,split,text_hash; evaluation/predictions.csv: id,domain,method,true_label,predicted_label,negative_score; outputs/metrics.csv and outputs/confusion_matrix.png (two domains).

Equivalent paths/tools allowed only if evidence map and contract are preserved. Use labelled fixtures only for testing. Output should not contain unrestricted redistribution of data contrary to licence.
