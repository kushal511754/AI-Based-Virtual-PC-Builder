# Virtual PC Builder

## Interview Preparation Guide

This guide describes the code and checked-in runtime artifacts in this repository. It separates features wired into the Flask app from modules that exist but are not registered, and calls out mismatches that matter in an interview. The strongest accurate summary is: a Flask and SQLite PC building web application with a vanilla HTML/CSS/JavaScript interface, compatibility and price services, saved builds, plus several partially integrated AI, game-search, and ML experiments.

## 1. Project overview

### Name and purpose

- **Project name:** Virtual PC Builder (the README also calls it “AIPCSimulator”).
- **One-line summary:** A web application for selecting PC parts, checking basic compatibility, estimating reference costs, and saving build configurations.
- **Problem it addresses:** PC part selection requires matching socket, memory, power, and physical-size constraints. The project centralizes some of those checks and gives users a catalogue and build suggestions.
- **Target users:** People planning a desktop PC build, especially novice builders, and users exploring builds by game, workload, or budget. These audiences are inferred from the UI/routes and are not described as formal user personas.
- **Application type:** Server-rendered Flask web app plus JSON API. It is not a mobile app. The browser UI uses HTML templates, CSS, and vanilla JavaScript.

### Main capabilities present in code

- Signup/login API and login/signup pages.
- A local SQLite component catalogue with CPU, GPU, motherboard, RAM, storage, PSU, case, and cooling records.
- A manual builder API for listing parts, checking compatibility, pricing, recommendations, and saving builds.
- Multiple UI paths: landing, mode selection, manual builder, AI suggestion pages, legacy builder, saved builds, and a 3D builder page.
- AI build and game requirement routes, heuristic catalogue checks, a separate INR-oriented `PCBuildAgent`, local game data and search, fuzzy component search, retailer lookup code, and experimental ML endpoints.

The existence of a route or module does not establish that it is reachable or reliable. For example, `/api/pcbuild` is implemented in `server/routes/pcbuild.py`, but `server/app.py` does not register its blueprint. See “Things to verify.”

## 2. Tech stack

### Languages and approximate source mix

Approximate line counts were measured across tracked-style project files, excluding virtual environments, `.git`, compiled files, and `archive_extracted`: Python 16,796 lines; HTML 6,258; JavaScript 688; CSS 545. This is about **69% Python, 26% HTML, 3% JavaScript, and 2% CSS** by lines among those four file types. This includes many test, debug, and legacy Python scripts, so it is not a production-only metric. JSON data/config files were not included in those percentages.

### Frameworks, libraries, and tools

Versions below are what `requirements.txt` declares, not necessarily what is installed in every environment.

| Technology | Declared version | Role in this repository | Why it fits (inference from implementation) |
|---|---|---|---|
| Python | `runtime.txt`: 3.10.12 | Backend, scripts, model/service logic | One language supports routing, data access, recommendation logic, and experiments. |
| Flask | `Flask==2.3.3` | App factory, page routes, JSON API and blueprints | Lightweight framework that suits a small monolithic web app. |
| Werkzeug | `Werkzeug==2.3.7` | Flask’s WSGI/server utilities | Flask runtime dependency, explicitly pinned for reproducibility. |
| SQLite (`sqlite3`) | Python standard library; no external version | Local relational catalogue, users, build records, game requirement tables | File-based storage avoids operating a database server for a local/demo app. |
| HTML5 / Jinja templates | No package version specified | Pages in `templates/`; Flask renders templates | Server-rendered pages keep frontend setup simple. |
| CSS | No package version specified | Styles and animation effects under `static/css/` and `static/animations.css` | Browser-native layout and visual styling. |
| Vanilla JavaScript | No package version specified | Browser interactions and API calls under `static/js/` | No Node package manifest or frontend build tool is present. |
| `gunicorn>=21.2.0` | Minimum 21.2.0 | WSGI deployment command in `Procfile` | Conventional production WSGI server for Linux hosting. |
| `openai>=1.3.0` | Minimum 1.3.0 | Optional client code in game analysis | Supports the intended external LLM integration; current analyzer disables API use by default. |
| `requests>=2.31.0` | Minimum 2.31.0 | HTTP calls, including game catalogue integration and retailer lookup paths | Provides outbound HTTP for external data. |
| `numpy>=1.21.0`, also `numpy>=1.24.0` | Conflicting lower bounds; effective resolver must satisfy both | Numerical features in ML services | Array and numeric support for experimental modeling. Duplicate declaration should be cleaned up. |
| `scikit-learn>=1.3.0` | Minimum 1.3.0 | Classifiers/regressors/scalers and some ML workflows | Provides standard ML algorithms used by the ML modules. |
| `joblib>=1.3.0` | Minimum 1.3.0 | Serialize selected scikit-learn models | Persists trained estimators between runs. |
| `scipy>=1.11.0` | Minimum 1.11.0 | Scientific-computing dependency, likely pulled in by ML stack | No direct usage was established from the main route path. |
| `sentence-transformers>=2.2.0` | Minimum 2.2.0 | Embedding-based game similarity module | Enables semantic similarity beyond string matching. |
| `python-dotenv>=1.0.0` | Minimum 1.0.0 | Loads `.env` for optional settings such as `OPENAI_API_KEY` | Keeps local secrets out of source code. |
| `python-socketio>=5.9.0`, `python-engineio>=4.7.0` | Minimums as listed | Dependencies are declared | No active Socket.IO server wiring was found in the Flask app; verify whether they are needed. |

No `package.json`, lockfile, Dockerfile, or frontend package manager manifest appears in the project listing. There is no declared payment service. Third-party service integrations visible in code include optional OpenAI code, a Steam/community game database request path, and retailer-search requests. The exact current availability, access terms, and response accuracy of those services are not established by the source.

### Database, hosting, and external services

