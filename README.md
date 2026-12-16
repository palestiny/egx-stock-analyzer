# EGX Stock Analyzer

Python system for explainable analysis of Egyptian Exchange (EGX) stocks.

## Copyright and License

**Proprietary — All Rights Reserved.** The original EGX Stock Analyzer source code and
project materials are not offered under an open-source license. No permission is
granted to copy, modify, redistribute, sublicense, or commercially exploit this
software without prior written permission from the copyright owner.

The repository being public on GitHub does not make its source code open source.
Third-party dependencies, datasets, and market-data providers remain subject to
their own licenses and terms; this project notice does not override them.

See the [LICENSE](LICENSE) file for the project-level terms and permissions.

## Financial Risk Disclaimer

**For informational and educational research only.** This application is not investment, legal, tax, or financial advice and does not make a recommendation tailored to any individual. Market and financial data may be delayed, incomplete, revised, or incorrect; analytical scores and historical simulations are not guarantees of future results. Verify information with the relevant exchange and official disclosures, assess risk independently, and consult a qualified professional where appropriate. No brokerage order execution is provided.

تنبيه: مخرجات النظام لأغراض المعلومات والبحث فقط، وليست توصية استثمارية أو ضمانًا للربح. قد تكون البيانات متأخرة أو ناقصة أو غير دقيقة؛ تحقّق من المصادر الرسمية وقيّم المخاطر بنفسك.

## Current Scope

The system currently supports:

- market and annual fundamental data acquisition through replaceable infrastructure providers;
- technical and fundamental analysis;
- market breadth and a transparent heuristic stress pulse computed from existing saved analysis snapshots;
- technical/fundamental scoring;
- stock quality and entry quality;
- opportunity classification;
- explainable technical scanners, including a pre-breakout momentum/volume watchlist based on saved analysis snapshots;
- per-symbol trend regime and historical risk diagnostics, including volatility and observed drawdown;
- market breadth and heuristic stress pulse with explicit snapshot coverage and missing-symbol reporting;
- a broad technical-indicator evidence API and dashboard, including moving averages, momentum/volatility indicators, candlestick patterns, Fibonacci structure, confirmed swing points, and advisory Elliott Wave candidates when sufficient valid history exists;
- normalized point-in-time news-event storage, authenticated querying, and operator-triggered RSS/Atom ingestion for an explicitly configured feed (no official EGX feed is enabled or verified by default);
- durable signal history/outcomes, alert outbox, recipient-targeted Telegram opportunity delivery, account-linking foundations, and server-side entitlement checks;
- a point-in-time session opportunity ledger, persisted manual report snapshots, and owner operations/dashboard views;
- breakout-evidence quality scoring and per-opportunity regime/risk context without silently changing existing opportunity ranking;
- backtest risk metrics including profit factor, trade-sequence drawdown, average win/loss, and consecutive win/loss streaks;
- automated analysis execution;
- analysis reports and alert-candidate projections;
- FastAPI analysis/report/alert/market/opportunity/history/workflow endpoints;
- multi-user bearer authentication, credential lifecycle, and ownership authorization;
- management and user-facing audit reporting;
- React + Vite dashboard;
- durable analysis results and historical analysis snapshots with SQLite;
- scheduled workflow state and lifecycle history with SQLite;
- automatic analysis retention policy and bounded maintenance capability, disabled by default;
- controlled automatic-retention maintenance command with dry-run and explicit process outcomes;
- bounded workflow history queries including state/time filters and cross-execution history;
- a read-only SQLite inspection tool;
- CI for Python unit/integration tests on Python 3.12, frontend tests/build/lint, high-severity dependency audits, scoped type checks, coverage threshold, and container builds.

## Current Execution Status

As of 2026-10-28, M61 — Backtesting & Strategy Validation is paused at the owner's request while non-M61 product and engineering gaps are addressed. M61 remains incomplete: the repository does not claim that Strategy v0 has been validated against an accepted real historical dataset, and no profitability conclusion should be inferred from exploratory diagnostics.

Crash Radar remains a heuristic over saved analysis snapshots, not a crash probability or trading signal. News ingestion requires an operator-configured feed with verified provenance and permitted reuse terms. Session reports are currently point-in-time/manual snapshots; automatic exchange-session finalization and Telegram distribution are not complete. Subscription billing and payment reconciliation are not production-complete, and no payment gateway or paid plan is selected.

## Architecture

The project is a domain-first modular monolith:

```text
React + Vite
    ↓ HTTP
FastAPI
    ↓
Application
    ↓
Domain
    ↓
Infrastructure
    ├── Yahoo Finance adapters
    └── SQLite analysis-result store
```

Persistence remains behind the application-facing `AnalysisResultStore` contract.

## Local Python Setup

