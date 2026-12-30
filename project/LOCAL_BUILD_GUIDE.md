# Local build and reproducibility

Python, pandas, scikit-learn, matplotlib; no paid API.

1. **Explore and scope:** Read files with tab delimiter; normalize only for duplicate detection; group identical normalized texts, remove/flag conflicting labels. Hold Yelp as distinct domain and remove identical cross-domain overlaps explicitly.
2. **Prepare data:** Create grouped stratified Amazon 60/20/20 train/validation/test, record seed and frozen IDs. Build majority baseline and TF-IDF logistic regression, fit text vectorizer on train only.
3. **Build and analyse:** Choose negative-class threshold on validation; optimize for recall while reporting precision. Freeze pipeline and classify Amazon test and Yelp external separately.
4. **Evaluate and validate:** Compute negative precision, recall, F1, recall difference and confusion matrices; report cohort sizes and review five errors including cross-domain cases.
5. **Recommend and hand over:** Recommend a review queue, not automated complaints resolution. Explain selected dataset is balanced, non-neutral, dated and not live prevalence.

## Local setup
Record OS, software version, packages tested, input file locators and paths. Python: isolated virtual environment, tested requirements, run commands and separate evaluation/check command. GUI: save editable file and document menu actions/processing model, refresh settings and exports. No paid dependencies required. Store raw data ignored, preserve input hashes.

## Output contract
config/splits.csv: id,source,split,text_hash; evaluation/predictions.csv: id,domain,method,true_label,predicted_label,negative_score; outputs/metrics.csv and outputs/confusion_matrix.png (two domains).

## Clean rerun and recovery
Re-run from frozen input using documented commands. Missing inputs or schema changes must fail visibly; log exception, fix and retest. Never silently replace data or tune on final test labels. Record actual execution time and any blockers.


## Recommended actual implementation route

Follow [practical walkthrough](PRACTICAL_WALKTHROUGH.md) for precise tool steps, inspection commands and checkpoints.
