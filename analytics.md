---
layout: default
title: Data analytics cases
permalink: /analytics/
---

## Data analytics cases

Hands-on BI cases built on public data, each one answering a business question end to end: raw files, data model, metrics, dashboard and access rules. Every case has a repository with the full steps.

---

Case
{: .eyebrow}

## Brazilian education quality by municipality (Apache Superset)

[**View the repository →**](https://github.com/AlvaroMAlves/superset-case) · [**Open in GitHub Codespaces →**](https://codespaces.new/AlvaroMAlves/superset-case)

**The question:** how is basic education quality (Ideb) evolving across Brazil's 5,571 municipalities, and how can the same dashboard serve both a national view and a state manager who should only see their own states?

- **Data:** two public sources with different shapes joined on the 7-digit municipality code: INEP's Ideb spreadsheets (2005–2023, one block of columns per year, footnotes, `-` for missing values) and the IBGE localities API. About 274,000 rows after reshaping, with keys checked before loading.
- **Semantic layer:** a virtual dataset with certified metrics ("average Ideb", "% reaching the target"), so every chart uses the same rule instead of its own formula.
- **Dashboard:** KPI, evolution by stage, map, ranking by state and municipality table, with native filters and cross-filtering.
- **Row Level Security:** one rule for all state managers, reading the logged-in user and an access table. Giving access to a new manager is one row in a table. The role only reaches the dataset (least privilege), so the rule cannot be bypassed through SQL Lab.
- **Performance:** results cached in Redis for one day, since Ideb is published every two years. The cache key includes each user's RLS clause.
- **Honest caveat:** the "average Ideb" is a simple average across municipalities and school networks, not weighted by enrollment. It is good for comparison, but it does not replace the official state figure.

![National view (admin)](../Images/superset_admin_charts.png)

The same dashboard seen by a regional manager. The RLS rule restricts it to the Southeast states, with no filter applied, and the average goes from 4.77 to 4.93:

![Regional manager view](../Images/superset_regional_charts.png)

**How it was built:** I designed and built the dataset, metrics, charts, dashboard, filters and access rules by hand in Superset. The Docker setup, the data loading script and the provisioning script that rebuilds everything on startup were written with AI assistance. A free GitHub account is enough to try it in Codespaces: it starts the environment with the dashboard and test users ready.

**Tools:** Apache Superset · PostgreSQL · Redis · Python (pandas) · Docker · SQL
{: .meta}

---

[← Back to the main page](../)
