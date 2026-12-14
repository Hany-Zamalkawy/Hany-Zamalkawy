<div align="center">

  <a href="https://hany-s-world-597716960036.europe-west2.run.app/" target="_blank">
    <img src="assets/hany-world-banner.png" width="100%" alt="Hany's World — Moustafa Hany Azab, Data & Software Engineer" />
  </a>

  <br /><br />

  <a href="https://hany-s-world-597716960036.europe-west2.run.app/" target="_blank"><img src="https://img.shields.io/badge/Portfolio-HANY'S_WORLD-10B981?style=for-the-badge&logo=googlecloud&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/moustafa-hany-azab-4550692b9/" target="_blank"><img src="https://img.shields.io/badge/LinkedIn-Moustafa_Hany_Azab-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:moustfahhany5@gmail.com"><img src="https://img.shields.io/badge/Email-moustfahhany5@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>

</div>

---

## Moustafa Hany Azab — Data & Software Engineer

Data & Software Engineer based in Alexandria, Egypt, designing reliable data warehouses, automated ETL/ELT pipelines, modular Python backends, and full-stack web systems. Experienced across the full lifecycle from unstructured data ingestion and dimensional modeling (`dbt`, `Airflow`, `PostgreSQL/pgvector`) to production APIs (`FastAPI`, `Docker`) and responsive `React / TypeScript` interfaces.

- **Education:** B.Sc. in Business Information Systems (BIS) — Higher Institute for Computer & Information Systems, Alexandria
- **Data Engineering:** Digital Egypt Pioneers Initiative (**DEPI**) · Database Fundamentals (**ITI**)
- **Data Science & Applied ML:** **GCI World** Fellowship (Credit Risk & Customer Churn Modeling)
- **Software & Backend Engineering:** **FlyRank AI** (Backend Engineering Intern) · **NTI** Python Summer Internship (**Team Lead**)
- **Certifications:** Anthropic (**Claude API**, **Model Context Protocol (MCP)**, **Agentic Workflows**) · **IBM** Full-Stack & NLP Developer Track

---

## Architectural Spotlight — Bawsalat Al-Adl (`بوصلة العدل`)

