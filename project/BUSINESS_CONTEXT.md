# Business case study — Automated Negative Customer Review Detection

## Client and situation
Customer experience support lead is the simulated commissioner, not a real engagement or endorsement. A support lead needs a simple first-pass triage for negative comments, and needs to know whether a model trained on product reviews transfers to restaurant reviews.

## Objective and decision
Should the classifier be piloted as a review queue aid, and where is human review required?

## Scope and assumptions
UCI Sentiment Labelled Sentences: Amazon product reviews for grouped stratified train/validation/test; Yelp held out as external domain; exclude IMDb for core; no neutral labels in dataset. Data represent their documented release and coverage; verify actual schema and values. Timebox 7–10 days, one participant, no paid service.

## Questions
1. How often are negative reviews missed or wrongly sent to review?
2. Does performance change on Yelp versus Amazon?
3. Is a human-in-the-loop queue justified and what evidence should be collected next?

## Intended value
A traceable result helps the sponsor prioritise further review, understand uncertainty and avoid decisions based on unverified inputs. No benefits are claimed before evaluation.

## Success and trade-offs
| ID | Metric | Calculation / success outcome |
|---|---|---|
| K1 | Negative recall | TP/(TP+FN) for negative class; proposed ≥80% Amazon, report Yelp separately. |
| K2 | Negative precision | TP/(TP+FP); report baseline and model per domain. |
| K3 | Negative F1 | Harmonic mean of precision/recall; report both domains and baseline. |
| K4 | Domain gap | Yelp recall minus Amazon recall in pp; actual denominators and exclusions. |

## Limitations
No personal targeting, severity prediction, neutral inference, live customer integration or guaranteed transfer beyond these selected domains.

## Handover
One-page decision briefing with three measured findings, two next actions and one significant uncertainty. Distinguish evidence from assumptions or proposed thresholds.