- **Database:** SQLite at `backupprojectk/database.db`; the path is derived from `server/utils/db.py` relative to that module.
- **Hosting hints:** `Procfile` contains `web: gunicorn run:app`; `runtime.txt` pins Python 3.10.12. README and deployment guides mention Replit/Render. These files indicate intended deployment options, not a verified live deployment.
- **External API/config:** `.env.example` defines `OPENAI_API_KEY`. The OpenAI game analyzer sets `use_openai_api = False`, so even a configured key does not currently turn on its API call path. The fetcher code contains retailer requests; game data code contains an external games endpoint. No credentials or API keys should be committed.

## 3. Architecture

### High-level structure

The app follows a small layered architecture: Flask route handlers parse HTTP input, service modules apply business rules, and utility code opens SQLite connections. Templates and static assets provide the browser UI. Some newer features have separate heuristics, hardcoded data, caches, and ML classes, so the repository is a collection of related flows rather than one single recommendation pipeline.

```mermaid
flowchart LR
  U[Browser user] -->|HTML page request| F[Flask app factory]
  U -->|JSON fetch| R[Registered Flask blueprints]
  F --> T[Jinja templates]
  T --> S[Static CSS and JavaScript]
  R --> SV[Services: parts, compatibility, pricing, builds]
  SV --> DB[(SQLite database.db)]
  R --> AI[AI / game / ML services]
  AI --> DATA[Local catalogues, games_cache.json, model files]
  AI -. optional outbound calls .-> EXT[OpenAI / game source / retailer sites]
```

### Request flow

1. `run.py` imports `create_app()` from `server.app` and exposes `app` for WSGI use.
2. `create_app()` configures Flask templates/static directories, initializes the DB, and attempts to register blueprints with per-blueprint exception handling.
3. A page route returns a Jinja template. Browser scripts call JSON endpoints (where wired in the relevant page script).
4. A blueprint validates/extracts request fields and calls a service. Services query SQLite through `server.utils.db` or use local/external catalogues.
5. The handler serializes the result with `jsonify`. Errors are inconsistently caught locally or handled through app-level handlers.

### Important folders and files

| Path | Purpose |
|---|---|
| `run.py` | Main Flask entry point; creates module-level `app`; development server binds to `127.0.0.1:5000`. |
| `wsgi.py` | Alternate WSGI entry point creating `app` for Gunicorn-like servers. |
| `server/app.py` | App factory, route/blueprint registration, page routes, security headers and error handlers. |
| `server/routes/` | API endpoint modules: auth, parts, builder, compatibility, AI build, ML, game data/search, and generic search. `pcbuild.py` exists but is not included in the registration list. |
| `server/services/` | Database access/business logic, compatibility, price analysis, build selection, retailer/global component lookup, AI/game analysis and ML service wrappers. |
| `server/ml/` | Lower-level classifier, price/FPS prediction, and game similarity implementations. |
| `server/models/` | Simple Python data classes for CPU, GPU, and motherboard serialization. These are not a full ORM. |
| `server/utils/db.py` | SQLite path, connection/context manager, `CREATE TABLE IF NOT EXISTS` statements and row conversion. |
| `populate_db.py` | Inserts sample parts after calling `init_db()`; repeated execution is not made idempotent in the shown insert loops. |
| `templates/` | 24 HTML files including login, landing, builders, AI flows, saved pages, and test/preview pages. |
| `static/js/` | Browser behavior (`builder.js`, login effects, intro text, global effects). |
| `static/css/`, `static/animations.css` | Visual styling/animation. |
| `database.db` | Checked-in SQLite file. At inspection it contained 16 CPUs, 16 GPUs, 12 motherboards, 12 each of RAM/storage/PSU/case/cooling, 16 saved builds, 6 users, and empty `domain_requirements` and `game_requirements`. |
| `data/temporary_pc_parts.json` | Supplemental temporary catalogue, exposed by a route; not the main active price catalogue. |
| `games_cache.json` | Local cached game data used by game search paths. |
| `.env.example` | Placeholder for OpenAI key; copy to `.env` only if needed and supply a real secret privately. |
| `requirements.txt`, `runtime.txt`, `Procfile` | Python dependency declarations and deployment hints. |
| Root and app-level `README.md`, `RUNNING.md`, `QUICKSTART.md`, `DEPLOYMENT_*` | Human docs, some of which have stale or conflicting details; consult code for actual routes. |
| `test_*.py`, `verify_*.py`, `debug_*.py`, `run_*`, `*_server.py` | Numerous tests, diagnostics and alternate launchers. They are not all part of the production request path. |

### API route inventory

The following endpoint list comes from decorators in the route source. Bodies/responses are summarized from handler code; response details vary by success and error paths. `GET` endpoints usually return JSON arrays or objects. `POST` endpoints generally accept JSON. Only the blueprint modules registered by `server/app.py` are directly available through the normal app factory.

