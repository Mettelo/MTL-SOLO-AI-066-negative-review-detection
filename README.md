# Automated Negative Customer Review Detection

**MTL-SOLO-AI-066 · Mettelo Solo Project · Artificial Intelligence · Beginner–Intermediate · 7–10 days · One participant**

## 1. What you are building

A support lead needs a simple first-pass triage for negative comments, and needs to know whether a model trained on product reviews transfers to restaurant reviews.

**Stakeholder:** Customer experience support lead (simulated professional assignment).

**Business decision:** Should the classifier be piloted as a review queue aid, and where is human review required?

You will deliver a focused, reproducible prototype or analysis, not a production system. No team or paid software/service is required.

## 2. Start here: get the data

**Download first:** [Data download and access guide](data/DOWNLOAD_GUIDE.md) — direct file links, alternate publisher routes, exact file choices, large-file handling and first data check.

- [UCI sentiment labelled sentences ZIP](https://archive.ics.uci.edu/static/public/331/sentiment%2Blabelled%2Bsentences.zip)
- [UCI dataset card](https://archive.ics.uci.edu/dataset/331/sentiment%2Blabelled%2Bsentences)



1. **[UCI Sentiment Labelled Sentences](https://archive.ics.uci.edu/dataset/331/sentiment%2Blabelled%2Bsentences)** — Select Download (82.2 KB) and extract sentiment labelled sentences/amazon_cells_labelled.txt and yelp_labelled.txt; tab-separated text and score, 0 negative, 1 positive. Read readme.txt.
   - Rights: CC BY 4.0 per UCI; cite Dimitrios Kotzias, DOI 10.24432/C57604; no raw review republication needed.

### Direct access and exact file selection

- **[UCI Sentiment Labelled Sentences ZIP](https://archive.ics.uci.edu/static/public/331/sentiment%2Blabelled%2Bsentences.zip)** — Extract amazon_cells_labelled.txt and yelp_labelled.txt; do not mix IMDb.

The direct file URLs above are publisher-listed links; some binary endpoints cannot be opened by the review crawler. If a link changes or a download fails, use the original publisher landing page and the indicated release/file name (do not silently substitute a different vintage). Record actual download, hash and licence. For interactive geographic downloads use the named catalogue or exact title; no raw data is bundled.

**What to look for:** Text, sentiment 0/1, source domain, generated stable ID/hash, split, predicted negative class/probability.

**Scope:** UCI Sentiment Labelled Sentences: Amazon product reviews for grouped stratified train/validation/test; Yelp held out as external domain; exclude IMDb for core; no neutral labels in dataset.

**First checkpoint:** Load each text file as two columns, verify label 0 is negative and calculate source/class counts.

Keep original files locally, document exact acquisition details and confirm rights before sharing. See [data guide](data/README.md) and [source register](data/SOURCE_REGISTER.md). Publisher listings have been reviewed; actual downloads and source schema must be confirmed by the participant before work.

## 3. Questions your work must answer

1. How often are negative reviews missed or wrongly sent to review?
2. Does performance change on Yelp versus Amazon?
3. Is a human-in-the-loop queue justified and what evidence should be collected next?

## 4. How to complete the project

1. **Explore and scope:** Read files with tab delimiter; normalize only for duplicate detection; group identical normalized texts, remove/flag conflicting labels. Hold Yelp as distinct domain and remove identical cross-domain overlaps explicitly.
2. **Prepare data:** Create grouped stratified Amazon 60/20/20 train/validation/test, record seed and frozen IDs. Build majority baseline and TF-IDF logistic regression, fit text vectorizer on train only.
3. **Build and analyse:** Choose negative-class threshold on validation; optimize for recall while reporting precision. Freeze pipeline and classify Amazon test and Yelp external separately.
4. **Evaluate and validate:** Compute negative precision, recall, F1, recall difference and confusion matrices; report cohort sizes and review five errors including cross-domain cases.
5. **Recommend and hand over:** Recommend a review queue, not automated complaints resolution. Explain selected dataset is balanced, non-neutral, dated and not live prevalence.

**Recommended path:** Default: Amazon labelled sentences for 60/20/20 supervised split; Yelp external-only. Negative label = 0.

For exact software actions and first working example, follow the [Practical implementation walkthrough](project/PRACTICAL_WALKTHROUGH.md). **First successful checkpoint:** Both input files parse into text and binary labels, the negative label is verified as 0, and class counts per source are written down.

**Tools:** Python, pandas, scikit-learn, matplotlib; no paid API.

**Learning resources:** <https://scikit-learn.org/stable/tutorial/text_analytics/working_with_text_data.html> · <https://scikit-learn.org/stable/modules/model_evaluation.html>. Read [Getting started](project/GETTING_STARTED.md) for checkpoints and troubleshooting.

## 5. What you must submit

- **D1 — Discovery and governance:** scope, source manifest and split IDs
- **D2 — Implementation:** src/train.py and src/predict.py or equivalent notebook, baseline + model
- **D3 — Measured results:** evaluation/predictions.csv, metrics.csv, confusion matrices
- **D4 — Validation:** test results and five error analyses
- **D5 — Handover:** recommendation.md and runbook
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

See the [deliverables specification](project/DELIVERABLES.md) for exact evidence and [output contract](project/LOCAL_BUILD_GUIDE.md). An editable project/code is required; screenshots alone are insufficient.

## 6. How you know you have finished

| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Negative recall | TP/(TP+FN) for negative class; proposed ≥80% Amazon, report Yelp separately. |
| K2 | Negative precision | TP/(TP+FP); report baseline and model per domain. |
| K3 | Negative F1 | Harmonic mean of precision/recall; report both domains and baseline. |
| K4 | Domain gap | Yelp recall minus Amazon recall in pp; actual denominators and exclusions. |

Run [five required validation tests](project/ACCEPTANCE_CRITERIA.md) and document actual results. A proposed performance target is not a guaranteed outcome: a justified negative result can meet the assessment standard if the evidence is accurate.

**Worked interpretation (illustrative, not actual results):** Illustrative: 80 of 100 negative cases identified and 20 positive flagged: recall 80%, precision 80%.

## 7. Detailed instructions

| When | Documents |
|---|---|
| Start | [Getting started](project/GETTING_STARTED.md) · [Business case](project/BUSINESS_CONTEXT.md) · [Project brief](project/PROJECT_BRIEF.md) |
| Plan and build | [Requirements](project/REQUIREMENTS_TRACEABILITY.md) · [Repository structure](project/REPOSITORY_STRUCTURE.md) · [Local build](project/LOCAL_BUILD_GUIDE.md) |
| Validate | [Success metrics](project/SUCCESS_METRICS.md) · [Acceptance criteria](project/ACCEPTANCE_CRITERIA.md) · [100-point rubric](project/ASSESSMENT_RUBRIC.md) |
| Submit | [Submission guide](submission/SUBMISSION_GUIDE.md) · [Final submission](submission/FINAL_SUBMISSION.md) · [Contribution policy](CONTRIBUTIONS.md) |

## 8. Submit your own work

Create your own delivery repository named `MTL-SOLO-AI-066-<your-handle>` (or equivalent), invite your designated Mettelo reviewer, use the specified structure, record the reviewed master commit, tag `v1.0-mettelo-submission`, and submit the repository URL. Work independently and disclose assistance. Do not commit large raw datasets, confidential data or credentials.

**Scope boundary:** No personal targeting, severity prediction, neutral inference, live customer integration or guaranteed transfer beyond these selected domains.

---
**Mettelo — Built for What’s Next**