From the repository root:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -e ".[dev]"
```

## Run the API

The default application composition uses the full infrastructure runtime and SQLite:

```powershell
uvicorn app.main:app --reload
```

The default analysis database is:

```text
storage/analysis.db
```

Override it with:

```powershell
$env:EGX_ANALYSIS_DATABASE_PATH="storage/custom-analysis.db"
```

Automatic retention is disabled by default. When enabled by a controlled maintenance/scheduler caller, it uses `deleted_at` as the retention clock and a configurable 30-day default:

```powershell
$env:EGX_AUTOMATIC_RETENTION_ENABLED="true"
$env:EGX_AUTOMATIC_RETENTION_DAYS="30"
$env:EGX_AUTOMATIC_RETENTION_BATCH_LIMIT="100"
```

The application does not invoke automatic retention during startup.

## Authentication

`GET /health` remains public. Application endpoints use the current multi-user bearer-authentication boundary.

The current identity/credential architecture includes authenticated internal user UUIDs, durable opaque bearer credentials, user lifecycle state, credential rotation, and ownership-scoped application capabilities. The legacy operator compatibility path remains limited to system/global records.

The frontend establishes its browser session through the authenticated API; the old build-time `VITE_OPERATOR_TOKEN` flow is no longer the current frontend contract.

Raw credentials are not stored in domain entities or returned after provisioning/rotation. See the M39–M41 decisions in `docs/DECISION_LOG.md`.

## Analysis Flow

The dashboard reads stored analysis. It does not trigger a new analysis.

To request analysis through the API:

```powershell
$headers = @{ Authorization = "Bearer $env:EGX_OPERATOR_TOKEN" }
Invoke-RestMethod -Method Post http://localhost:8000/api/v1/analysis/EGAL -Headers $headers
```

Then read the persisted report:

```powershell
Invoke-RestMethod http://localhost:8000/api/v1/reports/EGAL -Headers $headers
```

And the alert candidate projection:

```powershell
Invoke-RestMethod http://localhost:8000/api/v1/alerts/EGAL -Headers $headers
```

A successful analysis is persisted to SQLite before the read-side report/alert projections use it.

## Inspect SQLite

The development inspector is read-only:

```powershell
python -m app.infrastructure.persistence.inspect_database
python -m app.infrastructure.persistence.inspect_database --symbol EGAL
```

It is a diagnostics tool, not part of the application/API boundary.

## Run Tests

Python unit/non-integration tests:

```powershell
pytest -m "not integration"
```

Frontend tests:

```powershell
cd frontend
npm ci
npm run test:run
npm run build
```

## Deployment

A containerized baseline is provided by `Dockerfile`, `frontend/Dockerfile`, and `compose.yaml`. See `docs/HARDENING_PLAN.md` before exposing any instance to a network. TLS must terminate at a trusted reverse proxy or load balancer; the API container itself serves HTTP. Configure `EGX_OPERATOR_TOKEN`, persistent storage, explicit CORS origins when cross-origin access is needed, and upstream rate limiting before public exposure.

## Frontend Development

Start the API first, then:

```powershell
cd frontend
npm install
npm run dev
```

Vite proxies `/api` requests to `http://localhost:8000`. The frontend follows the current authenticated session contract and does not own authorization or analytical rules.

## Persistence Contract

SQLite is the first durable persistence implementation.

The MVP stores:

- stock symbol;
- analysis date;
- serialization version;
- complete serialized `StockAnalysisResult`.

Latest-result compatibility remains available while historical analysis snapshots are also persisted through the historical-result boundary.

The serializer is explicit and versioned; Python pickle is not used.

See:

- `docs/DEC-071-M13-DURABLE-ANALYSIS-STATE-BOUNDARY.md`
- `docs/DEC-072-M13-SQLITE-ANALYSIS-RESULT-PERSISTENCE-MVP.md`

## Engineering Rules

Major architecture and domain decisions are recorded in `docs/DECISION_LOG.md`.

The project follows:

```text
Understand
  ↓
Map
  ↓
Design
  ↓
Trade-offs
  ↓
Decide
  ↓
Document
  ↓
TDD RED → GREEN
  ↓
Review / Refactor
  ↓
Git Commit
  ↓
CI
```

New dashboard, persistence, scheduling, alert-delivery, ranking, authentication, or other major capabilities require an explicit design gate before implementation.

## Current Milestone State

The authoritative current project state is maintained in `docs/CURRENT_STATE.md` and `docs/ROADMAP.md`.

Current verified position:

- **M61 — Backtesting & Strategy Validation** is the active milestone.
- DEC-126, DEC-127, DEC-128, DEC-129, and DEC-130 are accepted.
- The deterministic backtest simulator and versioned historical-dataset contract are implemented and covered by repository tests.
- The current M61 blocker is real historical evidence acquisition and validation for the bounded ten-symbol cohort; no historical performance conclusion is currently claimed.
- Acquisition checkpoint: `docs/M61-HISTORICAL-DATASET-ACQUISITION-STATUS.md`.
- Windows-host verification for the M60 deployment mapping remains an operational task.
- Do not use older README, branch, or conversation milestone statements as current project state.
