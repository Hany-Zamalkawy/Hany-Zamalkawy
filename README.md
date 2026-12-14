<div align="center">

  <a href="https://hany-s-world-597716960036.europe-west2.run.app/" target="_blank">
    <img src="assets/hany-world-banner.png" width="100%" alt="Hany's World — Moustafa Hany Azab, Data & Software Engineer" />
  </a>

  <br /><br />

  <a href="https://hany-s-world-597716960036.europe-west2.run.app/" target="_blank"><img src="https://img.shields.io/badge/Portfolio-HANY'S_WORLD-10B981?style=for-the-badge&logo=googlecloud&logoColor=white" alt="Portfolio" /></a>
  <a href="https://moustafa-azab-flyrank-aivercelapp.vercel.app" target="_blank"><img src="https://img.shields.io/badge/AI_Portfolio-FLYRANK_AI-0D1117?style=for-the-badge&logo=vercel&logoColor=10B981" alt="FlyRank AI Portfolio" /></a>
  <a href="https://www.linkedin.com/in/moustafa-hany-azab-4550692b9/" target="_blank"><img src="https://img.shields.io/badge/LinkedIn-Moustafa_Hany_Azab-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:moustfahhany5@gmail.com"><img src="https://img.shields.io/badge/Email-moustfahhany5@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>

</div>

---

## About Me

I am a **Data & Software Engineer** based in Alexandria, Egypt, focused on architecting **Medallion Data Warehouses (`Airflow`, `dbt`, `PostgreSQL/pgvector`, `SCD Type 2`)**, **Modular Python/FastAPI Backends & Source-Grounded RAG Systems**, and **Production Full-Stack Platforms (`React`, `TypeScript`, `Docker`, `Cloud Run`)**.

**Education:** B.Sc. in Business Information Systems (BIS) at the Higher Institute for Computer and Information Systems, Abu Qir, Alexandria.

**Industry Programs & Certifications:**

- **Data Engineering Track** — Digital Egypt Pioneers Initiative (**DEPI**): Architected end-to-end legislative data warehouses, SQL star schemas, and Python ETL pipelines.
- **Data Science & ML Internship** — **GCI World (September 2026 Cohort)**: Built reproducible risk-scoring and customer-churn ML pipelines (`CatBoost`, `XGBoost`).
- **Backend AI Engineering Intern** — **FlyRank AI**: Delivered 42 production Python, FastAPI, PostgreSQL/Docker, and AI/ETL engineering deliverables.
- **Python Summer Internship (Team Lead)** — National Telecommunication Institute (**NTI**): Led full-stack engineering and deployment of *FarmFlow*.
- **Database Fundamentals** — Information Technology Institute (**ITI**).
- **AI & Full-Stack Certifications:** Anthropic (**Claude API**, **Model Context Protocol (MCP)**, **Agent Workflows**) & IBM Developer Skills Network (**Python/Flask Watson NLP**, **Node.js/Express**, **React/Redux**).

---

## Core Engineering Competencies

- **Data Engineering & Warehousing:** Medallion Architecture (Bronze/Silver/Gold), Dimensional Star Schemas, **SCD Type 2** effective-date windows, **Apache Airflow** DAG orchestration, **dbt** transformations with automated contract & business-invariant tests, `SHA-256` content lineage, and Arabic PDF/OCR text extraction (including Official Gazette visual-order glyph decoding).
- **Backend & AI Systems Engineering:** Clean layered **FastAPI** services (`ThreadedConnectionPool`, Pydantic v2, sliding-window rate limiting, `HMAC` & `JWT` authentication, structured `X-Request-ID` JSON logging), and **Hybrid Lexical + `pgvector` HNSW Search (`Reciprocal Rank Fusion`)** with citation-enforced **Grounded RAG**.
- **Full-Stack, Cloud & DevOps:** Accessible bilingual/RTL **React 18 & TypeScript** web platforms, containerized multi-service stacks (**Docker Compose**, **Nginx**), automated **Pytest & Ruff** CI/CD pipelines (**GitHub Actions**), and cloud deployments on **Google Cloud (Cloud Run, GCS)** and **Vercel**.

---

## Flagship Engineering Systems

