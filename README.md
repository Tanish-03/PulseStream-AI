- # PulseStream AI
  PulseStream AI is an end-to-end intelligence platform that ingests real-time news streams, enriches them with NLP features, lands curated datasets in Snowflake, models the data with dbt, and serves personalized recommendations through a FastAPI service. The repository also includes orchestration (Airflow), containerized infrastructure, and BI assets to operationalize the full pipeline.

- ## Architecture Overview
  - **Streaming ingest** sources (NewsAPI now, Reddit/Twitter stubs) push JSON payloads into Kafka via lightweight producers.
  - **Stream processors** consume the raw topic, clean text, detect language, compute sentiment, and write enriched messages to a downstream Kafka topic.
  - **Batch loaders** micro-batch the enriched stream into Snowflake `RAW_DATA.NEWS_RAW`, powering the analytics warehouse.
  - **Transformations** are managed in dbt (`pulse_dbt`) to surface curated marts used by Airflow model training jobs and Power BI.
  - **Serving layer** exposes authentication, recommendation, and feedback APIs via FastAPI, backed by SQLModel (Postgres/Neon) and Snowflake.
  - **Orchestration & infra** rely on Airflow + Docker Compose, with optional monitoring via Kafdrop and downstream Power BI visualization.

- ### High-Level Data Flow
```
News APIs / Social APIs
        │
        ▼
┌────────────────────┐
│ ingestion/*.py     │  (Kafka producers publish to `raw_new_feed`)
└────────────────────┘
        │
        ▼
┌────────────────────┐
│ consumers/*.py     │  (clean text, detect lang, sentiment)
└────────────────────┘
        │
        ▼
Kafka topic `cleaned_news_feed`
        │
        ▼
┌────────────────────┐
│ loaders/*.py       │  (batch load into Snowflake RAW_DATA.NEWS_RAW)
└────────────────────┘
        │
        ▼
Snowflake ↔ dbt ↔ Airflow ML
        │
        ├──► FastAPI recommender (`/recommendations`, `/feedback`)
        └──► Power BI dashboards
```

- ## Repository Layout
  | Path | Summary |
  | --- | --- |
  | `ingestion/` | Kafka producers for news, Reddit, Twitter sources. |
  | `consumers/` | Stream processors that sanitize content and compute sentiment. |
  | `processing/` | Placeholder for intermediate feature engineering jobs. |
  | `loaders/` | Batch loaders that persist Kafka messages into Snowflake. |
  | `api/` | FastAPI app, SQLModel entities, auth/task routers, Snowflake integration, TF-IDF artifacts. |
  | `airflow/` | DAGs orchestrating ingestion and downstream model training. |
  | `pulse_dbt/` | dbt project (sources, staging, marts) for Snowflake analytics. |
  | `docker/` | Docker Compose stack (Kafka, Airflow, API) plus testing notebooks. |
  | `migrations/` | Alembic environment and versioned DB migrations for the API datastore. |
  | `docs/` | Reserved for additional documentation (empty placeholder). |
  | `powerbi.pbix` | BI dashboard pointing at curated Snowflake datasets. |

