# Implementation evidence

Save method decisions, configuration and data/metric dictionary. Create grouped stratified Amazon 60/20/20 train/validation/test, record seed and frozen IDs. Build majority baseline and TF-IDF logistic regression, fit text vectorizer on train only.

Choose negative-class threshold on validation; optimize for recall while reporting precision. Freeze pipeline and classify Amazon test and Yelp external separately.

Contract: config/splits.csv: id,source,split,text_hash; evaluation/predictions.csv: id,domain,method,true_label,predicted_label,negative_score; outputs/metrics.csv and outputs/confusion_matrix.png (two domains).