| System | Engineering Architecture & Impact | Stack | Links |
| :--- | :--- | :--- | :---: |
| **Mizan v2.0 — Bawsalat Al-Adl (`بوصلة العدل`)** | End-to-end Egyptian Legal Data Warehouse & Intelligence Platform. Unifies Medallion scraping/OCR and Official Gazette visual-order Arabic PDF decoding with **PostgreSQL 16 + pgvector**, **dbt** star-schema & **SCD Type 2** point-in-time version resolution, **Airflow** DAGs, modular **FastAPI** hybrid RRF search & grounded RAG, an 11-view **React 18 RTL** workbench, and 49 **Pytest** + **dbt** invariant tests in CI/CD. | `Python` `PostgreSQL` `pgvector` `dbt` `Airflow` `FastAPI` `React 18` `Docker` | [Platform Repo](https://github.com/Hany-Zamalkawy/mizan-egyptian-laws) · [Docs](https://hany-zamalkawy.github.io/mizan-egyptian-laws/) · [ETL Pipeline](https://github.com/Hany-Zamalkawy/mizan-egyptian-laws-pipeline) |
| **FarmFlow (NTI Team Lead)** | Full-stack farm-to-consumer e-commerce and inventory management platform built and deployed as Team Lead with relational data persistence and automated order workflows. | `Python` `TypeScript` `SQL` | [Repo](https://github.com/Hany-Zamalkawy/Fram_Flow_NTI_Summer_Intership_Project) · [Live](https://hany-zamalkawy.github.io/Fram_Flow_NTI_Summer_Intership_Project/) |
| **HANY'S WORLD V2** | Containerized interactive engineering portfolio built with React, TypeScript, Tailwind CSS, and Framer Motion, deployed on Google Cloud Run alongside the FlyRank AI deliverables portal. | `React` `TypeScript` `Tailwind CSS` `Docker` `Cloud Run` | [V2 Repo](https://github.com/Hany-Zamalkawy/Hanys-World-V2-Portfolio) · [Live](https://hany-s-world-597716960036.europe-west2.run.app/) · [FlyRank Portal](https://moustafa-azab-flyrank-aivercelapp.vercel.app) |
| **FlyRank Backend Microservices** | Containerized RESTful CRUD and authentication microservices featuring FastAPI, PostgreSQL persistence, Docker Compose, login protection guards, and OpenAPI/Swagger documentation. | `FastAPI` `PostgreSQL` `Docker` `JWT / Auth` | [Postgres API](https://github.com/Hany-Zamalkawy/flyrank-internship-task-api-postgres-docker) · [FastAPI CRUD](https://github.com/Hany-Zamalkawy/task-api-fastapi-flyrank-internship) · [Auth Guard](https://github.com/Hany-Zamalkawy/flyrank-auth-login-protect) |

---

## Data Engineering, Analytics & Machine Learning Projects

| Project | Description | Stack | Links |
| :--- | :--- | :--- | :---: |
| **DEPI Mega Project — Video Sampling & Frame Extraction** | Automated Python pipeline in Google Colab that downloads and inspects long-form video streams, partitions them into four equal temporal quarters, and extracts frame-number-labeled representative images. | `Python` `OpenCV` `yt-dlp` `Google Colab` | [Repo](https://github.com/Hany-Zamalkawy/-DEPI_Python-Mega-project-Video-Sampling-Frame-Extraction) |
| **DEPI Mini Project 6 — Python ETL, Analysis & Visualization** | Automated Python data engineering ETL workflow extracting, cleaning, and transforming datasets with Pandas/NumPy, loading into SQL databases, and generating analytical visualizations. | `Python` `Pandas` `NumPy` `Matplotlib` `SQL` | [Repo](https://github.com/Hany-Zamalkawy/DEPI-Mini-Project-6-Python-Data-Analysis-and-Visualization) |
| **DEPI Mini Project 5 — Retail Sales Star-Schema Analysis** | Normalized star-schema data modeling and SQL profitability, discount-impact, and KPI reporting on the Central Superstore dataset. | `SQL` `SQLite` `Star Schema` | [Repo](https://github.com/Hany-Zamalkawy/DEPI-Mini-Project-5-SQL-Superstore-Analysis) |
| **Telecom Customer Churn Prediction & Retention Strategy** | End-to-end churn risk modeling with **XGBoost** paired with an ROI-measured targeted customer-retention pilot proposal (GCI World 2026 final assignment). | `Python` `XGBoost` `Scikit-learn` `Jupyter` | [XGBoost Proposal](https://github.com/Hany-Zamalkawy/telecom-churn-proposal) · [Final Assignment](https://github.com/Hany-Zamalkawy/GCI-World-2026-September-Home-Final-Assignment) |
| **Home Credit Default Risk ML Pipeline** | Reproducible credit-default risk training pipeline using **CatBoost**, validation metrics, and a 61,500-record competition-ready submission generator. | `Python` `CatBoost` `Pandas` `ML Pipeline` | [Training Pipeline](https://github.com/Hany-Zamalkawy/GCI-world-2026-september-home-credit-risk-competition) · [Submission](https://github.com/Hany-Zamalkawy/home-credit-risk-improved-submission) |

---

## AI, Backend & Modern Web Applications

| Project | Description | Stack | Links |
| :--- | :--- | :--- | :---: |
| **AI Emotion Detection Web App** | Python & Flask NLP web application integrating IBM Watson NLP Emotion Detection with unit test coverage and structured error handling. | `Python` `Flask` `Watson NLP` | [Repo](https://github.com/Hany-Zamalkawy/oaqjp-final-project-emb-ai) |
| **Express Book Review REST Service** | Node.js & Express backend service with JWT session authentication and asynchronous book review management endpoints. | `Node.js` `Express.js` `JWT` | [Repo](https://github.com/Hany-Zamalkawy/ibm-developer-skills-network-expressBookReview.) |
| **Paradise Nursery E-Commerce** | Single-page React storefront powered by Redux Toolkit state management, dynamic cart subtotals, and smart action-locking. | `React` `Redux Toolkit` `JavaScript` | [Repo](https://github.com/Hany-Zamalkawy/paradise-nursery-shopping-cart) |
| **ATELIER VELIN** | Luxury editorial landing page built with modular ES6 JavaScript, CSS `@layer` design tokens, native RTL/LTR bilingual switching, and zero runtime dependencies. | `HTML5` `CSS @layer` `ES6 Modules` | [Repo](https://github.com/Hany-Zamalkawy/atelier-velin-Landing-Page-) · [Live](https://hany-zamalkawy.github.io/atelier-velin-Landing-Page-/) |
| **VOLT Sports · Artisan Table · Leon Agency** | Sports performance analytics dashboard, interactive restaurant menu & reservation app, and digital studio showcase. | `HTML5` `CSS3` `JavaScript` | [VOLT Sports](https://hany-zamalkawy.github.io/-VOLT-Sports/) · [Artisan Table](https://hany-zamalkawy.github.io/restaurant_Artisan_Table/) · [Leon Agency](https://hany-zamalkawy.github.io/Leon-Agency/) |

---

## Tech Stack

**Data Engineering, Warehousing & Databases**

![Python](https://img.shields.io/badge/Python-0D1117?style=flat-square&logo=python&logoColor=10B981)
![SQL](https://img.shields.io/badge/SQL-0D1117?style=flat-square&logo=postgresql&logoColor=10B981)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL_16-0D1117?style=flat-square&logo=postgresql&logoColor=10B981)
![pgvector](https://img.shields.io/badge/pgvector_HNSW-0D1117?style=flat-square&logo=postgresql&logoColor=10B981)
![dbt](https://img.shields.io/badge/dbt-0D1117?style=flat-square&logo=dbt&logoColor=10B981)
![Apache Airflow](https://img.shields.io/badge/Apache_Airflow-0D1117?style=flat-square&logo=apacheairflow&logoColor=10B981)
![Medallion & SCD2](https://img.shields.io/badge/Medallion_%26_SCD2-0D1117?style=flat-square&logo=databricks&logoColor=10B981)
![Pandas](https://img.shields.io/badge/Pandas-0D1117?style=flat-square&logo=pandas&logoColor=10B981)
![NumPy](https://img.shields.io/badge/NumPy-0D1117?style=flat-square&logo=numpy&logoColor=10B981)
![GCS](https://img.shields.io/badge/Google_Cloud_Storage-0D1117?style=flat-square&logo=googlecloudstorage&logoColor=10B981)
![MySQL](https://img.shields.io/badge/MySQL-0D1117?style=flat-square&logo=mysql&logoColor=10B981)
![SQLite](https://img.shields.io/badge/SQLite-0D1117?style=flat-square&logo=sqlite&logoColor=10B981)
![OCR](https://img.shields.io/badge/Web_Scraping_%26_Tesseract_OCR-0D1117?style=flat-square&logo=selenium&logoColor=10B981)

**Machine Learning, RAG & AI Engineering**

![Hybrid RAG](https://img.shields.io/badge/Hybrid_Search_%26_RAG_(RRF)-0D1117?style=flat-square&logo=langchain&logoColor=10B981)
![OpenAI](https://img.shields.io/badge/OpenAI_API-0D1117?style=flat-square&logo=openai&logoColor=10B981)
![Claude](https://img.shields.io/badge/Claude_API_%26_MCP-0D1117?style=flat-square&logo=anthropic&logoColor=10B981)
![XGBoost](https://img.shields.io/badge/XGBoost-0D1117?style=flat-square&logo=python&logoColor=10B981)
![CatBoost](https://img.shields.io/badge/CatBoost-0D1117?style=flat-square&logo=python&logoColor=10B981)
![Scikit-Learn](https://img.shields.io/badge/Scikit--learn-0D1117?style=flat-square&logo=scikitlearn&logoColor=10B981)
![OpenCV](https://img.shields.io/badge/OpenCV-0D1117?style=flat-square&logo=opencv&logoColor=10B981)
![Matplotlib](https://img.shields.io/badge/Matplotlib-0D1117?style=flat-square&logo=plotly&logoColor=10B981)
![Jupyter](https://img.shields.io/badge/Jupyter_%26_Colab-0D1117?style=flat-square&logo=jupyter&logoColor=10B981)

**Backend, Architecture & Testing**

![FastAPI](https://img.shields.io/badge/FastAPI-0D1117?style=flat-square&logo=fastapi&logoColor=10B981)
![Pydantic](https://img.shields.io/badge/Pydantic_v2-0D1117?style=flat-square&logo=pydantic&logoColor=10B981)
![Django](https://img.shields.io/badge/Django-0D1117?style=flat-square&logo=django&logoColor=10B981)
![Flask](https://img.shields.io/badge/Flask-0D1117?style=flat-square&logo=flask&logoColor=10B981)
![Node.js](https://img.shields.io/badge/Node.js-0D1117?style=flat-square&logo=nodedotjs&logoColor=10B981)
![Express](https://img.shields.io/badge/Express.js-0D1117?style=flat-square&logo=express&logoColor=10B981)
![Pytest](https://img.shields.io/badge/Pytest-0D1117?style=flat-square&logo=pytest&logoColor=10B981)
![Ruff](https://img.shields.io/badge/Ruff-0D1117?style=flat-square&logo=ruff&logoColor=10B981)
![n8n](https://img.shields.io/badge/n8n-0D1117?style=flat-square&logo=n8n&logoColor=10B981)
![Make](https://img.shields.io/badge/Make-0D1117?style=flat-square&logo=make&logoColor=10B981)
![Zapier](https://img.shields.io/badge/Zapier-0D1117?style=flat-square&logo=zapier&logoColor=10B981)

**Frontend & Design Systems**

![React](https://img.shields.io/badge/React_18-0D1117?style=flat-square&logo=react&logoColor=10B981)
![Next.js](https://img.shields.io/badge/Next.js-0D1117?style=flat-square&logo=nextdotjs&logoColor=10B981)
![TypeScript](https://img.shields.io/badge/TypeScript-0D1117?style=flat-square&logo=typescript&logoColor=10B981)
![JavaScript](https://img.shields.io/badge/JavaScript-0D1117?style=flat-square&logo=javascript&logoColor=10B981)
![Redux](https://img.shields.io/badge/Redux_Toolkit-0D1117?style=flat-square&logo=redux&logoColor=10B981)
![Vite](https://img.shields.io/badge/Vite-0D1117?style=flat-square&logo=vite&logoColor=10B981)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-0D1117?style=flat-square&logo=tailwindcss&logoColor=10B981)
![RTL Design](https://img.shields.io/badge/RTL_Design_Systems-0D1117?style=flat-square&logo=css3&logoColor=10B981)
![HTML5](https://img.shields.io/badge/HTML5-0D1117?style=flat-square&logo=html5&logoColor=10B981)

**Cloud, Containers & DevOps**

![Docker](https://img.shields.io/badge/Docker_%26_Compose-0D1117?style=flat-square&logo=docker&logoColor=10B981)
![Nginx](https://img.shields.io/badge/Nginx-0D1117?style=flat-square&logo=nginx&logoColor=10B981)
![GCP](https://img.shields.io/badge/Google_Cloud_Run-0D1117?style=flat-square&logo=googlecloud&logoColor=10B981)
![Azure](https://img.shields.io/badge/Microsoft_Azure-0D1117?style=flat-square&logo=microsoftazure&logoColor=10B981)
![Vercel](https://img.shields.io/badge/Vercel-0D1117?style=flat-square&logo=vercel&logoColor=10B981)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions_CI%2FCD-0D1117?style=flat-square&logo=githubactions&logoColor=10B981)
![Git](https://img.shields.io/badge/Git-0D1117?style=flat-square&logo=git&logoColor=10B981)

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