| Method | Route | Purpose / input | Result |
|---|---|---|---|
| POST | `/api/auth/register` | JSON: email, username, password | Created user id, or validation/conflict error. |
| POST | `/api/auth/login` | JSON: email, password | User object, guest object, or login error. The current behavior is demo/guest oriented; see security section. |
| POST | `/api/auth/check-email` | JSON: email | `{available: boolean}`. |
| POST | `/api/auth/check-username` | JSON: username | `{available: boolean}`. |
| GET | `/api/parts/cpu` | List CPUs | Array of CPU rows. |
| GET | `/api/parts/gpu` | List GPUs | Array of GPU rows. |
| GET | `/api/parts/motherboard` | List motherboards | Array of rows. |
| GET | `/api/parts/ram` | List RAM | Array of rows. |
| GET | `/api/parts/storage` | List storage devices | Array of rows. |
| GET | `/api/parts/psu` | List PSUs | Array of rows. |
| GET | `/api/parts/case` | List cases | Array of rows. |
| GET | `/api/parts/cooling` | List coolers | Array of rows. |
| GET | `/api/parts/cpu/<cpu_id>/compatible-motherboards` | CPU id path parameter | Motherboards matching the CPU socket; 404 if CPU not found. |
| GET | `/api/parts/temporary-catalog` | Read supplemental JSON catalogue | `{status, active, source, catalog}`. Path can prefer a user Downloads file if present, otherwise project JSON. |
| GET | `/api/parts/search?q=...&type=...&limit=...` | Query (minimum 2 chars), optional type and result limit | `{success, query, count, results}` from global fuzzy search. |
| GET | `/api/builder/parts` | No body | `{success, parts}` grouped by component category. |
| POST | `/api/builder/validate` | IDs: `cpu_id`, `motherboard_id`, optional GPU/PSU/case/RAM/cooling ids | `{compatible, errors, warnings}`. CPU and motherboard are required. |
| POST | `/api/builder/price` | Component ids including optional storage | `{total_price, breakdown, suggestions, components, currency, display_currency, conversion_rate, price_source}`. Raw total is USD. |
| POST | `/api/builder/save` | Build name and total price in handler; implementation saves null component ids | `{success, build_id}`. |
| POST | `/api/builder/save-build` | Build metadata and `suggested_parts` or direct component values | Saves a serialized architecture in `suggested_parts`; returns build id/message. Requires DB columns absent from the initializer’s CREATE statement. |
| GET | `/api/builder/builds` | No body | List saved-build rows. |
| GET | `/api/builder/build/<id>` | Build id | Build row plus linked component details; 404 when absent. |
| DELETE | `/api/builder/build/<id>` | Build id | `{success: true}` after delete; handler does not check affected-row count. |
| POST | `/api/builder/recommend/<component_type>` | Existing selections as JSON values/names | Up to five recommended component IDs based on limited compatibility scoring. |
| POST | `/api/builder/compatibility` | Component names/IDs depending on handler implementation | Compatibility result plus suggestions. This belongs to separately registered `compatibility` blueprint under same `/api/builder` prefix. |
| POST | `/api/builder/check` | JSON build values | Secondary compatibility check handler. |
| GET | `/api/ai/domains` | No body | Domain names/spec targets. |
| POST | `/api/ai/check-budget` | Domain and budget | Budget sufficiency, allocation and message. |
| POST | `/api/ai/suggest-build` | Domain, optional game and budget | Suggested parts, cost and compatibility/budget metadata from `AIBuildService` and `PCBuildAgent`. |
| GET/POST | `/api/ai/game-requirements` | Game name via query/body | Game requirements from analyzer. |
| POST | `/api/ai/game-build-recommendation` | Game/budget JSON | Game-based build recommendation. |
| POST | `/api/ai/validate-pc-for-game` | Game and PC specs JSON | Requirements comparison result. |
| GET/POST | `/api/ai/search-games` | Search query | Matching game records. |
| GET | `/api/games/search` | Query parameters | Game catalogue search. |
| GET | `/api/games/popular` | No body | Popular titles. |
| GET | `/api/games/apps/<domain>` | Domain path | Apps/game data for domain. |
| GET | `/api/games/metrics/<domain>` | Domain path | Performance metrics data. |
| GET | `/api/games-search/search` | Query parameters | Cached game search with fuzzy matching. |
| GET | `/api/games-search/autocomplete` | Query parameters | Autocomplete suggestions. |
| GET | `/api/games-search/suggest` | Query parameters | Search recommendations. |
| GET | `/api/games-search/popular` | No body | Popular cached games. |
| GET | `/api/games-search/stats` | No body | Cache/data statistics. |
| GET | `/api/ml/health` | No body | ML-service readiness information. |
| POST | `/api/ml/predict-component-price` | Component features/type | Price estimate from model or fallback. |
| POST | `/api/ml/predict-build-cost` | CPU/GPU/RAM/storage feature objects | Estimated build cost. |
| POST | `/api/ml/classify-game-requirements` | Game name/features | Classification, specs, and predicted FPS. |
| POST | `/api/ml/recommend-build` | Domain, budget and optional game requirements | Cluster-based build recommendation. |
| POST | `/api/ml/get-ai-optimized-build` | Game/domain/budget | Combined classifier + recommender + cost estimate. |
| POST | `/api/search/component` | JSON query and optional component_type | Live retailer fetch first, AI/local fallback. |
| POST | `/api/search/all` | JSON query | Multi-category AI/local component matches. |

**Defined but not registered:** `server/routes/pcbuild.py` defines `POST /api/pcbuild/build`, `POST /api/pcbuild/validate-budget`, and `GET /api/pcbuild/domains`. They cannot be reached through the normal `create_app()` unless registered elsewhere by a different launcher. Verify before claiming them as working endpoints.

**Page routes:** `/`, `/login`, `/signup`, `/home`, `/integrated-builder`, `/ai-domain-selection`, `/ai-game-input`, `/ai-suggestions`, `/performance-analysis`, `/summary`, `/manual-domain-selection`, `/manual-goal-input`, `/manual-builder`, `/3d-builder`, `/builder`, `/saved`, `/mode-selection`, `/compare`, `/preview8`, and `/health` are explicitly declared in `server/app.py`. A catch-all also tries to render `<path>.html` for other paths.

## 4. How it works

### Manual build flow

