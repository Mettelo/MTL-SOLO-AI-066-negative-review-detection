# Data acquisition — MTL-SOLO-AI-066

**Start with [Download and access guide](DOWNLOAD_GUIDE.md).** It contains direct/alternative source links and the data readiness gate.


1. **[UCI Sentiment Labelled Sentences](https://archive.ics.uci.edu/dataset/331/sentiment%2Blabelled%2Bsentences)** — Select Download (82.2 KB) and extract sentiment labelled sentences/amazon_cells_labelled.txt and yelp_labelled.txt; tab-separated text and score, 0 negative, 1 positive. Read readme.txt.
   - Rights: CC BY 4.0 per UCI; cite Dimitrios Kotzias, DOI 10.24432/C57604; no raw review republication needed.

## Data grain and expected fields
Text, sentiment 0/1, source domain, generated stable ID/hash, split, predicted negative class/probability.

UCI Sentiment Labelled Sentences: Amazon product reviews for grouped stratified train/validation/test; Yelp held out as external domain; exclude IMDb for core; no neutral labels in dataset.

## Capture provenance
Save local original files without altering them. Record exact downloaded URL, date, edition, SHA-256 (e.g. `sha256sum filename` or Windows `Get-FileHash filename -Algorithm SHA256`), size, record count, licence, attribution and observed column mapping in [manifest](metadata/SOURCE_MANIFEST.md). No raw data bundled with this challenge; provider-listed download navigation has been checked but binaries/schema not executed. Prefer links and acquisition instructions over redistributing third-party records. If any source terms or version differ, document and resolve before publishing.

See [first steps](../project/GETTING_STARTED.md).


### Direct access and exact file selection

- **[UCI Sentiment Labelled Sentences ZIP](https://archive.ics.uci.edu/static/public/331/sentiment%2Blabelled%2Bsentences.zip)** — Extract amazon_cells_labelled.txt and yelp_labelled.txt; do not mix IMDb.

The direct file URLs above are publisher-listed links; some binary endpoints cannot be opened by the review crawler. If a link changes or a download fails, use the original publisher landing page and the indicated release/file name (do not silently substitute a different vintage). Record actual download, hash and licence. For interactive geographic downloads use the named catalogue or exact title; no raw data is bundled.
