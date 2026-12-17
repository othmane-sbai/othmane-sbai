# Hi, I'm Othmane Sbai

**Data analytics · Business intelligence · Machine learning**

I use SQL and Python to turn raw records into reports, dashboards and predictive models. I like working on questions where the choice of metric matters. How much fraud does a review queue miss? How often does an intrusion detector flag normal traffic?

## Featured work

### [CAN bus intrusion detection](https://github.com/othmane-sbai/can-intrusion-detection)

I compared a random forest, XGBoost and a CNN-GRU with a stacked classifier. To test how the models handled unfamiliar recording sessions, I kept entire captures together and reserved eight for testing.

The stacked model achieved **0.9915 macro F1** on 5,900,131 test frames. It flagged **507 of 5,711,781 normal frames**, compared with 860 for XGBoost. These results cover four known classes. Unseen attacks were evaluated separately.

![False alerts on normal CAN frames in the saved holdout run. Stacked model 507, XGBoost 860, CNN-GRU 1,968 and random forest 2,957.](./can-results.svg)

[Explore the evaluation](https://github.com/othmane-sbai/can-intrusion-detection#evidence-and-results) · [Inspect the grouped training code](https://github.com/othmane-sbai/can-intrusion-detection/blob/main/src/stacking/kfold_meta_features.py)

### [Transaction fraud analytics](https://github.com/othmane-sbai/fraud-analytics)

A SQL Server warehouse connects transactions to card, device and location dimensions. The project combines SSIS data flows, five SSAS Tabular measures and a Python scoring pipeline. A FastAPI dashboard replays transactions for review.

The [validation walkthrough](https://github.com/othmane-sbai/fraud-analytics#verify-the-python-outputs) shows how to separate held-out predictions from the full transaction history before calculating precision and recall.

### [Premier League analysis](https://github.com/othmane-sbai/projet-analyse-premier-league)

I used MySQL and pandas to reconstruct the 2023–24 standings from **380 matches** and compare home and away performance. Manchester City finished two points ahead of Arsenal, whose 89 points came from 47 at home and 42 away.

[View the Tableau chart](https://github.com/othmane-sbai/projet-analyse-premier-league/blob/main/dashboard.png) · [See the regression test](https://github.com/othmane-sbai/projet-analyse-premier-league/blob/main/test_analysis.py)

### [Real-Time Market Analytics](https://github.com/othmane-sbai/real-time-market-analytics)

A Java engine calculates rolling RSI and volume-weighted prices, then streams updates through Spring Boot and WebSockets to a React dashboard. The [simulation](https://github.com/othmane-sbai/real-time-market-analytics#run-locally) runs without an API key. When the optional quote feed lacks volume, the dashboard leaves VWAP blank.

## Technical skills

| Area | Tools and methods |
| --- | --- |
| Data analysis | SQL, Python, pandas, MySQL, Excel, Jupyter |
| Business intelligence | SQL Server, SSIS, SSAS Tabular, Power BI, Tableau, dimensional modeling |
| Machine learning | scikit-learn, XGBoost, PyTorch, stacking, grouped cross-validation |
| Data quality | Duplicate detection, leakage checks, reconciliation, error analysis |
| Applications | Java, Spring Boot, FastAPI, Flask, React, WebSockets |

## More projects

[Supermarket sales analysis](https://github.com/othmane-sbai/supermarket_analysis) · [Multimodal imaging research](https://github.com/othmane-sbai/multimodal-breast-imaging) · [Job Maroc](https://github.com/othmane-sbai/JOB-MAROC-main) · [Student grade management](https://github.com/othmane-sbai/gestion-des-etudiants)
