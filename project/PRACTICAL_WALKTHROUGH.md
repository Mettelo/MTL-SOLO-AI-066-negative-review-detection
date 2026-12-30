# Practical implementation walkthrough — Automated Negative Customer Review Detection

One recommended route that a recent bootcamp graduate can follow. The snippets are setup/inspection hints, not a finished analysis. The required deliverables and acceptance gates in the specification remain authoritative.

## 1. Confirm scope
Default: Amazon labelled sentences for 60/20/20 supervised split; Yelp external-only. Negative label = 0.

## 2. Acquire actual data
- **[UCI Sentiment Labelled Sentences ZIP](https://archive.ics.uci.edu/static/public/331/sentiment%2Blabelled%2Bsentences.zip)** — Extract amazon_cells_labelled.txt and yelp_labelled.txt; do not mix IMDb.

Use the original official landing pages in [data acquisition guide](../data/README.md) as fallbacks. Retain raw files in data/raw, record exact URL and SHA-256 and observed schema in [source manifest](../data/metadata/SOURCE_MANIFEST.md). Publisher listings have been checked; the downloads and workflows have not been executed here. Report any blocker; never make up missing data.

## 3. Build in this sequence

### Step 1
Install `pip install pandas scikit-learn matplotlib`. Unzip into data/raw. Use `pd.read_csv(path, sep='\t', header=None, names=['text','label'], quoting=3)` (verify encoding/rows). Print shape, `label.value_counts()` and nulls from both files.

### Step 2
Normalize text for duplicate grouping (lowercase, whitespace), create stable hash IDs, audit conflicting label duplicates and exact cross-domain overlaps. Split Amazon by normalized group using fixed seed 42; ensure class counts; one unique normalized group may be deduplicated before stratified splitting, but log the removed records. Yelp excluded from fit and threshold.

### Step 3
Use scikit-learn Pipeline with TfidfVectorizer + LogisticRegression. First train a DummyClassifier(strategy='most_frequent') and then model; fit on train only. Identify class 0 probability by `model.classes_`, not assumed column index. On validation choose threshold; record before tests. Negative class = 0.

### Step 4
On Amazon test and Yelp separately create score and decision rows. Use `precision_score`, `recall_score`, `f1_score` with pos_label=0 and confusion matrix labels=[0,1]; label axes. No mixing external-domain results into tuning.

### Step 5
Export two-domain metrics, confusion matrices and error analysis; explain how many missed negatives versus false review alerts, and why neutral/live prevalence is unknown.


## 4. Completion checkpoint

Both input files parse into text and binary labels, the negative label is verified as 0, and class counts per source are written down.

## 5. Before handing over

- Work through [required acceptance tests](ACCEPTANCE_CRITERIA.md) and record actual outcomes in [test outcomes CSV](../docs/03-validation/test_results.csv).
- Produce each [deliverable](DELIVERABLES.md), report all [metrics](SUCCESS_METRICS.md), and show conclusions with measured evidence. No synthetic numbers are dataset findings.
- Save reproducible steps, editable code/report/project, versions, exact commands or GUI actions, evidence paths and validation. Any blocked data, licence, runtime, or calculation must be labelled visibly.
- Complete [final submission](../submission/FINAL_SUBMISSION.md) with tag and reviewer access.
