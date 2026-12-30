# Project brief — MTL-SOLO-AI-066

**Automated Negative Customer Review Detection** | Artificial Intelligence | 7–10 days | Beginner–Intermediate | Solo

## Commission
A support lead needs a simple first-pass triage for negative comments, and needs to know whether a model trained on product reviews transfers to restaurant reviews.

Stakeholder: Customer experience support lead. Decision: Should the classifier be piloted as a review queue aid, and where is human review required?

## Scope
UCI Sentiment Labelled Sentences: Amazon product reviews for grouped stratified train/validation/test; Yelp held out as external domain; exclude IMDb for core; no neutral labels in dataset.

## Required questions
1. How often are negative reviews missed or wrongly sent to review?
2. Does performance change on Yelp versus Amazon?
3. Is a human-in-the-loop queue justified and what evidence should be collected next?

## Core requirements
- R1: Freeze the scope, source versions, data grain, definitions and eligibility rules; Read files with tab delimiter; normalize only for duplicate detection; group identical normalized texts, remove/flag conflicting labels. Hold Yelp as distinct domain and remove identical cross-domain overlaps explicitly.
- R2: Create grouped stratified Amazon 60/20/20 train/validation/test, record seed and frozen IDs. Build majority baseline and TF-IDF logistic regression, fit text vectorizer on train only.
- R3: Choose negative-class threshold on validation; optimize for recall while reporting precision. Freeze pipeline and classify Amazon test and Yelp external separately.
- R4: Compute negative precision, recall, F1, recall difference and confusion matrices; report cohort sizes and review five errors including cross-domain cases.
- R5: Recommend a review queue, not automated complaints resolution. Explain selected dataset is balanced, non-neutral, dated and not live prevalence.

## Data
1. **[UCI Sentiment Labelled Sentences](https://archive.ics.uci.edu/dataset/331/sentiment%2Blabelled%2Bsentences)** — Select Download (82.2 KB) and extract sentiment labelled sentences/amazon_cells_labelled.txt and yelp_labelled.txt; tab-separated text and score, 0 negative, 1 positive. Read readme.txt.
   - Rights: CC BY 4.0 per UCI; cite Dimitrios Kotzias, DOI 10.24432/C57604; no raw review republication needed.

## Output contract
config/splits.csv: id,source,split,text_hash; evaluation/predictions.csv: id,domain,method,true_label,predicted_label,negative_score; outputs/metrics.csv and outputs/confusion_matrix.png (two domains).

## Acceptance and handover
- **D1 — Discovery and governance:** scope, source manifest and split IDs
- **D2 — Implementation:** src/train.py and src/predict.py or equivalent notebook, baseline + model
- **D3 — Measured results:** evaluation/predictions.csv, metrics.csv, confusion matrices
- **D4 — Validation:** test results and five error analyses
- **D5 — Handover:** recommendation.md and runbook
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Negative recall | TP/(TP+FN) for negative class; proposed ≥80% Amazon, report Yelp separately. |
| K2 | Negative precision | TP/(TP+FP); report baseline and model per domain. |
| K3 | Negative F1 | Harmonic mean of precision/recall; report both domains and baseline. |
| K4 | Domain gap | Yelp recall minus Amazon recall in pp; actual denominators and exclusions. |

No personal targeting, severity prediction, neutral inference, live customer integration or guaranteed transfer beyond these selected domains.

See [criteria](ACCEPTANCE_CRITERIA.md), [rubric](ASSESSMENT_RUBRIC.md), [getting started](GETTING_STARTED.md).