1. The user opens a builder page served from `templates/`.
2. The browser asks `/api/builder/parts` for the parts catalogue or calls category endpoints.
3. Component selection provides IDs/names used in subsequent API requests. A separate CPU-specific endpoint filters motherboards by socket.
4. `/api/builder/validate` loads selected SQLite rows and checks required CPU/board, socket, RAM type/capacity, PSU headroom, GPU case length, PSU/case advisory, and cooler TDP/socket warnings.
5. `/api/builder/price` sums catalogue prices and returns a breakdown, suggestions, and currency metadata. The DB catalogue prices are treated as USD and the response advertises a conversion rate of 83 for INR display.
6. The user saves a build through `/save` or `/save-build`; the code paths differ materially. `/save` writes no selected part IDs; `/save-build` writes a JSON architecture and depends on extra columns.
7. Saved builds can be listed, inspected, and deleted through `/api/builder/builds` and `/api/builder/build/<id>`.

### AI / game-oriented flow

`/api/ai/suggest-build` delegates to `AIBuildService`, which uses a cache and `PCBuildAgent` for its core recommendation path. The agent selects components using hardcoded local INR catalogue data, domain/budget allocation and validation. Game analysis uses a large hardcoded popular-game data set, optional cached Steam-like game records, and generic fallback generation. The `OpenAIGameAnalyzer` contains OpenAI client code, but explicitly sets API use off by default. The application thus should not be described as making an active GPT call in its default configuration.

### Search flow

- `/api/parts/search` uses `GlobalPartsService` for local/global-spec fuzzy matching.
- `/api/search/component` detects or accepts a component category, tries `RealtimeComponentFetcher`, then falls back to `AIComponentSearch`.
- `RealtimeComponentFetcher` contains retailer-specific request/parsing methods. Code presence does not prove a retailer allows scraping, returns current stock/price, or that all responses are live and reliable.
- Game search includes a `games_cache.json` reader and fuzzy string matching. Separate `GameDatabaseService` code attempts an external game API; credentials and live connectivity must be verified.

### Database schema

The project uses plain `sqlite3`, raw SQL with parameter placeholders for most lookups, and dictionary-like `sqlite3.Row` objects. There is no ORM or migration framework.

| Table | Fields (from checked-in database) | Relationships/notes |
|---|---|---|
| `cpu` | `id`, `name`, `socket_type`, `cores`, `threads`, `base_clock`, `turbo_clock`, `tdp`, `price`, `manufacturer` | Primary key `id`; referenced by saved builds. |
| `gpu` | `id`, `name`, `vram_gb`, `vram_type`, `power_draw`, `length_mm`, `price`, `manufacturer`, `memory_speed_mhz` | Referenced by saved builds. |
| `motherboard` | `id`, `name`, `chipset`, `socket_type`, `ram_type`, `max_ram_gb`, `form_factor`, `price`, `manufacturer` | Socket and memory compatibility values. |
| `ram` | `id`, `name`, `size_gb`, `type`, `speed_mhz`, `price`, `manufacturer`, `modules` | Referenced by saved builds. |
| `storage` | `id`, `name`, `type`, `capacity_gb`, `speed_rpm_or_mbps`, `price`, `manufacturer` | Speed column accommodates unlike storage units. |
| `psu` | `id`, `name`, `wattage`, `efficiency_rating`, `price`, `manufacturer`, `modular` | `modular` is declared `BOOLEAN` in CREATE SQL (SQLite affinity). |
| `pc_case` | `id`, `name`, `max_gpu_length_mm`, `form_factor`, `price`, `manufacturer`, `max_psu_wattage` | Case fit/advisory checks. |
| `cooling` | `id`, `name`, `type`, `socket_type`, `tdp_rating`, `price`, `manufacturer` | Cooler socket and TDP checks. |
| `saved_build` | `id`, `build_name`, component id columns, `total_price`, `created_at`, `suggested_parts`, `domain`, `game_name` | Component columns reference the part tables in the initializer; the three trailing metadata columns exist in the checked-in DB but are missing from its `CREATE TABLE` definition. |
| `domain_requirements` | `id`, `domain_name`, `min_cpu_cores`, `min_gpu_vram`, `min_ram_gb`, `min_storage_gb`, `recommended_psu_wattage`, `description` | `domain_name` declared unique. Empty in current DB. |
| `game_requirements` | `id`, `game_name`, minimum/recommended CPU cores, GPU VRAM, RAM, low/high estimated budget, release year | No unique constraint or indexes shown. Empty in current DB. |
| `ai_build_history` | `id`, `domain`, `game_or_task`, `budget`, suggested component ID columns, `total_suggested_price`, `created_at` | The table exists but code inspected does not establish active writes to it. |
| `users` | `id`, `email`, `username`, `password`, `created_at`, `updated_at` | Unique email and username. `password` stores a SHA-256 digest per auth code, not a salted password hash. |

At inspection, `saved_build` has the metadata columns `suggested_parts`, `domain`, and `game_name`, absent from `init_db()`’s SQL. Because `CREATE TABLE IF NOT EXISTS` does not alter existing tables, a fresh DB created only from that code will not have them, while the checked-in DB does. This can make `/api/builder/save-build` fail on a fresh setup. Treat it as an observed schema/migration inconsistency.

### Authentication and security

- `/api/auth/register` validates email format, username length (at least 3), and password length (at least 6), with at least one uppercase letter and one digit.
- Passwords are hashed using plain SHA-256 with no salt or work factor. This is unsuitable for production password storage; use a password-hashing scheme designed to resist offline guessing.
- Login returns a user JSON object but does not create a server-side session, issue a signed token, or establish authorization in the shown route. Unknown emails are accepted as guests; DB errors also fall back to guest login. A hardcoded demo credential exists.
- Saved builds are global in the shown DB/API: no `user_id` field or ownership check appears in the schema/service. Authentication is therefore not enforced for build access.
- SQL queries shown generally use `?` parameters, which helps avoid SQL injection in those statements. Some dynamic service SQL and search paths should still be audited.
- `server/app.py` adds `X-Content-Type-Options: nosniff` and `X-Frame-Options: SAMEORIGIN`. No evidence was found for CSRF protection, rate limiting, secure cookies/session management, a Content Security Policy, or enforced HTTPS at the app layer.
- The catch-all and 404 handler sometimes return HTTP 200 fallback HTML for missing pages, which impairs correct HTTP semantics and monitoring.
- `.env.example` contains only a placeholder key. Do not put real API credentials in source control.

