---
layout: default
title: Data analytics cases
permalink: /analytics/
---

## Data cases

Three pieces of work, from dashboard to platform. The first two use public or fictional data and have a repository with the full steps. The third is professional work, so there is no public code.

---

Case
{: .eyebrow}

## Brazilian education quality by municipality (Apache Superset)
{: #superset}

[**View the repository →**](https://github.com/AlvaroMAlves/superset-case) · [**Open in GitHub Codespaces →**](https://codespaces.new/AlvaroMAlves/superset-case)

**The question:** how is basic education quality (Ideb) evolving across Brazil's 5,571 municipalities, and how can the same dashboard serve both a national view and a state manager who should only see their own states?

- **Data:** two public sources with different shapes joined on the 7-digit municipality code: INEP's Ideb spreadsheets (2005–2023, one block of columns per year, footnotes, `-` for missing values) and the IBGE localities API. About 274,000 rows after reshaping, with keys checked before loading.
- **Semantic layer:** a virtual dataset with certified metrics ("average Ideb", "% reaching the target"), so every chart uses the same rule instead of its own formula.
- **Dashboard:** KPI, evolution by stage, map, ranking by state and municipality table, with native filters and cross-filtering.
- **Row Level Security:** one rule for all state managers, reading the logged-in user and an access table. Giving access to a new manager is one row in a table. The role only reaches the dataset (least privilege), so the rule cannot be bypassed through SQL Lab.
- **Performance:** results cached in Redis for one day, since Ideb is published every two years. The cache key includes each user's RLS clause.
- **Honest caveat:** the "average Ideb" is a simple average across municipalities and school networks, not weighted by enrollment. It is good for comparison, but it does not replace the official state figure.

![Demo: the admin sees the whole country and filters the Northeast; the Southeast manager sees only their states on the same dashboard](../Images/demo_ideb_en.gif)

The same dashboard seen by a regional manager. The RLS rule restricts it to the Southeast states, with no filter applied, and the average goes from 4.77 to 4.93:

![Regional manager view](../Images/superset_regional_charts.png)

**How it was built:** I designed and built the dataset, metrics, charts, dashboard, filters and access rules by hand in Superset. The Docker setup, the data loading script and the provisioning script that rebuilds everything on startup were written with AI assistance. A free GitHub account is enough to try it in Codespaces: it starts the environment with the dashboard and test users ready.

**Tools:** Apache Superset · PostgreSQL · Redis · Python (pandas) · Docker · SQL
{: .meta}

---

Case
{: .eyebrow}

## Governed Lakehouse on Databricks
{: #lakehouse}

[**View the repository →**](https://github.com/AlvaroMAlves/lakehouse-governado)

A Medallion lakehouse (Bronze, Silver, Gold) for a fictional Brazilian fintech, with governance built in from the start rather than added at the end.

- **Ingestion and quality:** incremental loading with Auto Loader; bad records go to a quarantine table with the rejection reason instead of being silently dropped.
- **Privacy by design (LGPD):** personal data is classified with tags, and masks are applied *from the tags*, so a newly tagged column is protected automatically. The Gold layer holds no personal data.
- **Least privilege:** six groups, row-level security by product, and objects owned by groups, not people.
- **Proof, not trust:** lineage and audit from Unity Catalog system tables feed a governance dashboard: 100% of columns documented, 100% of personal data masked, 0 raw personal columns in Gold.

![Governance dashboard](../Images/lakehouse_dashboard.png)

---

Professional work
{: .eyebrow}

## An internal systems platform where business teams build and IT governs
{: #platform}

At a manufacturing company, business areas wanted to build their own internal systems with the help of AI. The risk is obvious: fast systems that nobody reviews, secures or can maintain. I created an Azure platform that made it safe to say yes.

![How the platform works: business areas build, changes go through review and security checks before production, on a shared foundation](../Images/diagrama_plataforma_en.svg)

- **A standard path for every system:** a common template (static front end, serverless Python API, Azure SQL) with corporate sign-in through Microsoft Entra ID and security checks built in.
- **Governance without slowing teams down:** delivery only through reviewed Pull Requests and automated pipelines, no direct access to production, data classification and access roles, and versioned database migrations checked before every write.
- **Access without a bottleneck:** authorization by an access table managed by IT, so adding a user never depended on the data analyst.
- **My role:** I designed and ran the platform, guided the teams and approved their Pull Requests. The business areas built their systems on it. I built one end to end myself, a sales dashboard that replaced a licensed BI tool, with the business rules rebuilt, documented and corrected.

The principle behind it: the teams build, and the platform governs.

---

[← Back to the main page](../)
