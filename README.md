## About me

Data professional working across the whole data path: **business intelligence, data engineering and data governance**. Day to day I build dashboards and data models, write SQL, and make sure the numbers people use are documented, trustworthy and protected.

I hold an MBA in Data Science & Analytics (USP/Esalq), so statistics and machine learning are part of the toolbox, not the main job.

- SQL
- Python
- PySpark
- Databricks
- Unity Catalog
- Power BI
- Metabase
- Git
{: .tools}

---

Featured project
{: .eyebrow}

## Governed Lakehouse on Databricks

[**View the repository →**](https://github.com/AlvaroMAlves/lakehouse-governado)

A Medallion lakehouse (Bronze, Silver, Gold) for a fictional Brazilian fintech, with governance built in from the start rather than added at the end.

- **Ingestion and quality:** incremental loading with Auto Loader; bad records go to a quarantine table with the rejection reason instead of being silently dropped.
- **Privacy by design (LGPD):** personal data is classified with tags, and masks are applied *from the tags*, so a newly tagged column is protected automatically. The Gold layer holds no personal data.
- **Least privilege:** six groups, row-level security by product, and objects owned by groups, not people.
- **Proof, not trust:** lineage and audit from Unity Catalog system tables feed a governance dashboard: 100% of columns documented, 100% of personal data masked, 0 raw personal columns in Gold.

![Governance dashboard](Images/lakehouse_dashboard.png)

---

## Payment Fraud Detection

[**View the repository →**](https://github.com/AlvaroMAlves/payment-fraud-detection-system)

Analysis of 3,199 card transactions to find fraud patterns (velocity attacks, high-value and night-time transactions), followed by an anti-fraud API in FastAPI that combines business rules with a risk score, with automated tests.

---

## Earlier work: data science

Projects from my data science studies (2021–2023):

- [**Client Segmentation**](https://github.com/AlvaroMAlves/segment_cliente) (Portuguese): RFM analysis and K-Means clustering on Google Merchandise Store data, starting from a SQL extraction.
- [**Predictive Maintenance of Machines**](https://github.com/AlvaroMAlves/Pred-Maintenance-Machine/blob/main/Predictive_Maintenance_of_Machines.ipynb): logistic regression and random forest to predict machine failure.
- [**Winning Space Race**](https://github.com/AlvaroMAlves/Winning-Space-Race): capstone of the IBM Data Science course; data collection, exploratory analysis and classification models for SpaceX launch success.