## 5. Key code concepts

### Main classes and functions

- **`create_app()` — `server/app.py`:** Constructs Flask, configures directories/settings, initializes SQLite, registers blueprints and pages, and installs headers/error handlers. Registration errors are logged and swallowed, so a server can start with missing API groups.
- **`get_db_connection()`, `get_db()`, `init_db()` — `server/utils/db.py`:** Create SQLite connections, return row objects, optionally manage commit/rollback, and create tables if absent. Many services use direct connections rather than the context manager, so cleanup/transaction patterns vary.
- **`PartService`:** Reads each catalogue category ordered by price, returns all categories, and finds boards for a CPU socket.
- **`CompatibilityEngine.validate_build()`:** Loads selected records and applies rule checks. Errors invalidate the build; PSU near-80%-load and case PSU fit/cooling are warnings under the coded rules.
- **`PricingService.analyze_build()`:** Loads selected records, sums component values, returns breakdown, heuristics, and declares USD plus INR conversion metadata. It does not use live retailer prices.
- **`BuildService`:** Inserts, lists, loads and deletes build records; detail lookup loads each selected component in separate queries.
- **`AIBuildService`:** Maps normalized domain requests to budget checks and a cached build suggestion, delegates build assembly to `PCBuildAgent`, and includes heuristic catalogue compatibility assessment.
- **`PCBuildAgent`:** Holds hardcoded part catalogues, per-domain weights, minimum budget tiers, build selection/validation, and INR price metadata. Its existence is distinct from route registration: the `pcbuild` blueprint is omitted in `create_app()`, though the AI route imports its service.
- **`OpenAIGameAnalyzer`:** Uses local/hardcoded game entries, can load cached game records, has generic fallback requirements, and contains an optional OpenAI branch disabled via `use_openai_api = False`.
- **`GlobalPartsService` / `AIComponentSearch` / `RealtimeComponentFetcher`:** Three different search strategies: local database/hardcoded specs with fuzzy matching, local fallback lookup, and retailer request parsing.
- **ML services and `server/ml/`:** Include Naive Bayes-style game classification, K-means-like clustering/recommendation, regression/ensemble price estimation, FPS prediction, and sentence-transformer game similarity. Several modules train or fall back to hardcoded heuristic outputs; do not imply accuracy without evaluating their training data and metrics.
- **Simple model classes `CPU`, `GPU`, `Motherboard`:** Convert fields to dictionaries. Most DB/service flows pass SQLite rows/dicts directly instead of consistently using these model classes.

### Algorithms and patterns

- **App factory + blueprints:** Modular route registration grouped by concern.
- **Service layer:** Route handlers are intended to delegate calculations and DB operations to service classes.
- **Rule-based compatibility:** Exact string comparisons for sockets and RAM type, numeric bounds for capacity/power/length/TDP.
- **Budget allocation:** Domain-specific component percentages and minimum budgets in recommendation code.
- **Fuzzy matching:** Token/string similarity and hand-coded thresholds for component and game search.
- **Recommendation scoring:** Limited rules assign scores and return a top-five list, rather than a learned ranking model in the manual builder route.
- **ML experiments:** Clustering, classification, ensemble/tree estimates and embedding similarity appear in source. Some algorithms are reimplemented manually in `server/services` while others use scikit-learn in `server/ml`.
- **Caching:** In-memory dictionary caches and JSON file caching reduce repeated work, but persistence, invalidation, concurrency, and multi-worker behavior need review.

## 6. How to run it

### Local setup

Run commands from `backupprojectk`, because the root `run.py` changes directory to that folder before importing its `run` module.

```powershell
cd "E:\B.TECH\project\Virtual Pc Builder\backupprojectk"
py -3.10 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python populate_db.py   # optional for a new/empty database; inspect first to avoid duplicate sample rows
python run.py
```

Open `http://127.0.0.1:5000/`. `run.py` uses Flask's development server, debug off, no reloader, threaded mode, and binds loopback only. For deployment, the repository's `Procfile` says `gunicorn run:app`; this command expects to run from the `backupprojectk` directory. The alternate `wsgi.py` also creates `app`.

### Environment variables

- `OPENAI_API_KEY`: optional placeholder in `.env.example`; the OpenAI analyzer currently disables its API branch by default.
- No Flask `SECRET_KEY` is configured in `server/app.py`, and the shown authentication does not use Flask sessions.
- Other external service credentials should be verified from service implementations and deployment configuration before promising that integrations run.

### Setup cautions

- `requirements.txt` has duplicate NumPy declarations and only minimum versions for most packages; use a lockfile for reproducible deployment.
- The root-level `run.py` creates the working directory then imports `run`; the canonical project entry is `backupprojectk/run.py`.
- `init_db()` creates missing tables but does not migrate existing schemas. The checked-in DB includes `saved_build` columns missing from the initializer.
- `populate_db.py` inserts sample parts and should not be rerun blindly against an already populated DB; inspect its remaining insertion logic for `DELETE`/deduplication (none was observed in the shown opening section).
- A local `.venv` exists in the workspace, but in this environment its Python launcher pointed to a missing Python installation. Recreate it with an installed Python 3.10 interpreter if the run command fails.

## 7. Challenges and improvements

### Likely engineering challenges represented by this code

