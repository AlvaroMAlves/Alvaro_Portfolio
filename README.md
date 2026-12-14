## About me

Data professional working across the whole data path: **business intelligence, data engineering and data governance**. Day to day I build dashboards and data models, write SQL, and make sure the numbers people use are documented, trustworthy and protected.

I came to data after ten years teaching Mathematics and Physics, and I hold an MBA in Data Science & Analytics (USP/ESALQ). Statistics and machine learning are part of the toolbox, not the main job.

Fully remote from Brazil (UTC-3). English: TOEFL iBT 93.

**Open to remote data and BI analyst roles in Brazil.**

[**Download my CV (PDF) →**](assets/cv/Alvaro_Martins_Alves_CV_EN.pdf){:target="_blank" rel="noopener"}

<div class="cards">
  <a class="card" href="analytics/">
    <span class="card-media"><img src="Images/card_mapa_ideb.png" alt="Map of Brazil colored by Ideb, by state"></span>
    <span class="card-title">Education quality by municipality</span>
    <span class="card-stack">Superset · PostgreSQL · Python</span>
  </a>
  <a class="card" href="#lakehouse">
    <span class="card-media"><img src="Images/card_lakehouse.png" alt="Delinquency by product, from the lakehouse dashboard"></span>
    <span class="card-title">Governed lakehouse</span>
    <span class="card-stack">Databricks · Unity Catalog · PySpark</span>
  </a>
  <a class="card" href="#platform">
    <span class="card-media"><img src="Images/card_plataforma.svg" alt="Team systems running on a shared governed platform"></span>
    <span class="card-title">Internal systems platform</span>
    <span class="card-stack">Azure · FastAPI · Entra ID</span>
  </a>
</div>

- SQL
- Python
- PySpark
- Databricks
- Unity Catalog
- Azure
- SQL Server
- Apache NiFi
- Power BI
- Superset
- Metabase
- Git
{: .tools}

---

Featured BI case
{: .eyebrow}

## Brazilian education quality by municipality (Apache Superset)