- ## Module Details
  ### `ingestion/`
  - `news_producer.py` polls NewsAPI every 5 seconds, extracts metadata (`source`, `title`, `description`, `url`, `publishedAt`), and sends payloads to Kafka topic `raw_new_feed`. Replace the in-file API key with `NEWS_API_KEY` from `.env` before production use.
  - `reddit_producer.py`, `twitter_producer.py` are scaffolds for future social feeds; implement OAuth clients and push to `raw_new_feed` to stay compatible.
  - `consumer.py` stub meant for consolidated ingest logic when multiple producers exist.

  ### `consumers/`
  - `news_consumer.py` subscribes to `raw_new_feed`, removes URLs/special chars, detects language (langdetect), scores sentiment via TextBlob, and republishes an enriched document to `cleaned_news_feed`. Polarity scores are rounded and language defaults to `unknown` if detection fails.

  ### `processing/`
  - Placeholder for additional NLP/feature pipelines (e.g., entity extraction, topic modeling). Create Spark or Pandas jobs here if you outgrow single-consumer enrichment.

  ### `loaders/`
  - `snowflake_loader.py` pulls micro-batches from `cleaned_news_feed`, converts to DataFrame, coerces timestamps, and uses `write_pandas` to append into Snowflake `RAW_DATA.NEWS_RAW`. Update `.env` with Snowflake credentials and warehouse/schema names before running.

  ### `api/`
  - `main.py` boots the FastAPI service (`PulseStream Recommender API`), loads persisted TF-IDF artifacts (`api/model/vectorizer.pkl`, `tfidf_matrix.pkl`), exposes endpoints:
    - `GET /` health probes.
    - `GET /users` list SQLModel `User` records via dependency-injected `Session`.
    - `POST /add_article` updates the TF-IDF corpus and persists new artifacts.
    - `GET /recommendations` scores cosine similarity between synthetic user vectors and the article TF-IDF matrix.
    - `POST /feedback` persists feedback to Snowflake via `utils/feedback_handler.py`.
  - `router/auth_router.py` implements registration, login (JWT), password-reset flows (email + token validation). `router/tasks_router.py` shows a JWT-protected example route.
  - `model/` contains SQLModel entities (`auth_model.py`) and Pydantic schemas for articles/tasks; several files are scaffolds to flesh out (e.g., `agent_model.py`, `tasks_model.py`).
  - `utils/`:
    - `database.py` builds the SQLModel engine from `DATABASE_URL` (.env) and exposes `init_db`/`get_session`.
    - `jwt_handler.py`, `password_hashing.py`, `email_utils.py` (SMTP + logging), `feedback_handler.py`, `snowflake_conn.py` provide auth/security + analytics integration helpers.
    - `agent/` directory is reserved for LLM-powered copilots (`agent_prompts.py`, `chatbot.py`, `llm_inference.py`) and currently needs implementation.
  - `tests/` contains pytest scaffolds for auth/tasks; add fixtures + integration cases when endpoints stabilize.

  ### `airflow/`
  - `dags/pulsestream_ai_dag.py` orchestrates the extract step and triggers downstream training.
  - `dags/model_training_dag.py` connects to Snowflake `ANALYTICS` schema, exports curated fact tables, trains a TF-IDF similarity matrix, and materializes it under `/opt/airflow/data`. Credentials are hard-coded right now—move them to Airflow Connections or environment variables.

  ### `pulse_dbt/`
  - `models/src.yml` registers Snowflake `RAW_DATA.NEWS_RAW` as a dbt source.
  - `models/staging/stg_news_raw.sql` (view) filters/renames ingestion columns.
  - `models/marts/dim_topics.sql`, `fact_article_features.sql`, `fact_user_activity.sql` (table stubs) provide semantic layers for BI + model training.
  - `dbt_project.yml` configures schemas (`staging`, `analytics`). Run `dbt deps`, `dbt seed`, `dbt run`, `dbt test` against your target profile to keep marts fresh.

  ### `docker/`
  - `docker-compose.yml` provisions Zookeeper, Kafka, Kafdrop UI, Postgres (Airflow metadata), Airflow scheduler/webserver, and the FastAPI recommender container. Bind mounts point to local `airflow/` directories for DAG iteration. Installations (e.g., scikit-learn) happen via the `command` override.
  - `airflow_data/`, `postgres_data/` persist state between restarts; `data_ingestion_test/data_ingestion.ipynb` is a scratchpad for validating Kafka inputs.

  ### `migrations/`
  - Alembic env is wired to `api.utils.database.engine`. `versions/94b9295cb8e8_create_users_table.py` bootstraps the `user` table and indexes. Run `alembic revision --autogenerate` to create new versions and `alembic upgrade head` during deploys.

  ### `powerbi.pbix`
  - Power BI report consuming Snowflake analytics tables (`FACT_ARTICLE_FEATURES`, `DIM_TOPICS`). Update credentials in Power BI Desktop before publishing.

- ## Technology Stack
  - **Languages**: Python 3.10+, SQL (Snowflake/dbt), Power BI.
  - **Streaming**: Apache Kafka + Zookeeper, aiokafka/kafka-python clients.
  - **Processing**: TextBlob, langdetect, pandas, scikit-learn TF-IDF.
  - **Storage**: Snowflake warehouse (`RAW_DATA`, `ANALYTICS` schemas), SQLModel-backed Postgres/Neon.
  - **Serving**: FastAPI, JWT auth, passlib for hashing.
  - **Orchestration**: Apache Airflow 2.9 (LocalExecutor).
  - **Analytics**: dbt, Power BI.
  - **Deployment**: Docker Compose, uv / pip for package mgmt.

- ## Environment Configuration
  Create `.env` in the repo root (and optionally `api/.env`) with:
  ```
  DATABASE_URL=postgresql+psycopg2://user:password@host/db
  SECRET_KEY=super-secret-JWT-key
  NEWS_API_KEY=...
  KAFKA_BROKER=localhost:29092
  SNOWFLAKE_USER=...
  SNOWFLAKE_PASSWORD=...
  SNOWFLAKE_ACCOUNT=...
  SNOWFLAKE_WAREHOUSE=COMPUTE_WH
  SNOWFLAKE_DATABASE=PULSESTREAM
  SNOWFLAKE_SCHEMA=RAW_DATA
  SMTP_SERVER=smtp.gmail.com
  SMTP_PORT=587
  SMTP_USERNAME=...
  SMTP_PASSWORD=...
  ```
  Airflow’s connections/variables should mirror the Snowflake + Kafka settings. Avoid committing secrets (several files currently contain plaintext credentials—replace with env lookups ASAP).