- Keeping compatibility rules consistent across the manual engine, AI catalogue checks, and recommendation services.
- Harmonizing part identities and currency across SQLite USD reference prices, INR recommendation catalogues, local spec datasets, and external retailer responses.
- Maintaining data quality for hardware specifications and game requirements as products change.
- Handling unstable external pages/APIs, parsing failures, timeouts, rate limits, and source attribution for prices.
- Avoiding SQLite lock/contention when deployed with multiple workers and coordinating in-memory caches across processes.
- Managing a large number of overlapping scripts, alternate servers, legacy UIs, and route modules without a single canonical runtime path.

### Current limitations observed

- The security model is demo-grade: SHA-256 password digest, guest fallback for unknown users/database errors, no token/session or authorization checks, and builds are not user-scoped.
- There is no schema migration mechanism; checked-in DB and initializer differ.
- The `/api/builder/save` handler saves null component IDs, while the richer `/save-build` depends on extra schema columns.
- `pcbuild` routes are not registered by `create_app()` despite code and frontend helper routes existing.
- Error handling can mask missing routes with HTTP 200 fallback pages; blueprint registration errors can leave partial service.
- There is no clear unified source of truth for pricing; much of the product data and game requirements are hardcoded or cached.
- Optional OpenAI code is disabled by a hardcoded flag; ML quality is not substantiated by visible production evaluation in the route code.
- `requirements.txt` is not locked and contains duplicate NumPy constraints; no automated frontend build or packaging manifest exists.
- Test/debug/launcher files are numerous; the intended test suite and supported entry point are unclear.
- No evidence from the code alone establishes current cloud deployment, retailer/API permission, production monitoring, or operational guarantees.

### Improvements to propose in an interview

1. Make `create_app()` the sole application factory and register/test every intended blueprint explicitly; remove stale launchers after confirming dependencies.
2. Add versioned migrations (for example Alembic or a small explicit SQLite migration runner), constraints, indexes, and a reproducible seed process.
3. Use `werkzeug.security` password hash/check functions or Argon2/bcrypt; issue sessions/tokens, enforce authorization, scope builds to users, and remove guest-on-error behavior.
4. Add CSRF controls for cookie-authenticated writes, rate-limit auth/search endpoints, validate request schemas, configure secure headers/CSP, and require HTTPS behind a trusted proxy.
5. Establish one canonical part schema and normalized currency/price provenance, with timestamps, vendor/source, freshness, and clear reference-vs-live distinctions.
6. Put external calls behind adapters with timeouts, retries/backoff, circuit breakers, caching, and explicit source/last-updated metadata. Prefer supported APIs over brittle HTML scraping.
7. Add tests around socket/RAM/power/case rules, schema upgrades, API contracts, authentication, and browser flows. Track model metrics and compare ML recommendations with simple baselines before exposing confidence.
8. Move toward PostgreSQL for multi-user concurrent production workloads, add database pooling/transactions, and replace process-local caches with a shared cache only when scale requires it.
9. Add structured logs, health/readiness checks that cover DB and dependencies, metrics, and clear 4xx/5xx semantics.
10. Pin a dependency lockfile and add CI for linting, security scanning, and supported Python versions.

## Things to verify

These are unresolved by source inspection and should be checked before an interview claim:

- Whether the app is actually deployed anywhere, and which deployment target is current. `Procfile`, `runtime.txt`, and old deployment docs are hints only.
- Whether routes in `server/routes/pcbuild.py` are registered in another alternate server not used by the canonical app.
- Whether `/api/builder/save-build` succeeds on a clean database. Its required columns are absent from the initializer but present in the checked-in DB.
- Which frontend templates and scripts are the supported production UI. The repository has multiple generations, preview/test pages, and older docs.
- Which endpoints are actively called by current JavaScript and what exact request shape each page sends. Several docs appear stale, and routes accept differing field formats.
- Whether external game/retailer requests still work, are permitted, and provide real-time prices. No live behavior was independently confirmed.
- Whether any OpenAI or ML calls are enabled in the production configuration. The analyzer source explicitly disables OpenAI API use; installed models/data and deployment environment are not confirmed.
- Whether user registration/login is intended as a demo only. Current unknown-user and DB-error guest behavior makes it unsuitable as secure authentication.
- Whether `populate_db.py` deletes/deduplicates old rows later in the file, and whether a clean setup can safely rerun it.
- Which tests are authoritative and pass in the supported environment. Numerous `test_*.py`, `verify_*.py`, and debug scripts exist, but they are not a single declared CI suite.
- Whether prices in the checked-in DB are consistently USD as intended. `PricingService` treats them as USD and an old README says so; recommendation services use a separate INR catalogue.
- Whether stored `saved_build.total_price` uses USD or INR in each save path. The endpoint paths have different sources and no common currency enforcement.
- Whether the checked-in DB was generated by an untracked migration/manual alteration; no migration script was identified.

## 8. Interview preparation

### 30-second explanation (first person)

“I built a Flask web app that helps people plan a PC build. The browser lets users browse parts, and the backend reads a SQLite catalogue to check basics like CPU and motherboard socket, RAM type and capacity, PSU headroom, and GPU case clearance. It also estimates build cost and supports saved configurations. I added separate game-based and AI/ML recommendation experiments, and while reviewing the project I identified areas I would harden next, especially authentication, schema migrations, and making pricing sources consistent.”

### 2-minute explanation (first person)

“I built Virtual PC Builder as a Python and Flask application with a server-rendered HTML interface and vanilla JavaScript. I organized the backend around Flask blueprints, service classes, and a SQLite database. The catalogue stores specifications for CPUs, GPUs, motherboards, memory, storage, power supplies, cases, and cooling. For a manual build, the browser loads parts, sends selected IDs to the backend, and the compatibility service checks socket matching, RAM type/capacity, estimated power with a 150-watt buffer, GPU length against case clearance, and cooler TDP. The pricing service sums the reference catalogue and returns a breakdown and heuristic suggestions. Users can save and retrieve builds.