[**Read the case →**](analytics/) · [**Repository →**](https://github.com/AlvaroMAlves/superset-case)

A dashboard on public Ideb data for 5,571 municipalities, with a semantic layer of certified metrics, one row-level security rule for all state managers, and Redis caching. I built the dataset, charts, filters and access rules by hand; the environment starts ready in GitHub Codespaces.

![Ideb dashboard in Apache Superset](Images/superset_admin_charts.png)

---

Featured project
{: .eyebrow}

## Governed Lakehouse on Databricks
{: #lakehouse}

[**View the repository →**](https://github.com/AlvaroMAlves/lakehouse-governado)

A Medallion lakehouse (Bronze, Silver, Gold) for a fictional Brazilian fintech, with governance built in from the start rather than added at the end.

- **Ingestion and quality:** incremental loading with Auto Loader; bad records go to a quarantine table with the rejection reason instead of being silently dropped.
- **Privacy by design (LGPD):** personal data is classified with tags, and masks are applied *from the tags*, so a newly tagged column is protected automatically. The Gold layer holds no personal data.
- **Least privilege:** six groups, row-level security by product, and objects owned by groups, not people.
- **Proof, not trust:** lineage and audit from Unity Catalog system tables feed a governance dashboard: 100% of columns documented, 100% of personal data masked, 0 raw personal columns in Gold.

![Governance dashboard](Images/lakehouse_dashboard.png)

---

Featured work
{: .eyebrow}

## An internal systems platform where business teams build and IT governs
{: #platform}

At a manufacturing company, business areas wanted to build their own internal systems with the help of AI. The risk is obvious: fast systems that nobody reviews, secures or can maintain. I created an Azure platform that made it safe to say yes.

![How the platform works: business areas build, changes go through review and security checks before production, on a shared foundation](Images/diagrama_plataforma_en.svg)

- **A standard path for every system:** a common template (static front end, serverless Python API, Azure SQL) with corporate sign-in through Microsoft Entra ID and security checks built in.
- **Governance without slowing teams down:** delivery only through reviewed Pull Requests and automated pipelines, no direct access to production, data classification and access roles, and versioned database migrations checked before every write.
- **Access without a bottleneck:** authorization by an access table managed by IT, so adding a user never depended on the data analyst.
- **My role:** I designed and ran the platform, guided the teams and approved their Pull Requests. The business areas built their systems on it. I built one end to end myself, a sales dashboard that replaced a licensed BI tool, with the business rules rebuilt, documented and corrected.

The principle behind it: the teams build, and the platform governs.

---

## Experience

### Data & BI Analyst · Manufacturing company

February 2026 – December 2026 · Remote
{: .meta}

- Run the Azure platform that lets business teams build their own internal systems with AI assistance. The teams build; I handle architecture, code review through Pull Requests, pipelines, security and cloud cost.
- Governance for AI-assisted development: a standard template with security checks, delivery only through reviewed Pull Requests, no direct access to production, data classification and access roles.
- Migration of legacy systems and spreadsheets into the platform, including a quality-control system with a fixed deadline, with versioned database migrations checked before every write.
- Replaced a licensed BI tool with an in-house dashboard, rebuilding and documenting the business rules and fixing calculation errors along the way.

### Data Analyst · Inbrasp (Grupo Caio)

October 2024 – February 2026
{: .meta}

- Invited by my manager at Caio Induscar to be the only data analyst at Inbrasp, a company in the same group, serving every area from the board to production.
- Built the company's data warehouse on SQL Server, with ETL pipelines in Apache NiFi from the ERP, the base for the Metabase and Superset dashboards and the apps below. I also assessed the existing Power BI dashboards and migrated them to Metabase and Superset.
- **HR and Safety:** the company had no absenteeism or turnover data. I built the dashboards (absenteeism by month and day, turnover, hires, terminations, company profile) that began to guide management, and the system that calculated a monthly absenteeism-linked benefit. In safety, dashboards and a Streamlit app on a shop-floor tablet to record incidents.
- **Quality:** replaced a central nonconformity spreadsheet (100+ columns, duplicate rows, several invoices in one cell) with a relational model and a Streamlit app, with analysis by company, period and cost. Also supplier certification tracking, needed for the ISO standard.
- **Production:** OEE used to come from an ERP report extracted by hand every week, taking hours. I read it directly from the tables, refreshed once or twice a day, combining 3 or 4 sources (stoppages, defects, maintenance and costs). Also the daily production-planning dashboard, live on the ERP, and the maintenance dashboard (MTBF and MTTR).
- **Management, Purchasing and Controllership:** a monthly board dashboard consolidating every area's indicators, replacing a spreadsheet assembled from managers' inputs; purchasing by item, with and without taxes, and supplier evaluation by OTIF; materials and labor cost data in Apache Superset, with recursive queries to reproduce the ERP's item structure.

### Junior Data Analyst and Intern · Caio Induscar (Grupo Caio)

February 2023 – October 2024
{: .meta}

- Started as a data analytics intern and was hired as a junior analyst after one year.
- ETL pipelines in Apache NiFi and Metabase dashboards on Datasul and Next data, with automation of routine tasks.
- **Production planning, Logistics and Production:** the pending-stock dashboard, used daily by several areas as if it were a system; cars waiting in the yard and the location of every order. The ERP's reports did not cross-reference each other, so I queried the Progress database tables directly and structured the data in the warehouse.
- **Marketing:** the area's main dashboard and a market analysis dashboard comparing the company with competitors by segment (urban, intercity, export).
- **Project office:** supported the proof of innovation spending for the Lei do Bem tax incentive, with an ERP screen to log hours per project.
- Standard bus-body specifications built from chassis types by analyzing the last 6 months of orders, so engineering and Purchasing could buy items as soon as a chassis arrived.

---

## Other projects

### Payment Fraud Detection

[**View the repository →**](https://github.com/AlvaroMAlves/payment-fraud-detection-system)

Analysis of 3,199 card transactions to find fraud patterns (velocity attacks, high-value and night-time transactions), followed by an anti-fraud API in FastAPI that combines business rules with a risk score, with automated tests.

### Earlier work: data science

Projects from my data science studies (2021–2023):

- [**Client Segmentation**](https://github.com/AlvaroMAlves/segment_cliente) (Portuguese): RFM analysis and K-Means clustering on Google Merchandise Store data, starting from a SQL extraction.
- [**Predictive Maintenance of Machines**](https://github.com/AlvaroMAlves/Pred-Maintenance-Machine/blob/main/Predictive_Maintenance_of_Machines.ipynb): logistic regression and random forest to predict machine failure.
- [**Winning Space Race**](https://github.com/AlvaroMAlves/Winning-Space-Race): capstone of the IBM Data Science course; data collection, exploratory analysis and classification models for SpaceX launch success.

---

## Education

- **MBA in Data Science & Analytics** · University of São Paulo (USP/ESALQ) · 2022 – 2025
- **Teaching degree in Mathematics** · University of São Paulo (2007 – 2011), completed at UNIMES (2016)

---

## Teaching and writing

From 2013 to 2023 I taught Mathematics and Physics in schools in Botucatu, São Paulo, after training as a Waldorf teacher. I liked to teach mathematics through its history: complex numbers through the dispute between Tartaglia and Cardano, equations through a two-pan balance.

The idea I took from the classroom: separate what students should *discover* (the relationship, the concept) from what is *invented* and only needs practice (symbols, algorithms). It still guides how I work with data. The formula, the DAX, the SQL can be looked up or generated; understanding the context is the part that stays with us.

- **Book:** [*Redescobrindo e coinventando a matemática*](https://www.amazon.com.br/dp/B0C9XPXS57) (2022, in Portuguese). Lesson sequences on proportionality and on economics and interest for 6th grade, designed so that students discover the concepts before learning the rules.
- **Article:** [*7 lições que aprendi como professor, úteis no ambiente corporativo*](https://medium.com/@alvaromartinsalves_50832/7-li%C3%A7%C3%B5es-que-aprendi-como-professor-%C3%BAteis-no-ambiente-corporativo-77050ce7e320) (Medium, 2023, in Portuguese). Lessons from the classroom that apply to corporate work.
