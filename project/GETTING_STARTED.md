# Getting started — Automated Negative Customer Review Detection

This pathway is for a recent graduate or bootcamp participant. It provides directions, not an implemented solution.

## Before starting

Read [README](../README.md), [business case](BUSINESS_CONTEXT.md) and [brief](PROJECT_BRIEF.md). Create your delivery repository and record master commit. Python, pandas, scikit-learn, matplotlib; no paid API. If using Python, create an environment with `python -m venv .venv`, activate it for your OS, install the chosen packages and pin tested versions; if using GUI software, record version and reproducible processing or refresh steps. Learning resources: <https://scikit-learn.org/stable/tutorial/text_analytics/working_with_text_data.html> · <https://scikit-learn.org/stable/modules/model_evaluation.html>.

## First session (30–90 minutes excluding downloads/install)

1. **[UCI Sentiment Labelled Sentences](https://archive.ics.uci.edu/dataset/331/sentiment%2Blabelled%2Bsentences)** — Select Download (82.2 KB) and extract sentiment labelled sentences/amazon_cells_labelled.txt and yelp_labelled.txt; tab-separated text and score, 0 negative, 1 positive. Read readme.txt.
   - Rights: CC BY 4.0 per UCI; cite Dimitrios Kotzias, DOI 10.24432/C57604; no raw review republication needed.

Open actual files, compare headers to publisher notes, record grain/units and observed row counts in [source manifest](../data/metadata/SOURCE_MANIFEST.md). **Checkpoint:** Load each text file as two columns, verify label 0 is negative and calculate source/class counts.

### Direct access and exact file selection

- **[UCI Sentiment Labelled Sentences ZIP](https://archive.ics.uci.edu/static/public/331/sentiment%2Blabelled%2Bsentences.zip)** — Extract amazon_cells_labelled.txt and yelp_labelled.txt; do not mix IMDb.

The direct file URLs above are publisher-listed links; some binary endpoints cannot be opened by the review crawler. If a link changes or a download fails, use the original publisher landing page and the indicated release/file name (do not silently substitute a different vintage). Record actual download, hash and licence. For interactive geographic downloads use the named catalogue or exact title; no raw data is bundled.

## Practical tool instructions

### Recommended starting choice
Default: Amazon labelled sentences for 60/20/20 supervised split; Yelp external-only. Negative label = 0.

### First five practical steps
1. Install `pip install pandas scikit-learn matplotlib`. Unzip into data/raw. Use `pd.read_csv(path, sep='\t', header=None, names=['text','label'], quoting=3)` (verify encoding/rows). Print shape, `label.value_counts()` and nulls from both files.
2. Normalize text for duplicate grouping (lowercase, whitespace), create stable hash IDs, audit conflicting label duplicates and exact cross-domain overlaps. Split Amazon by normalized group using fixed seed 42; ensure class counts; one unique normalized group may be deduplicated before stratified splitting, but log the removed records. Yelp excluded from fit and threshold.
3. Use scikit-learn Pipeline with TfidfVectorizer + LogisticRegression. First train a DummyClassifier(strategy='most_frequent') and then model; fit on train only. Identify class 0 probability by `model.classes_`, not assumed column index. On validation choose threshold; record before tests. Negative class = 0.
4. On Amazon test and Yelp separately create score and decision rows. Use `precision_score`, `recall_score`, `f1_score` with pos_label=0 and confusion matrix labels=[0,1]; label axes. No mixing external-domain results into tuning.
5. Export two-domain metrics, confusion matrices and error analysis; explain how many missed negatives versus false review alerts, and why neutral/live prevalence is unknown.

**Stop-and-check:** Both input files parse into text and binary labels, the negative label is verified as 0, and class counts per source are written down.

[Dedicated walkthrough](PRACTICAL_WALKTHROUGH.md).

## Day 1–2 — Discovery

Read files with tab delimiter; normalize only for duplicate detection; group identical normalized texts, remove/flag conflicting labels. Hold Yelp as distinct domain and remove identical cross-domain overlaps explicitly.

Write scope and decision in `docs/01-discovery/requirements.md`. Freeze UCI Sentiment Labelled Sentences: Amazon product reviews for grouped stratified train/validation/test; Yelp held out as external domain; exclude IMDb for core; no neutral labels in dataset. Before building, record actual source keys and field map, exclusions and KPI definitions. Required questions:

1. How often are negative reviews missed or wrongly sent to review?
2. Does performance change on Yelp versus Amazon?
3. Is a human-in-the-loop queue justified and what evidence should be collected next?

## Days 2–5 — Build

Create grouped stratified Amazon 60/20/20 train/validation/test, record seed and frozen IDs. Build majority baseline and TF-IDF logistic regression, fit text vectorizer on train only.

Choose negative-class threshold on validation; optimize for recall while reporting precision. Freeze pipeline and classify Amazon test and Yelp external separately.

Save each transformation or GUI processing step in a rerunnable file/process. Make a tiny sample work before full scope; record actual defects and decisions. Core output contract: config/splits.csv: id,source,split,text_hash; evaluation/predictions.csv: id,domain,method,true_label,predicted_label,negative_score; outputs/metrics.csv and outputs/confusion_matrix.png (two domains).

## Days 5–8 — Validate

Compute negative precision, recall, F1, recall difference and confusion matrices; report cohort sizes and review five errors including cross-domain cases.

| Test | Procedure | Expected evidence |
|---|---|---|
| T1 — Split integrity | Intersect normalized text hashes across splits/domains. | No overlaps after documented exclusions. |
| T2 — Label semantics | Verify 0 negative and 1 positive in 5 source examples. | Correct mapping with explicit positive class for metric. |
| T3 — Preprocessing | Check trained vectorizer and threshold data provenance. | Fit train only; threshold validation only. |
| T4 — Metric check | Recompute confusion matrix and five predictions. | Counts and derived metrics agree. |
| T5 — Rerun | Repeat using frozen IDs/seed. | Same predictions or documented deterministic tolerance. |

Do not mark tests as passed without real evidence. Log failing/blocked checks, fixes and retest. Independently check five examples using source data or separate calculations. Report all metrics:

| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Negative recall | TP/(TP+FN) for negative class; proposed ≥80% Amazon, report Yelp separately. |
| K2 | Negative precision | TP/(TP+FP); report baseline and model per domain. |
| K3 | Negative F1 | Harmonic mean of precision/recall; report both domains and baseline. |
| K4 | Domain gap | Yelp recall minus Amazon recall in pp; actual denominators and exclusions. |

## Final days — Handover

Recommend a review queue, not automated complaints resolution. Explain selected dataset is balanced, non-neutral, dated and not live prevalence.

- **D1 — Discovery and governance:** scope, source manifest and split IDs
- **D2 — Implementation:** src/train.py and src/predict.py or equivalent notebook, baseline + model
- **D3 — Measured results:** evaluation/predictions.csv, metrics.csv, confusion matrices
- **D4 — Validation:** test results and five error analyses
- **D5 — Handover:** recommendation.md and runbook
- **D6 — Final submission:** `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md`, final commit/tag, evidence links and reviewer access.

Use [rubric](ASSESSMENT_RUBRIC.md), [submission guide](../submission/SUBMISSION_GUIDE.md). Timebox within 7–10 days. Re-run or refresh from frozen inputs and check evidence path links.

## Troubleshooting and limits

If a download changes, navigate from the publisher landing page, record the new release and request scope approval rather than substituting fabricated data. If names differ, inspect and record the actual schema. If units/keys/rights cannot be verified, stop that affected calculation and log BLOCKED. Use a local free equivalent where possible. No personal targeting, severity prediction, neutral inference, live customer integration or guaranteed transfer beyond these selected domains.

**Interpretation example (not project results):** Illustrative: 80 of 100 negative cases identified and 20 positive flagged: recall 80%, precision 80%.
