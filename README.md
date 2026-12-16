English | [中文](README.zh-CN.md)

# chat-dada

chat-dada is a local-first multi-agent task platform backend. You run the HTTP service, PostgreSQL, and Redis yourself. Model calls go out to the LLM providers you configure. The web UI is not in this repository.

The running design follows a Brain / Hands / Session split:

- **Brain** plans and calls models. It does not execute tools and it does not own the durable log.
- **Hands** execute tool calls and return results. The gateway is the only place that records tool events.
- **Session** is the durable boundary: canonical events, the task projection, checkpoints, and wake/resume.

`TaskService` in `agent/runtime/task_execution.py` is the harness. It compiles `agent/runtime/root_graph.py` (`normalize_input` → `run_coordinator` → `persist_summary`). The coordinator then picks one of three modes: a direct answer, one domain skill, or a DAG of skills.

A second root graph under `agent/root/` (plan validation, a scheduler, and ReAct sub-graphs) is in the tree and has tests. `TaskService` does not compile that graph.

## Requirements

- Python 3.13
- PostgreSQL with the [pgvector](https://github.com/pgvector/pgvector) extension (`CREATE EXTENSION vector` in `scripts/init.sql`)
- Redis
- [uv](https://docs.astral.sh/uv/) for the install commands below
- LLM API keys only when you want live model calls

Office document tools shell out to the [OfficeCLI](https://github.com/iOfficeAI/OfficeCLI) binary. The Dockerfile installs it. A plain `uv` install does not. Browser tools need a Playwright browser (`playwright install chromium`) in addition to the Python package.

## Install

From the repository root. `requirements.txt` is the dependency set this tree was developed against. Resolving the wider ranges in `pyproject.toml` to current releases breaks `deepagents` and `browser-use` imports the code still uses, so do not use a bare `uv pip install -e .` for this release.

```bash
uv venv --python 3.13 .venv
source .venv/bin/activate
uv pip install -r requirements.txt
uv pip install 'deepagents==0.4.11' --no-deps
uv pip install -e . --no-deps
```

`deepagents` 0.4.11 is the floor declared in `pyproject.toml`, and it still exports `BackendFactory` and `deepagents._models.resolve_model`. It is installed with `--no-deps` because that release requires `langchain-anthropic>=1.3.4`, while `requirements.txt` pins `langchain-anthropic==1.3.1`. `wcmatch`, which that wheel imports, is listed in `requirements.txt`. The last command registers this checkout as version 0.1.0 without upgrading the pins.

The Dockerfile installs `requirements.txt` only. It does not install `deepagents`. Office and deep-agent code paths need the extra command above.

`requirements.txt` includes `pytest` and `pytest-asyncio` (1.3.0, which supports the pinned pytest 9).

## Quickstart

Create a database role that is allowed to create the `vector` extension, then load the schema. On a local PostgreSQL this is the role used by the default `DATABASE_URL`:

```bash
sudo -u postgres psql -c "CREATE USER chatdada WITH PASSWORD 'chatdada' SUPERUSER;"
sudo -u postgres psql -c "CREATE DATABASE chatdada OWNER chatdada;"
psql "postgresql://chatdada:chatdada@localhost:5432/chatdada" -v ON_ERROR_STOP=1 -f scripts/init.sql
```

Start Redis (the default URL is `redis://localhost:6379`) and the API:

```bash
uvicorn main:app --host 127.0.0.1 --port 8000
```

- Interactive API docs: <http://127.0.0.1:8000/docs>
- `GET /` serves `index.html` from `FRONTEND_DIST_DIR`, or from `../chat-dada-front/dist` when that variable is unset. If that file is missing the route returns HTTP 503. This repository does not contain the frontend.

On startup the process connects to PostgreSQL and Redis, opens a LangGraph Postgres checkpointer (and calls its `setup()`), and logs warnings for missing Google OAuth settings or the default `APP_SESSION_SECRET`.

Copy whatever you need into a `.env` file in the repository root. `web/config.py` calls `load_dotenv()`. Variable names are listed in the next section. Do not commit `.env`.

## Architecture

```
Client  →  FastAPI (web/)  →  TaskService
                                  │
                                  ├─ SessionRuntime  →  PostgreSQL task_events / task_runs
                                  │                  →  Redis pub/sub → SSE
                                  │
                                  └─ coordinator graph
                                        ├─ direct answer
                                        ├─ one skill (research, patent, zero_report, office)
                                        └─ DAG of skills
                                              │
                                              └─ ToolGateway  →  local hands
                                                              →  desktop hands (/ws/desktop-hands)
```

| Layer | Code | Responsibility |
| --- | --- | --- |
| HTTP | `web/` | FastAPI app, routers, session cookie middleware, settings |
| Brain | `agent/brain/`, `agent/coordinator/`, `agent/runtime/` | Model registry, coordinator, harness |
| Hands | `agent/hands/` | `ToolGateway`, local executor, desktop executor, tool scopes |
| Session | `agent/session/` | Canonical event log, progress fan-out, projection, wake |
| Domain services | `domain/` | Auth, quotas, conversations, task service façade |
| Infrastructure | `infra/` | SQLAlchemy models and repositories, Google OIDC client, Redis pub/sub |
| Shared helpers | `core/` | Logging, LangSmith config, R2 client, shim re-exports of the model factory |

### What is stored where

| Data | Role |
| --- | --- |
| `task_events` | Append-only history. Canonical events get a per-task `seq` and can be replayed. |
| `task_runs` | Projection for status, result text, review, budget, and artifact refs. |
| LangGraph checkpoints | Resume asset, created by the Postgres checkpointer. Not the event log. |
| Redis pub/sub | Live delivery to SSE subscribers. Not the source of truth. |
| `task_events.embedding` | `vector(1536)` column for conversation retrieval. Embeddings are written only when `GEMINI_API_KEY` is set. |

`SessionRuntime.setup()` alters `task_runs` columns and rewrites legacy event type names. It expects the tables from `scripts/init.sql` to exist already. There is no Alembic migration tree in this repository, even though `alembic` is a declared dependency.

### Streaming events

`agent/session/protocol.py` is the event vocabulary. Names are `category.action`.

| Namespace | Examples | Persistence |
| --- | --- | --- |
| `lifecycle` | `started`, `completed`, `failed`, `cancelled` | canonical |
| `content` | `delta`, `done` | `delta` is transient; `done` is canonical |
| `thinking` | `delta`, `done` | transient |
| `tool` | `started`, `completed`, `failed` | canonical |
| `interaction` | `question`, `answer` | canonical |
| `artifact` | `created`, `staged` | canonical |
| `progress` | `step`, `plan`, `brief`, `checkpoint`, `node`, `dag` | `node` and `dag` are transient |
| `system` | `monitoring`, `heartbeat` | transient |

`GET /tasks/{task_id}/events` replays canonical events after `after_seq` (or the `Last-Event-ID` header), then streams new events and sends heartbeats while idle.

### Domain skills

`agent/coordinator/skills.py` imports `agent/workflows/<name>/orchestrated.py` and registers a `run_*_domain_orchestrated` function.

| Skill | Module | What it does |
| --- | --- | --- |
| `do_research` | `agent/workflows/research/` | Modular research workflow: intake, plan, human checkpoints, per-module drafting, aggregate, evaluate, optimize, synthesize |
| `do_patent` | `agent/workflows/patent/` | Patent draft via sub-agents for technical disclosure, prior art, claims, specification, and review |
| `do_zero_report` | `agent/workflows/zero_report/` | Incident report: facts, timeline, root cause, corrective actions, review |
| `do_office` | `agent/workflows/office/` | Create or edit `.pptx`, `.docx`, and `.xlsx`, including reference-file constraints and a QA pass |

`do_ppt` is not a separate registered skill. The coordinator prompt routes presentation work to `do_office`. `agent/domains/` still contains parallel research, patent, zero-report, and ppt modules; skill discovery does not load that package.

### HTTP API

Authentication (`/auth`, session cookie, not the Google token):

- `POST /auth/register`, `POST /auth/login`, `POST /auth/logout`, `GET /auth/me`
- `GET /auth/google/login`, `GET /auth/google/callback`
- `GET /auth/desktop/completed`, `GET /auth/desktop/poll`, `POST /auth/desktop/consume`

Passwords are hashed with `pwdlib` (`PasswordHash.recommended()`, Argon2 extra). The session token is stored as a SHA-256 hex digest.

Tasks (login required):

- `POST /tasks` with `task`, `mode` (`auto`, `chat`, `agent`), `thinking_level` (`low`, `medium`, `high`), `file_paths`, `conversation_id`
- `GET /tasks/{task_id}`, `POST /tasks/{task_id}/reply`, `POST /tasks/{task_id}/cancel`
- `GET /tasks/{task_id}/events`, `/artifacts`, `/artifact-file`, `/review`, `/provenance`, `/trace`, `/replay`

`chat` mode rejects attachments.

Conversations (login required):

- `GET /conversations`, `POST /conversations`, `PATCH /conversations/{conversation_id}`, `DELETE /conversations/{conversation_id}`
- `GET /conversations/{conversation_id}/entries`

Completed rounds are packed as raw history up to 5 rounds, summary plus the latest rounds from 6 to 20, and summary plus vector retrieval after that.

Quotas:

- `GET /me/quota`
- `GET /admin/users/{user_id}/quota`, `PUT /admin/users/{user_id}/quota` (emails listed in `ADMIN_EMAILS`)

Limits are optional per day, week, and month for task count, tokens, and USD cost. Token cost uses `MODEL_PRICING_JSON`. If that value is empty or is not valid JSON, `cost_usd` stays `0` and startup logs a warning when the JSON was present but unusable.

Other routes:

- `POST /upload`, `GET /uploads/{filename}`, `GET /download/{filename}`
- `GET /api/admin/models`, `PUT /api/admin/models/{role}`, `POST /api/admin/models/reset`
- `GET /api/traces`, `GET /api/langsmith`, `POST /api/langsmith`, `GET /api/verbose`, `POST /api/verbose`, `POST /api/log-level`
- WebSocket `/ws/desktop-hands`

## Configuration

Defaults live in `web/config.py` and `agent/brain/defaults.py`. Names only:

| Variable | Default | Used for |
| --- | --- | --- |
| `DATABASE_URL` | `postgresql://chatdada:chatdada@localhost:5432/chatdada` | SQLAlchemy and the LangGraph checkpointer. `postgresql://` is rewritten to `postgresql+asyncpg://` for the ORM. |
| `REDIS_URL` | `redis://localhost:6379` | Pub/sub and the task fan-out |
| `APP_NAME` | `Local Agent` | FastAPI title |
| `APP_BASE_URL` | `http://127.0.0.1:8000` | OAuth and cookie checks |
| `APP_SESSION_SECRET` | a development placeholder | Session signing. Replace it before any shared deployment. |
| `FRONTEND_DIST_DIR` | `../chat-dada-front/dist` | Built UI served at `/` |
| `FRONTEND_REDIRECT_URL` | `/` | Post-login redirect |
| `CORS_ALLOWED_ORIGINS` | `*` | Comma-separated origins. Tauri origins are added when this is not `*`. |
| `SESSION_COOKIE_NAME` | `chat_dada_session` | Cookie name |
| `SESSION_COOKIE_SECURE` | `false` | `Secure` flag |
| `SESSION_COOKIE_DOMAIN` | empty | Cookie domain |
| `SESSION_COOKIE_SAMESITE` | `lax` | `SameSite` |
| `SESSION_MAX_AGE_SECONDS` | 30 days | Session lifetime |
| `GOOGLE_CLIENT_ID` | empty | Google OIDC |
| `GOOGLE_CLIENT_SECRET` | empty | Google OIDC |
| `GOOGLE_CALLBACK_URL` | `{APP_BASE_URL}/auth/google/callback` | OAuth redirect |
| `GOOGLE_SERVER_METADATA_URL` | Google's OpenID discovery URL | OIDC discovery |
| `ADMIN_EMAILS` | empty | Comma-separated admin allow-list |
| `MODEL_PRICING_JSON` | empty | JSON object of model name to token prices, used to estimate `cost_usd` |
| `MODEL_CONFIG_PRESET` | `balanced` | One of `balanced`, `all_proxy`, `openai_direct`, `deepseek`, `google_research`, `minimax_research` |
| `LLM_TIMEOUT_SECONDS` | `7200` | Model client timeout |
| `LLM_MAX_RETRIES` | `2` | Model client retries |
| `CO_API_KEY` | | Proxy and Gemini-proxy providers, and image generation if `OPENAI_API_KEY` is unset |
| `OPENAI_API_KEY` | | OpenAI provider and image-generation fallback |
| `DEEPSEEK_API_KEY` | | DeepSeek |
| `DEEPSEEK_BASE_URL` | `https://api.deepseek.com` | DeepSeek base URL |
| `MINIMAX_API_KEY` | | MiniMax |
| `MINIMAX_BASE_URL` | `https://api.minimaxi.com/v1` | MiniMax base URL |
| `MOONSHOT_API_KEY` | | Moonshot |
| `ANTHROPIC_API_KEY` | | Anthropic |
| `YESCODE_GEMINI_BASE_URL` | `https://co.yes.vg/gemini` | Gemini proxy base URL |
| `GEMINI_API_KEY` | | Conversation embeddings (`google-genai`). Retrieval is skipped when this is empty. |
| `TAVILY_API_KEY` | | Tavily web search |
| `BRAVE_SEARCH_API_KEY` | | Brave search |
| `EXA_API_KEY` | | Exa search |
| `IMAGE_GEN_API_URL` | `https://co.yes.vg/v1/chat/completions` | Image generation endpoint |
| `IMAGE_GEN_MODEL` | `gemini-3.1-flash-image-landscape` | Image generation model name |
| `OFFICECLI_ALLOWED_DIR` | `outputs` | Directory OfficeCLI may write |
| `RESEARCH_DATA_DIR` | `data/research` | Research memory files |
| `LANGSMITH_TRACING` | | `true` enables LangSmith |
| `LANGSMITH_API_KEY` | | LangSmith |
| `LANGSMITH_PROJECT` | | LangSmith project |
| `LANGSMITH_ENDPOINT` | | LangSmith endpoint |
| `R2_ACCOUNT_ID` | | Cloudflare R2 |
| `R2_ACCESS_KEY_ID` | | R2 access key |
| `R2_SECRET_ACCESS_KEY` | | R2 secret |
| `R2_BUCKET_NAME` | `chatdada-uploads` | R2 bucket |
| `R2_PRESIGN_EXPIRES` | `1800` | Presigned URL lifetime in seconds |

Tests that talk to a real database read `TEST_DATABASE_URL` (same default as `DATABASE_URL`) and `TEST_REDIS_URL` (default `redis://localhost:6379/1`).

## Tests

With the virtualenv from Install:

```bash
python -m pytest
```

`pyproject.toml` sets `asyncio_mode = auto`. `requirements.txt` pins `pytest` 9.0.2 and `pytest-asyncio` 1.3.0 for that setting.

`tests/test_task_event_repo.py` writes to PostgreSQL and skips itself when that connection fails. The other tests do not need Redis or API keys. A full run on the install above, with PostgreSQL and Redis available, finished with 651 passed, 77 failed, and 1 skipped. The skip is `test_deepagents_builder_uses_subagents` in `tests/test_platform_refactor.py`: the test skips itself because that research builder is gone.

The failures are existing mismatches between tests and this tree:

- Coordinator tests patch `agent.coordinator.agent.get_stream_writer`, which that module does not define.
- `tests/test_exa_search.py` fails with `No module named 'tools'`.
- OfficeCLI skill-loader tests expect guides under `skills/officecli`. Those guides are not in this repository, so the loader reports that the local skill guide is unavailable.
- `tests/test_auth_routes.py` expects an empty redirect to become `http://127.0.0.1:5173`. The default of `FRONTEND_REDIRECT_URL` is `/`.
- `tests/test_web_config.py` changes `CORS_ALLOWED_ORIGINS` after `WebSettings` has already read its dataclass default.

## Project status

Version 0.1.0 is the first published release. It packages `main` as of 2026-04-29 (commit `d6fee76`). There is no older Git tag. The version field used to say `0.3.0`; that number was never released, and the metadata now matches this release.

The HTTP API and the coordinator path are what the server runs. `agent/root/` and `agent/sub_graphs/` are present and tested, and they are not the graph `TaskService` compiles. `agent/domains/` overlaps `agent/workflows/`. Expect the layout to keep moving. This is not a 1.0 contract.

Before exposing the process beyond your own machine, set `APP_SESSION_SECRET`, and set `SESSION_COOKIE_SECURE`, `SESSION_COOKIE_DOMAIN`, and `CORS_ALLOWED_ORIGINS` to match the real origin.

## Contributing

Issues and pull requests are welcome.

- Use Python 3.13.
- Run `python -m pytest` before sending a change.
- Keep secrets out of Git. `.env` is ignored.
- Follow the existing package split (`web`, `agent`, `domain`, `infra`, `core`) instead of adding new top-level packages.

## License

[MIT](LICENSE). Copyright (c) 2026 Zhongxu Luo.