- ## Local Development
  1. **Install prerequisites**
     - Python 3.10+
     - uv or pip, Docker Desktop, Poetry optional (project uses `pyproject.toml`).
  2. **Create virtual environment**
     ```
     uv venv
     uv pip install -r requirements.txt
     uv pip install -e .
     ```
  3. **Run Kafka & Airflow stack**
     ```
     cd docker
     docker compose up --build
     ```
  4. **Seed the API database**
     - `uv run alembic upgrade head`
  5. **Start the FastAPI server (dev mode)**
     ```
     cd api
     uvicorn main:app --reload --port 8000
     ```
  6. **Run ingestion & consumer workers**
     ```
     python ingestion/news_producer.py
     python consumers/news_consumer.py
     python loaders/snowflake_loader.py
     ```
  7. **Validate pipeline**
     - Inspect Kafdrop (`http://localhost:9000`) for topic traffic.
     - Query Snowflake `RAW_DATA.NEWS_RAW` to ensure inserts arrive.

- ## Airflow Usage
  - Access the UI at `http://localhost:8080` (admin/admin from `docker-compose.yml`).
  - Enable `pulsestream_ai_dag` to kick off ingestion orchestration and automatically trigger `model_training_dag`.
  - Update DAG code under `airflow/dags/`; containers mount this directory live.
  - Move Snowflake credentials into Airflow Connections, reference them via Hooks instead of plaintext constants.

- ## dbt Workflow
  ```
  cd pulse_dbt
  dbt deps
  dbt seed
  dbt run
  dbt test
  ```
  Configure `profiles.yml` to point at the Snowflake database/warehouse defined above. Downstream Airflow DAGs and Power BI rely on the `analytics.dim_topics` and `analytics.fact_article_features` tables.

- ## API Quick Reference
  | Endpoint | Method | Description |
  | --- | --- | --- |
  | `/` | GET | Health check. |
  | `/users` | GET | Return registered users (SQLModel). |
  | `/add_article` | POST | Append article and retrain TF-IDF. |
  | `/recommendations?user_id=&top_n=` | GET | Retrieve article recommendations. |
  | `/feedback` | POST | Persist user interaction feedback. |
  | `/auth/register` | POST | Create account. |
  | `/auth/login` | POST | Issue JWT access token. |
  | `/auth/request-reset` | POST | Email password reset link. |
  | `/auth/reset-password` | POST | Reset password via token. |
  | `/tasks/my-tasks` | GET | JWT-protected example route. |

- ## Testing
  - Add unit/integration tests under `api/tests/`. Pytest discovery is already configured—run `pytest api/tests`.
  - For streaming components, mock Kafka using `aiokafka.MockProducer` or local containers.
  - Airflow DAGs can be unit-tested with `dag.test()` (Airflow 2.9) while dbt models should have schema/data tests defined in `models/*.yml`.

- ## Observability & Ops
  - **Kafka**: Use Kafdrop to inspect partitions, lag, payloads.
  - **Airflow**: Web UI provides DAG runs, logs, retry controls.
  - **API**: Add FastAPI logging middleware or integrate with OpenTelemetry for tracing; currently console logs only.
  - **Snowflake**: Monitor load history via `information_schema.load_history`.

- ## Security & Compliance
  - Secrets (API keys, Snowflake passwords, SMTP credentials) are currently hard-coded in several scripts (`ingestion/news_producer.py`, `api/utils/email_utils.py`, `airflow/dags/model_training_dag.py`, `docker/docker-compose.yml`). Move them into `.env`, Airflow connections, or secret managers before deployment.
  - Use HTTPS for the FastAPI service and rotate JWT `SECRET_KEY` periodically.
  - Feedback insertion currently builds raw SQL strings; parameterize queries to avoid injection if user input becomes untrusted.

- ## Roadmap / TODOs
  - Finish implementing Reddit/Twitter producers and agent chatbot modules.
  - Add persistence for TF-IDF artifacts in object storage or Snowflake to support multi-instance deployments.
  - Harden SMTP + feedback logging with async tasks (Celery/RQ) to avoid blocking API responses.
  - Flesh out pytest suites and add CI (GitHub Actions) for lint/test/dbt runs.
  - Replace dummy `fact_user_activity` dbt model with real events once feedback ingestion matures.

- ## License
  - Add an OSS license (e.g., MIT) or internal usage notice under `LICENSE` to clarify distribution rights.