“I also explored recommendation flows by budget and workload/game. The AI build route delegates to a domain-aware build service and a local INR catalogue. Game analysis uses local/cached entries and generic fallback logic; the OpenAI client path is present but disabled by default. There are also fuzzy search and experimental machine-learning modules for classification, clustering, price estimates, FPS estimates, and semantic game similarity. I would describe those as experimental rather than claim model quality without evaluation. A code review also showed important production gaps: authentication currently accepts guest logins, password hashes are plain SHA-256, saved builds are not scoped to users, and the checked-in database schema is ahead of the initializer. My next steps would be migrations, secure authentication/authorization, tests for API and compatibility behavior, and one documented source of truth for prices.”

### 25 likely interview questions with sample answers

1. **What problem does the project solve?**  
   “It helps people assemble a PC from a catalogue while catching a subset of compatibility mistakes and estimating the cost. It also experiments with workload/game-based recommendations.”

2. **Why did you choose Flask?**  
   “The app has a modest server-rendered UI and JSON API. Flask’s routing, templates, and blueprints let me build that without a larger framework. For a production evolution, I would make configuration, validation, and extensions more explicit.”

3. **How is the app structured?**  
   “`server/app.py` creates the app and registers blueprints; routes parse requests, services implement database and recommendation logic, and `server/utils/db.py` owns SQLite setup. Templates and static JavaScript/CSS implement the browser experience.”

4. **Why SQLite? What would change at scale?**  
   “SQLite makes a local demo easy to run and has no separate DB service. For concurrent multi-user production traffic, I would migrate to PostgreSQL, add proper migrations and connection/pool management, and measure whether reads or writes are the bottleneck.”

5. **How do you check CPU/motherboard compatibility?**  
   “The manual compatibility engine loads both selected rows and compares their `socket_type` values. It returns an error and marks the build incompatible when they differ.”

6. **What compatibility rules exist?**  
   “Socket equality; RAM type and maximum capacity; PSU sizing based on CPU TDP plus GPU draw plus 150 W; GPU length versus case limit; a PSU/case wattage warning; and cooler socket/TDP warnings.”

7. **Why separate errors and warnings?**  
   “The code treats definite rule failures such as a mismatched socket or insufficient PSU wattage as blocking errors. Near-capacity power and uncertain physical/cooling fit are warnings. I would document and validate these thresholds against real hardware guidance.”

8. **How is pricing calculated?**  
   “`PricingService` loads each selected component and sums its stored `price`, returning category breakdown and suggestions. It labels the total USD and includes an INR display conversion rate of 83. That is a reference conversion, not a live quote.”

9. **How do you avoid SQL injection?**  
   “Most lookups use SQLite `?` placeholders. I would still audit every dynamic query and make parameterized SQL a code-review rule, particularly in search code.”

10. **How are builds persisted?**  
    “`BuildService` inserts component IDs and a total into `saved_build`; it can also store a serialized build architecture. The schema has foreign keys in the initializer for component IDs, although enforcement and consistency need to be verified. Two save endpoints behave differently.”

11. **What is a bug or inconsistency you found?**  
    “The checked-in database has `suggested_parts`, `domain`, and `game_name` columns on `saved_build`, but `init_db()` does not create them. Since `CREATE TABLE IF NOT EXISTS` is not a migration, a fresh DB can fail when the richer save route inserts those fields.”

12. **Is the login flow production-ready?**  
    “No. It is demo-grade. It stores SHA-256 digests, accepts unknown users as guests, falls back to guest on database errors, and does not issue a session/token or authorize build operations. I would replace hashing, remove fail-open behavior, and enforce user ownership.”

13. **Do users own their saved builds?**  
    “Not in the schema and service shown. There is no `user_id` column or ownership filter. That is a key addition before multi-user release.”

14. **What role does OpenAI play?**  
    “There is an OpenAI client in the game analyzer and an environment variable example, but the code sets `use_openai_api` to false. In the default path it relies on local data and fallback generation, so I would not claim active LLM-powered results.”

15. **What does the ML part do?**  
    “It contains game classification, build clustering/recommendation, price and FPS estimation, and embedding-based similarity. Some code uses scikit-learn; other service code has hand-built algorithms. I would call it an experimental area until data provenance, held-out evaluation, and runtime behavior are documented.”

16. **How would you evaluate build recommendations?**  
    “I would build a curated set of workload and price constraints, compare recommendations with a simple rule-based baseline, measure budget adherence and compatibility violations, get domain review, and test robustness on unseen component names. I would avoid claiming quality from training accuracy alone.”

17. **How do you handle external retailer failures?**  
    “The component search route tries a real-time fetcher and falls back to a local AI-style catalogue. To harden it, I would set timeouts, retries with backoff, cache responses with freshness timestamps, and return source and confidence so users can distinguish a fallback from a live quote.”

18. **How do you prevent stale prices?**  
    “The current reference catalogue is local and not inherently current. I would store source, currency, observed-at time, and a price type for each value, expire live prices, and clearly label estimates.”

19. **What does the 150 W PSU buffer mean?**  
    “The engine computes CPU TDP + GPU power draw + 150 W, then compares that with PSU wattage. This is a simple heuristic, not a detailed transient-load or connector validation model.”

20. **How is the project tested?**  
    “There are many test, verify, and debug scripts. I would first identify the canonical suite, then organize it into unit tests for rules/services, API tests with a temporary database, and a small end-to-end browser flow in CI. I would not infer that all scripts pass just because they exist.”

21. **How would you improve error handling?**  
    “I would use consistent error schemas and status codes, validate JSON types at the boundary, avoid swallowing blueprint-registration failures, and make 404 responses return actual 404s. The current fallback HTML can make broken routes look successful.”

