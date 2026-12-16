# Changelog

All notable changes to chat-dada are documented in this file.

The version below is the first published release. Entries summarize the Git history on `main`; they do not add work that was not committed.

## [0.1.0] - 2026-04-29

First release. The tree packaged here is `main` as of commit `d6fee76` (2026-04-29). History runs from the initial commit on 2026-03-12 through that date (210 commits). `pyproject.toml` had previously declared `0.3.0` without a Git tag or a GitHub release; this release sets the version to `0.1.0`.

### Added

- Multi-agent task backend: orchestrator, capability registry, dependency-graph scheduler, and workers for search, document analysis, writing, general chat, data analysis, and deep research.
- PPT slide DSL and renderers, then Word and Excel rendering, later folded into an Office workflow for `.pptx`, `.docx`, and `.xlsx` (reference-driven planning, fidelity checks, and image-generation hooks).
- Brain / Hands / Session split:
  - Brain: runtime model registry, role presets, and provider adapters (OpenAI-compatible proxy, OpenAI, DeepSeek, MiniMax, Moonshot, Gemini proxy, Anthropic).
  - Hands: `ToolGateway`, local executor, and desktop executor over the `/ws/desktop-hands` WebSocket, with tool scopes and a policy resolver.
  - Session: `SessionRuntime` append-only `task_events`, `task_runs` projection, and LangGraph Postgres checkpoints for resume.
- Coordinator graph with three execution modes: direct answer, single skill, and DAG. Registered skills are `do_research`, `do_patent`, `do_zero_report`, and `do_office`.
- Research workflow (`intake` → `planner` → checkpoints → module dispatch → aggregate → evaluate → optimize → synthesize) with deliverable aliases including `literature_review`, `paper_guidance`, `paper_outline`, `research_proposal`, and `comparative_analysis`.
- Patent workflow (technical disclosure, prior art, claims, specification, review) and zero-report workflow (incident facts, timeline, root cause, corrective actions, review).
- FastAPI HTTP API: email/password registration and login, Google OIDC, session cookies, tasks and SSE event streams, conversations, quotas, uploads, and admin model switching.
- Streaming events in `category.action` form. Canonical events are stored in PostgreSQL with a sequence number; transient events are published only through Redis.
- Conversation context strategies: raw history (1–5 completed rounds), summary (6–20), and summary plus pgvector retrieval (more than 20).
- PostgreSQL schema in `scripts/init.sql` (`users`, `oauth_accounts`, `user_sessions`, `user_quotas`, `usage_events`, `task_runs`, `task_events`, `conversations`) and a `vector(1536)` embedding column.
- Skill definition loader and one sample skill, `cloud_pricing_sop:v1`. A second root graph and ReAct sub-graph builder live under `agent/root/` and `agent/sub_graphs/`.
- Dockerfile that installs `requirements.txt` on Python 3.13 and the OfficeCLI binary.

### Changed

- Persistence moved from the early SQLite layout to PostgreSQL and Redis.
- Source layout settled on `web/`, `agent/`, `domain/`, `infra/`, and `core/`. `main.py` remains a thin entrypoint for `web.app:app`.
- Dispatcher routing was replaced by the coordinator. PPT generation is selected as the office skill.

### Fixed

- `SkillDefinition.from_file` no longer drops `tools_required` and `tools_optional`.
- Streaming protocol migration, SSE handling of transient events, and admin authentication.
- Office planning and identifier handling for xlsx, docx, and pptx, covered by the April regression commits.
- `web/runtime.py` now treats the repository root as the directory that contains `web/`. The previous path pointed one level higher, so a checkout directly under `/` tried to create `/uploads` at import time and the process did not start.
- `requirements.txt` pins `itsdangerous` (imported by Starlette's session middleware), `wcmatch` (imported by `deepagents` 0.4.11), and `pytest-asyncio` 1.3.0 (required by the pytest 9 pin and `asyncio_mode = auto`). Those imports were missing from the previous pin file.