**[Bawsalat Al-Adl (`بوصلة العدل`) — Egyptian Legal Data Warehouse & Grounded RAG Platform](https://github.com/Hany-Zamalkawy/bawsalat-al-adl-legal-data-platform)**  
End-to-end legislative data platform resolving statutory amendment history, Official Gazette Arabic PDF encoding defects, and point-in-time legal currentness.

- **Medallion Ingestion & Arabic NLP:** Retry-hardened scrapers, visual-order Official Gazette Arabic glyph decoding, Tesseract OCR fallback, ordinal/mokarrar article parser, and `SHA-256` deterministic deduplication.
- **Dimensional Warehouse (`dbt` + `PostgreSQL 16`):** Star-schema marts (`wh_staging` → `wh_intermediate` → `wh_marts`) and **SCD Type 2** effective-date windows enforced by 25+ schema & singular SQL invariant tests orchestrated via **Apache Airflow**.
- **Modular `FastAPI` & Hybrid RAG:** Connection-pooled REST service combining normalized Arabic full-text/trigram search with `pgvector` HNSW embeddings via **Reciprocal Rank Fusion (RRF)**, citation-grounded generation, sliding-window rate limiting, and `HMAC`-protected editorial verification.
- **Production Frontend & Quality Gate:** 11-screen Arabic **React 18 + Vite RTL** research workbench, containerized with **Docker Compose & Nginx**, verified by **49 Pytest** tests in **GitHub Actions CI/CD**.

**[Platform Repository](https://github.com/Hany-Zamalkawy/bawsalat-al-adl-legal-data-platform)** · **[Architecture Docs](https://github.com/Hany-Zamalkawy/bawsalat-al-adl-legal-data-platform/blob/main/docs/ARCHITECTURE.md)** · **[Companion Ingestion Pipeline](https://github.com/Hany-Zamalkawy/mizan-egyptian-laws-pipeline)**

---

## Engineering Portfolio

### Full-Stack & Backend Systems

| Project | Engineering Summary | Stack | Links |
| :--- | :--- | :--- | :---: |
| **FarmFlow** | Direct farm-to-consumer commerce and inventory platform led as NTI Team Lead with relational persistence and order workflows. | `Python` `TypeScript` `SQL` | [Source](https://github.com/Hany-Zamalkawy/Fram_Flow_NTI_Summer_Intership_Project) · [Live](https://hany-zamalkawy.github.io/Fram_Flow_NTI_Summer_Intership_Project/) |
| **HANY'S WORLD V2** | Interactive engineering portfolio built with React, TypeScript, Tailwind CSS, and Framer Motion; containerized and deployed on Google Cloud Run. | `React` `TypeScript` `Tailwind` `Cloud Run` | [Source](https://github.com/Hany-Zamalkawy/Hanys-World-V2-Portfolio) · [Live](https://hany-s-world-597716960036.europe-west2.run.app/) |
| **Task & Auth Microservices** | Production-style RESTful CRUD and authentication services with FastAPI, PostgreSQL, Docker Compose, route guards, and OpenAPI specs. | `FastAPI` `PostgreSQL` `Docker` `Auth` | [Postgres API](https://github.com/Hany-Zamalkawy/flyrank-internship-task-api-postgres-docker) · [FastAPI CRUD](https://github.com/Hany-Zamalkawy/task-api-fastapi-flyrank-internship) · [Auth Guard](https://github.com/Hany-Zamalkawy/flyrank-auth-login-protect) |
| **ATELIER VELIN** | Zero-dependency bilingual (RTL/LTR) editorial web flagship built with modular ES6 architecture and CSS `@layer` design tokens. | `HTML5` `CSS @layer` `ES6 Modules` | [Source](https://github.com/Hany-Zamalkawy/atelier-velin-Landing-Page-) · [Live](https://hany-zamalkawy.github.io/atelier-velin-Landing-Page-/) |
| **Watson NLP & Express/Redux Apps** | Flask emotion-detection NLP service, JWT-authenticated Node.js/Express book review API, and Redux Toolkit e-commerce cart. | `Flask` `Express.js` `React` `Redux` | [Watson NLP](https://github.com/Hany-Zamalkawy/oaqjp-final-project-emb-ai) · [Express API](https://github.com/Hany-Zamalkawy/ibm-developer-skills-network-expressBookReview.) · [Redux Store](https://github.com/Hany-Zamalkawy/paradise-nursery-shopping-cart) |

### Data Engineering, Analytics & Machine Learning

| Project | Engineering Summary | Stack | Links |
| :--- | :--- | :--- | :---: |
| **Automated Python ETL & SQL Pipeline (DEPI)** | End-to-end extraction, cleaning, Pandas/NumPy transformation, SQL database loading, and diagnostic visualization. | `Python` `Pandas` `NumPy` `SQL` `Matplotlib` | [Source](https://github.com/Hany-Zamalkawy/DEPI-Mini-Project-6-Python-Data-Analysis-and-Visualization) |
| **Retail Profitability Star-Schema Warehouse (DEPI)** | Normalized star-schema modeling and analytical SQL queries evaluating margins, discounts, and regional KPIs. | `SQL` `SQLite` `Star Schema` | [Source](https://github.com/Hany-Zamalkawy/DEPI-Mini-Project-5-SQL-Superstore-Analysis) |
| **Video Stream Partitioning & Frame Extraction (DEPI)** | Automated OpenCV & `yt-dlp` pipeline segmenting long-form video into temporal quartiles with annotated frame sampling. | `Python` `OpenCV` `yt-dlp` `Colab` | [Source](https://github.com/Hany-Zamalkawy/-DEPI_Python-Mega-project-Video-Sampling-Frame-Extraction) |
| **Telecom Churn Modeling & Retention ROI** | Gradient-boosted churn prediction (`XGBoost`) paired with a quantified customer-retention pilot strategy. | `Python` `XGBoost` `Scikit-learn` `Jupyter` | [Model & Proposal](https://github.com/Hany-Zamalkawy/telecom-churn-proposal) · [Report](https://github.com/Hany-Zamalkawy/GCI-World-2026-September-Home-Final-Assignment) |
| **Home Credit Default Risk Pipeline** | Reproducible `CatBoost` credit-risk training, cross-validation, and 61,500-record scoring pipeline. | `Python` `CatBoost` `Pandas` | [Pipeline](https://github.com/Hany-Zamalkawy/GCI-world-2026-september-home-credit-risk-competition) · [Submission](https://github.com/Hany-Zamalkawy/home-credit-risk-improved-submission) |

---

## Technical Stack

| Domain | Technologies & Tooling |
| :--- | :--- |
| **Data Engineering & Warehousing** | ![Python](https://img.shields.io/badge/Python-0D1117?style=flat-square&logo=python&logoColor=10B981) ![SQL](https://img.shields.io/badge/SQL-0D1117?style=flat-square&logo=postgresql&logoColor=10B981) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL_16-0D1117?style=flat-square&logo=postgresql&logoColor=10B981) ![pgvector](https://img.shields.io/badge/pgvector-0D1117?style=flat-square&logo=postgresql&logoColor=10B981) ![dbt](https://img.shields.io/badge/dbt-0D1117?style=flat-square&logo=dbt&logoColor=10B981) ![Apache Airflow](https://img.shields.io/badge/Apache_Airflow-0D1117?style=flat-square&logo=apacheairflow&logoColor=10B981) ![Star Schema & SCD2](https://img.shields.io/badge/Star_Schema_%26_SCD2-0D1117?style=flat-square&logo=databricks&logoColor=10B981) ![Pandas](https://img.shields.io/badge/Pandas-0D1117?style=flat-square&logo=pandas&logoColor=10B981) ![NumPy](https://img.shields.io/badge/NumPy-0D1117?style=flat-square&logo=numpy&logoColor=10B981) ![GCS](https://img.shields.io/badge/Google_Cloud_Storage-0D1117?style=flat-square&logo=googlecloudstorage&logoColor=10B981) ![Tesseract OCR](https://img.shields.io/badge/Tesseract_OCR-0D1117?style=flat-square&logo=selenium&logoColor=10B981) |
| **AI, Search & Machine Learning** | ![Hybrid RAG](https://img.shields.io/badge/Hybrid_Search_%26_RAG-0D1117?style=flat-square&logo=langchain&logoColor=10B981) ![OpenAI](https://img.shields.io/badge/OpenAI_API-0D1117?style=flat-square&logo=openai&logoColor=10B981) ![Claude](https://img.shields.io/badge/Claude_API_%26_MCP-0D1117?style=flat-square&logo=anthropic&logoColor=10B981) ![XGBoost](https://img.shields.io/badge/XGBoost-0D1117?style=flat-square&logo=python&logoColor=10B981) ![CatBoost](https://img.shields.io/badge/CatBoost-0D1117?style=flat-square&logo=python&logoColor=10B981) ![Scikit-Learn](https://img.shields.io/badge/Scikit--learn-0D1117?style=flat-square&logo=scikitlearn&logoColor=10B981) ![OpenCV](https://img.shields.io/badge/OpenCV-0D1117?style=flat-square&logo=opencv&logoColor=10B981) ![Matplotlib](https://img.shields.io/badge/Matplotlib-0D1117?style=flat-square&logo=plotly&logoColor=10B981) ![Jupyter](https://img.shields.io/badge/Jupyter-0D1117?style=flat-square&logo=jupyter&logoColor=10B981) |
| **Backend & Quality Engineering** | ![FastAPI](https://img.shields.io/badge/FastAPI-0D1117?style=flat-square&logo=fastapi&logoColor=10B981) ![Pydantic](https://img.shields.io/badge/Pydantic_v2-0D1117?style=flat-square&logo=pydantic&logoColor=10B981) ![Django](https://img.shields.io/badge/Django-0D1117?style=flat-square&logo=django&logoColor=10B981) ![Flask](https://img.shields.io/badge/Flask-0D1117?style=flat-square&logo=flask&logoColor=10B981) ![Node.js](https://img.shields.io/badge/Node.js-0D1117?style=flat-square&logo=nodedotjs&logoColor=10B981) ![Express](https://img.shields.io/badge/Express.js-0D1117?style=flat-square&logo=express&logoColor=10B981) ![Pytest](https://img.shields.io/badge/Pytest-0D1117?style=flat-square&logo=pytest&logoColor=10B981) ![Ruff](https://img.shields.io/badge/Ruff-0D1117?style=flat-square&logo=ruff&logoColor=10B981) ![n8n](https://img.shields.io/badge/n8n-0D1117?style=flat-square&logo=n8n&logoColor=10B981) |
| **Frontend & UI Architecture** | ![React](https://img.shields.io/badge/React_18-0D1117?style=flat-square&logo=react&logoColor=10B981) ![Next.js](https://img.shields.io/badge/Next.js-0D1117?style=flat-square&logo=nextdotjs&logoColor=10B981) ![TypeScript](https://img.shields.io/badge/TypeScript-0D1117?style=flat-square&logo=typescript&logoColor=10B981) ![JavaScript](https://img.shields.io/badge/JavaScript-0D1117?style=flat-square&logo=javascript&logoColor=10B981) ![Redux](https://img.shields.io/badge/Redux_Toolkit-0D1117?style=flat-square&logo=redux&logoColor=10B981) ![Vite](https://img.shields.io/badge/Vite-0D1117?style=flat-square&logo=vite&logoColor=10B981) ![Tailwind](https://img.shields.io/badge/Tailwind_CSS-0D1117?style=flat-square&logo=tailwindcss&logoColor=10B981) ![RTL Design](https://img.shields.io/badge/RTL_Design_Systems-0D1117?style=flat-square&logo=css3&logoColor=10B981) |
| **Cloud, Containers & DevOps** | ![Docker](https://img.shields.io/badge/Docker_%26_Compose-0D1117?style=flat-square&logo=docker&logoColor=10B981) ![Nginx](https://img.shields.io/badge/Nginx-0D1117?style=flat-square&logo=nginx&logoColor=10B981) ![GCP](https://img.shields.io/badge/Google_Cloud_Run-0D1117?style=flat-square&logo=googlecloud&logoColor=10B981) ![Azure](https://img.shields.io/badge/Microsoft_Azure-0D1117?style=flat-square&logo=microsoftazure&logoColor=10B981) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-0D1117?style=flat-square&logo=githubactions&logoColor=10B981) ![Git](https://img.shields.io/badge/Git-0D1117?style=flat-square&logo=git&logoColor=10B981) ![Linux & PowerShell](https://img.shields.io/badge/Linux_%26_PowerShell-0D1117?style=flat-square&logo=gnubash&logoColor=10B981) |

---

## GitHub Analytics

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Hany-Zamalkawy&show_icons=true&title_color=10B981&icon_color=10B981&text_color=E6EDF3&bg_color=0D1117&hide_border=true" alt="GitHub Stats" height="170" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Hany-Zamalkawy&layout=compact&title_color=10B981&text_color=E6EDF3&bg_color=0D1117&hide_border=true" alt="Top Languages" height="170" />
</div>

---

<div align="center">
  <sub><i>"Never give up, get up & complete."</i></sub>
</div>
