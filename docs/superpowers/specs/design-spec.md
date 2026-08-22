# Hello - Design


## 1. Overview

Hello is a single-user, locally run application for charting financial data and (in later subprojects) running ML experiments. This spec covers the **first usable end-to-end slice**: fetching financial data, chart engine, and document viewer. 

### Product context and decomposition

The full Hello vision spans 4 subsystems, decomposed into 2 buildable sub-projects - each with its own spec → plan → build cycle:

1. **Data foundation + chart engine + document viewer** ← *this spec*
2. ML experimentation platform + trained model repositories
3. Run models with backtesting engine

(#2 and #3 both build on the data layer and chart engine defined here.)

## 2. Goals

### Goals of this sub-project

Hello has the following functional features:
- Fetch data from a SQL database
- Select and filter the data
- Render charts from a dataset
- Show a document in the viewer
- 
### Non-goals

These non-goals for this subproject are informative and will not be implemented in MVP.

- Multi-user authentication
- Hosting/scaling - Run the application as single-user and local only

## 3. Key Decisions

### Tech Stack Selection

| Area                 | Tech Stack                                                                    |
|----------------------|-------------------------------------------------------------------------------|
| API backend          | Pyton 3.11+, **FastAPI (REST + WebSocket)**                                   |
| App state            | **PostgreSQL** via **SQLAlchemy 2.0 + Alembic + Pydantic**                    |
| Service dependencies | Run as **Docker containers** (`docker-compose.yaml`; `Dockerfile`s as needed) |

### Architectural decisions

| Decision           | Choice                                                                                  |
|--------------------|-----------------------------------------------------------------------------------------|
| Users / deployment | Single user, local machine only; no auth                                                |
| Interface          | Local web app with left sidebar for a list of datasets and the chart view in the center |
| Financial data     | XYZ data provider (premium), behind a provider interface                                |
| Historical data    | Store raw, unadjusted data                                                              |
| ML readiness       | Design the data platform for it; **ship zero ML code** in MVP                           |

## 4. Error handling and Resilience

- **Postgres container down:** app fails fast on startup with a clear message; Compose health-checks gate app start.
- **Secrets:** API key and `HLO_DATABASE_URL` from env / `.env` (never committed).

## 5. Infrastructure

- **Docker Compose** brings up PostgreSQL with a named volume (data survives restarts) and a healthcheck. The FastAPI app connects via `DATABASE_URL`.
- **Alembic** manages Postgres schema migrations from day one.
- **Config** - see next section for details.

### Configuration

`AppConfig` (dataclass, resolved `.env` → env vars → CLI flags) gains:

The following configurations serves as a baseline. Add or remove any configuration as needed.

| Field                     | Env var             | Default                                                 |
|---------------------------|---------------------|---------------------------------------------------------|
| `database_url`            | `HLO_DATABASE_URL`  | `postgresql+psycopg://hello:hello@localhost:5432/hello` |
| `poll_interval`           | `HLO_POLL_INTERVAL` | `15s`                                                   |