22. **What is the biggest scalability concern?**  
    “SQLite write contention and in-memory caches under multiple workers are concerns. The caches are process-local, and each worker can duplicate state. I would measure first, then use PostgreSQL and a shared cache if request volume justifies it.”

23. **Why is the route/service split useful?**  
    “It keeps HTTP parsing and response formatting out of core rules and data retrieval. It also makes rule logic easier to unit-test. Some modules are inconsistent, so I would apply the pattern uniformly and inject dependencies for tests.”

24. **What was challenging?**  
    “The domain combines many component constraints and multiple data sources with different currencies and reliability. Keeping the rules, IDs, prices, and fallback behavior consistent across manual, AI, and search paths is the main challenge.”

25. **What would you do differently if starting again?**  
    “I would define a single canonical build and component schema, security model, and supported route map first; add migrations and tests before building multiple UI flows; then implement recommendations behind a measured baseline and clear price-source metadata.”

### 10 tricky technical questions

1. **Does `CREATE TABLE IF NOT EXISTS` update a table when the schema changes?**  
   “No. It only creates a missing table. Existing tables remain unchanged, which explains why the checked-in DB can have extra columns the initializer lacks. A migration is required.”

2. **Is SHA-256 suitable for password storage?**  
   “No. It is fast and unsalted in this code, which makes offline guessing easier. Passwords need a slow, salted password-hashing function such as Argon2id, bcrypt, or Werkzeug’s password helpers with appropriate parameters.”

3. **Are SQL placeholders valid for table or column names?**  
   “No. Placeholders bind values, not SQL identifiers. If identifiers must vary, they should come from a strict allowlist and be quoted safely; ordinary user values should remain parameterized.”

4. **What does Flask’s app factory buy us?**  
   “It creates an app instance that can be configured differently in tests and deployment. Here the factory exists, but module-level startup, eager DB initialization, and swallowed blueprint errors reduce some of those benefits.”

5. **What is a Flask blueprint?**  
   “A blueprint groups routes and related handlers so they can be registered on an app under a prefix. A route in a blueprint file is not active until the blueprint is registered.”

6. **What is WSGI and why Gunicorn?**  
   “WSGI is the Python interface between a web app and a server. Gunicorn runs the Flask WSGI application with worker processes; the `Procfile` points to `run:app`. SQLite and per-process caches need careful consideration with multiple workers.”

7. **What is the difference between `request.json` and safe input validation?**  
   “`request.json` attempts JSON parsing, but it does not validate that the payload is an object or that fields have the right types/ranges. Handlers should validate a schema and return 400 errors consistently.”

8. **Does `threaded=True` make the database code safe for all concurrency?**  
   “No. It allows concurrent request handling, but SQLite still has write-lock behavior, each connection has lifecycle concerns, and the app’s in-memory shared caches may not be thread-safe. Concurrency behavior should be tested.”

9. **What does a model confidence score mean?**  
   “Only that a model emitted a score under its own definition. It is not necessarily calibrated probability. I would inspect the implementation, test calibration on held-out representative data, and explain the score’s limits to users.”

10. **Why can fuzzy matching return a misleading component?**  
    “Text similarity is not hardware compatibility. Similar names can differ by socket, generation, memory type, or capacity. Search should rank candidates, then exact structured attributes and source provenance should be checked independently.”

### Key terms to be ready to explain

- **Flask app factory:** Function that constructs/configures an app instance rather than relying only on one global app.
- **Blueprint:** Group of routes registered onto a Flask application, often with a URL prefix.
- **WSGI:** Standard interface used by Python web applications and servers such as Gunicorn.
- **ORM vs raw SQL:** ORM maps records to objects; this code primarily uses direct `sqlite3` queries and row-to-dict conversion.
- **Parameterized query:** SQL statement with bound values to prevent user data being interpreted as SQL syntax.
- **Schema migration:** Versioned procedure to evolve existing tables safely; `CREATE TABLE IF NOT EXISTS` alone is not a migration.
- **Foreign key:** Constraint connecting a saved build component ID to a part row. SQLite enforcement depends on connection configuration; verify `PRAGMA foreign_keys` behavior.
- **Authentication vs authorization:** Verifying who a user is versus deciding what they are allowed to access. Current code lacks a robust implementation of both.
- **Salted adaptive password hash:** Intentionally expensive password-derived hash with unique salt, unlike raw SHA-256.
- **CSRF:** Attack where a browser is induced to submit an authenticated state-changing request; relevant if cookie sessions are introduced.
- **CORS:** Browser cross-origin policy; no explicit CORS configuration is apparent, but same-origin pages may not need it.
- **REST-style API:** Resource/action HTTP routes returning JSON; this app uses REST-like patterns but does not enforce a formal API specification.
- **Fallback strategy:** Returning local/default results when an optional API or data source is unavailable; fallback provenance should be visible.
- **Fuzzy matching:** Approximate string comparison; useful for search, not a substitute for structured compatibility checks.
- **K-means:** Clustering algorithm that partitions feature vectors around centroids; needs scaling and a chosen cluster count.
- **Naive Bayes:** Probabilistic classifier using conditional independence assumptions between features.
- **Ensemble:** Combination of model predictions; quality depends on data, validation, and how outputs are combined.
- **Model overfitting/data leakage:** Good training performance that fails to generalize, often because evaluation data influences training.
- **Cache invalidation:** Deciding when cached results are stale and how updates propagate.
- **Idempotent seeding:** Running a seed script repeatedly without duplicating records or corrupting state.
- **Price provenance:** Currency, source, timestamp, and whether a value is reference, estimated, or live.
- **Observability:** Logs, metrics, and traces that let operators diagnose behavior in production.

### Interview honesty note

Speak in first person about work you personally did only where that is true. The scripts and repository show implementation details, but they cannot establish which parts you authored individually. Present the security and schema observations as code-review findings, and distinguish implemented behavior from proposals and experimental modules.
