# Reflective Research Agent (FastAPI + Postgres, Docker Compose)

A FastAPI web app that plans a research workflow, runs tool-using agents (Tavily, arXiv, Wikipedia), and stores task state/results in Postgres.
It runs with **Docker Compose** as two services: the **app** (FastAPI/Uvicorn) and **db** (official Postgres image).

## Features

* `/` serves a simple UI (Jinja2 template) to kick off a research task.
* `/generate_report` kicks off a threaded, multi-step agent workflow (planner → research/writer/editor).
* `/task_progress/{task_id}` live status for each step/substep.
* `/task_status/{task_id}` final status + report.
* `/api` health check (used by the container healthcheck).

---

## Project layout (key paths)

```
.
├─ main.py                      # FastAPI app
├─ src/
│  ├─ planning_agent.py         # planner_agent(), executor_agent_step()
│  ├─ agents.py                 # research_agent, writer_agent, editor_agent
│  └─ research_tools.py         # tavily_search_tool, arxiv_search_tool, wikipedia_search_tool
├─ templates/
│  └─ index.html                # UI page rendered by "/"
├─ static/                      # static assets
├─ compose.yaml                 # app + db services
├─ Dockerfile                   # app image (no database inside)
├─ .dockerignore                # keeps .env and local junk out of the image
├─ .env.example                 # template for your .env
├─ pyproject.toml              # dependencies (managed with uv)
├─ uv.lock                     # exact locked versions (commit this)
├─ .python-version             # Python version (3.11)
└─ README.md
```

---

## Prerequisites

* **Docker** with the Compose plugin (`docker compose version`).
* A `.env` file in the project root with your API keys:

  ```bash
  cp .env.example .env
  # then edit .env
  OPENAI_API_KEY=your-openai-api-key
  TAVILY_API_KEY=your-tavily-api-key
  ```

  `.env` is git-ignored and excluded from the Docker build context (`.dockerignore`).
  Compose injects it into the app container at runtime, so keys are never baked into the image.

---

## Run

```bash
docker compose up -d --build     # build + start in the background
docker compose ps                # both services should show (healthy)
docker compose logs -f app       # follow app logs
```

* UI: [http://localhost:8000/](http://localhost:8000/)
* Docs: [http://localhost:8000/docs](http://localhost:8000/docs)

Stop:

```bash
docker compose down              # stop, keep the database volume
docker compose down -v           # stop AND delete the database volume
```

Startup order is handled by Compose: `app` waits until `db` passes its `pg_isready` healthcheck.

---

## Configuration

Compose builds `DATABASE_URL` for the app automatically:

```
postgresql+psycopg2://app:local@db:5432/appdb
```

(The explicit `+psycopg2` driver is needed: SQLAlchemy 2.1+ defaults `postgresql://` to psycopg 3, which is not installed.)

Optional overrides, set in `.env` (defaults shown):

| Variable             | Default | Purpose                          |
|----------------------|---------|----------------------------------|
| `POSTGRES_USER`      | `app`   | DB user                          |
| `POSTGRES_PASSWORD`  | `local` | DB password                      |
| `POSTGRES_DB`        | `appdb` | DB name                          |
| `POSTGRES_HOST_PORT` | `5432`  | Host port for Postgres (localhost only) |
| `APP_PORT`           | `8000`  | Host port for the app            |

Models: the planner uses `openai:gpt-5.4-mini` (`src/planning_agent.py`); the research/writer/editor agents use `openai:gpt-4.1-mini` (`src/agents.py`).

---

## API quickstart

```bash
curl -X POST http://localhost:8000/generate_report \
  -H "Content-Type: application/json" \
  -d '{"prompt": "Large Language Models for scientific discovery"}'
# -> {"task_id": "UUID..."}

curl http://localhost:8000/task_progress/<TASK_ID>
curl http://localhost:8000/task_status/<TASK_ID>
```

---

## Database

Data lives in the named volume `pgdata`, so it survives `docker compose down` and rebuilds.

```bash
# psql inside the db container
docker compose exec db psql -U app -d appdb

# or from the host (port bound to 127.0.0.1)
psql "postgresql://app:local@localhost:5432/appdb"
```

> Note: `main.py` calls `Base.metadata.drop_all(...)` on startup, so the `tasks` table is reset every time the app starts.

---

## Troubleshooting

**`env file .env not found`** – create it: `cp .env.example .env`.

**Port already in use** – set `APP_PORT` or `POSTGRES_HOST_PORT` in `.env`.

**`ModuleNotFoundError: No module named 'psycopg'`** – `DATABASE_URL` is missing the `+psycopg2` driver (see Configuration).

**Model `... has been deprecated` (404 from OpenAI)** – change the default `model` in `src/planning_agent.py` / `src/agents.py` to one your key can use.

**Tavily / arXiv / Wikipedia errors** – check `TAVILY_API_KEY` in `.env` and network access; Wikipedia occasionally rate-limits.

---

## Dependencies (uv)

Dependencies are managed with [uv](https://docs.astral.sh/uv/). `pyproject.toml` lists them, `uv.lock` pins exact versions,
and the Docker image installs them with `uv sync --frozen`, so every build gets the same versions.

```bash
uv add <package>          # add a dependency (updates pyproject.toml + uv.lock)
uv remove <package>       # remove one
uv lock --upgrade         # upgrade everything within the constraints
uv sync                   # create/update a local .venv (includes dev tools: pytest, ruff)
docker compose up -d --build   # rebuild the image after changing dependencies
```

---

## Development tips

Hot reload: mount the code and run Uvicorn with `--reload`:

```bash
docker compose run --rm --service-ports -v "$PWD":/app app \
  uvicorn main:app --host 0.0.0.0 --port 8000 --reload
```
