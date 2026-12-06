<h1 align="center">Hi, I'm Nikhil 👋</h1>

<p align="center">
  <b>Backend & Data Engineer</b> · Python · Django · FastAPI · PySpark · dbt · Kafka · Airflow
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&pause=1000&center=true&vCenter=true&width=640&lines=I+build+backends+that+don't+lose+money;and+data+pipelines+that+don't+lose+rows.;Ledgers+%C2%B7+Lakehouses+%C2%B7+Streaming+%C2%B7+APIs" alt="Typing SVG" />
</p>

---

### 🧭 What I work on

- **Correct backends.** Double-entry ledgers, idempotent payment flows, row-level locking, and concurrency tests that prove there are no double bookings or overdrafts.
- **Data pipelines end to end.** Ingestion (APIs, Kafka), processing (PySpark), modelling and tests (dbt), orchestration (Airflow), and the dashboards people actually read.
- **Async systems.** Celery workers and schedulers, background reconciliation jobs, and alerting.

---

### 🚀 Featured projects

#### 📊 Data engineering

| Project | What it is | Stack |
|---|---|---|
| [**GitPulse Lakehouse**](https://github.com/Nik719/GitPulse-Lakehouse) | A local lakehouse over a month of GH Archive data (100M+ public GitHub events): Spark to partitioned Parquet, dbt marts on DuckDB, with benchmarks of how much the layout speeds up queries. | PySpark · Parquet · dbt · DuckDB · Docker |
| [**AirAware India**](https://github.com/Nik719/AirAware-India) | Hourly air-quality pipeline for 20 Indian cities. It sends a Telegram alert when a city reaches *Severe* on the National AQI. Backfilled 2.3M rows; 11 dbt models and 62 data tests. | Kafka · S3 · Postgres · Airflow · dbt · Grafana |
| [**MarketPulse India**](https://github.com/Nik719/MarketPulse-India) | Data platform for Nifty 50 companies: five ingestion pipelines for market, financial, corporate-action, news and macro data, modelled into a BigQuery star schema. | Airflow · Kafka · GCS · BigQuery · dbt |

#### ⚙️ Backend systems

| Project | What it is | Stack |
|---|---|---|
| [**Grade Wallet Ledger**](https://github.com/Nik719/Grade-Wallet-Ledger) | Digital wallet core with strict double-entry bookkeeping, immutable entries enforced by DB triggers, idempotency keys, and a nightly self-auditing reconciler. Tested with 100 concurrent requests against one wallet: zero overdrafts. | Python · PostgreSQL |
| [**High-Concurrency Booking Engine**](https://github.com/Nik719/High-Concurrency-Booking-Engine) | Movie-ticketing backend built to prevent double-booking: timed seat holds, idempotent payment webhooks, and a normalised (BCNF) schema. | MySQL · Redis · Docker |
| [**SubLedger**](https://github.com/Nik719/SubLedger---SaaS-Subscription-Billing-System) | SaaS subscription billing covering plans, subscriptions, invoices and payments, plus an append-only financial ledger, in a layered architecture with a consistent error envelope. | FastAPI · SQLAlchemy 2 · Alembic · PostgreSQL |
| [**PulseNotify**](https://github.com/Nik719/PulseNotify) | Flight price alerts. Celery Beat checks routes every minute and sends async notifications when a price drops below the target. | Django · DRF · Celery · Redis · PostgreSQL |
| [**BidMart**](https://github.com/Nik719/BidMart) | Managed second-hand marketplace with OTP login, live chat and offers over Socket.IO, managed orders with quality checks, a wallet and an ops console. | TypeScript · Socket.IO |

#### 🤖 AI-powered apps

| Project | What it is | Stack |
|---|---|---|
| [**ResumeAI**](https://github.com/Nik719/AI-Resume-Analyzer-ATS-Optimization-Platform) | Parses resumes, scores them against job descriptions, finds skill gaps and ranks recommendations. | Django · Celery · Gemini · Next.js |
| [**LLM File System Assistant**](https://github.com/Nik719/LLM-Powered-File-System-Assistant) | File tools an LLM agent can call (read, list, search and write PDF, DOCX and TXT), each with a function-calling schema. | Python · LLM tool calling |

---

### 🛠 Tech stack

**Languages:** Python · SQL · JavaScript · TypeScript · Java

**Backend:** Django · Django REST Framework · FastAPI · Celery · SQLAlchemy · Socket.IO

**Data:** PySpark · dbt · Apache Airflow · Kafka · DuckDB · BigQuery · Parquet

**Databases:** PostgreSQL · MySQL · Redis · MongoDB

**Infra & tools:** Docker · AWS S3 · GCP · Grafana · Git · Linux · Postman

<p>
  <img src="https://skillicons.dev/icons?i=python,django,fastapi,postgres,mysql,redis,mongodb,kafka,docker,aws,gcp,grafana,ts,js,linux,git,postman&perline=9" alt="Tech stack icons" />
</p>

---

### 📈 GitHub activity

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Nik719&show_icons=true&hide_border=true&count_private=true" height="165" alt="GitHub stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Nik719&layout=compact&hide_border=true" height="165" alt="Top languages" />
</p>

<p align="center">
  <img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=Nik719&hide_border=true" alt="Contribution graph" />
</p>

---

<p align="center">
  Currently working on data lakehouses and streaming pipelines. Open to backend and data engineering roles.<br/>
  <a href="https://github.com/Nik719?tab=repositories">Browse all repositories →</a>
</p>
