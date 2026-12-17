# Hi, I'm Othmane Sbai

**Data analyst · Business intelligence · SQL · Python**

I turn raw transaction and event records into clean tables, reliable measures and reports people can act on. I care about the step before the chart: checking row counts, reconciling totals and making sure a metric means what the dashboard says it means.

## What I work with

| Area | Tools and methods |
| --- | --- |
| SQL and data modeling | SQL Server, MySQL, star schemas, dimension and fact tables, indexing |
| BI and reporting | SSIS, SSAS Tabular measures, Power BI, Tableau, Excel |
| Analysis | Python, pandas, Jupyter, Matplotlib, seaborn |
| Data quality | Reconciliation, duplicate checks, leakage checks, row-count validation |
| Modeling | scikit-learn, XGBoost, grouped cross-validation |

## Featured BI and analytics work

### [Transaction fraud analytics](https://github.com/othmane-sbai/fraud-analytics) · SQL Server, SSIS, SSAS, Power BI

An end-to-end BI pipeline on the IEEE-CIS transaction data.

- **Warehouse:** a SQL Server star schema links transactions to card, device and location dimensions.
- **ETL:** an SSIS package loads dimensions before facts using merge joins and lookups.
- **Semantic model:** an SSAS Tabular model defines five measures: amount, transaction count, fraud count, fraud rate and average basket.
- **Scoring and review:** a Python pipeline scores transactions, and a FastAPI dashboard replays them for review.

The [validation walkthrough](https://github.com/othmane-sbai/fraud-analytics#verify-the-python-outputs) shows how to separate held-out predictions from full history before reporting precision and recall.

### [Premier League 2023–24](https://github.com/othmane-sbai/projet-analyse-premier-league) · MySQL, pandas, Tableau, Excel

I rebuilt the league table from **380 fixtures** in SQL and compared home and away performance. Manchester City finished on 91 points, two ahead of Arsenal. Arsenal's 89 points split into 47 at home and 42 away.

[View the Tableau chart](https://github.com/othmane-sbai/projet-analyse-premier-league/blob/main/dashboard.png) · [Open the Excel workbook](https://github.com/othmane-sbai/projet-analyse-premier-league/blob/main/analyse_premier_league_2324.xlsx) · [See the regression test](https://github.com/othmane-sbai/projet-analyse-premier-league/blob/main/test_analysis.py)

### [Supermarket sales analysis](https://github.com/othmane-sbai/supermarket_analysis) · MySQL, Python, Jupyter

A reproducible sales pipeline. A seeded generator creates 5,000 simulated orders. Scripts load them into MySQL, and a notebook answers three questions about monthly revenue, top products and regional differences. The README includes SQL checks that reconcile monthly totals to the table total before any chart is read.

## Machine learning and data quality

### [CAN bus intrusion detection](https://github.com/othmane-sbai/can-intrusion-detection)

I compared a random forest, XGBoost and a CNN-GRU with a stacked classifier. Entire recording sessions were kept together so the test set measured unfamiliar captures, not repeated ones.

In the saved holdout run, the stacked model reached **0.9915 macro F1** and flagged **507 of 5,711,781 normal frames**, against 860 for XGBoost. These results cover four known classes.

![False alerts on normal CAN frames in the saved holdout run. Stacked model 507, XGBoost 860, CNN-GRU 1,968 and random forest 2,957.](./can-results.svg)

[Explore the evaluation](https://github.com/othmane-sbai/can-intrusion-detection#evidence-and-results) · [Inspect the grouped training code](https://github.com/othmane-sbai/can-intrusion-detection/blob/main/src/stacking/kfold_meta_features.py)

## More projects

[Real-time market analytics](https://github.com/othmane-sbai/real-time-market-analytics) (Java, Spring Boot, React) · [Multimodal imaging research](https://github.com/othmane-sbai/multimodal-breast-imaging) (PyTorch) · [Job Maroc](https://github.com/othmane-sbai/JOB-MAROC-main) (Spring Boot, React) · [Student grade management](https://github.com/othmane-sbai/gestion-des-etudiants) (Python, Flask)
