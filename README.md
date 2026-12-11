# Uncounted, Uncompensated: Auditing Official Records of Sewer and Septic Tank Worker Deaths in India Using Multilingual News Analysis

Replication code and anonymised incident dataset accompanying the NERPS 2027 manuscript.

## Repository Contents

- `sewer_pipeline.ipynb`: End-to-end Python pipeline for Google News collection (English and Hindi, 1 January 2025 – 30 June 2026), character n-gram TF-IDF + Logistic Regression classification, rule-based entity extraction, Chapman (1951) two-list capture-recapture estimation, and state-level HC3 OLS regression.
- `incidents_anonymised.csv`: Deduplicated, anonymised dataset of 75 verified fatal sewer and septic tank cleaning incidents (181 deaths across 18 Indian states), with language capture indicators (`reported_english`, `reported_hindi`) and no personal identifiers.
- `verified_articles_anonymised.csv`: Article-level verification indicators across all 221 classifier-flagged candidate headlines (`keep` = 1 for 152 verified reports; `keep` = 0 for 69 excluded articles), stripped of raw text/URLs.
- `states.csv`: State-level dataset (`n = 20` states) combining verified news deaths (`181`), official parliamentary counts from Lok Sabha Unstarred Question No. 1520 (`166` deaths over a 3-year window), Hindi-belt indicator (`hindi_state`), and 2011 Census urban population share (`urban_share`).
- `metrics.txt`: Stratified 5-fold cross-validation performance on the 280-headline labelled training set (`F1 = 0.85` overall; `0.87` English; `0.81` Hindi).
- `results.txt`: Two-list Chapman capture-recapture population estimate (`114` incidents, 95% CI `93–158`; `275` estimated deaths, 95% CI `225–382`).
- `regression.txt`: Exploratory state-level OLS regression output (`n = 20` states, HC3 standard errors).
- * `double_coding_sample_50.csv`: Stratified random validation sample of 50 classifier-flagged candidate articles (22.6% of all 221 candidates, seeded with `random_state=42`) with blank `coder2_keep`, `coder2_state`, and `coder2_deaths` columns for independent inter-annotator agreement (Cohen's $\kappa$) verification.

## Reproducibility

1. Open `sewer_pipeline.ipynb` in Google Colab or Jupyter.
2. Run `estimate()` against `verified.csv` to reproduce `results.txt` and state fatality counts.
3. Run `regress()` against `states.csv` to reproduce `regression.txt`.
