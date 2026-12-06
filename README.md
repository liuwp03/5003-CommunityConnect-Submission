# CommunityConnect Canada — Integrated Group Submission

**Track 1 · Database Application Development · December 2026**

CommunityConnect Canada is a full-stack platform for finding recreation programmes and volunteer opportunities, saving and tracking participation, receiving personalised recommendations, earning points for verified volunteer hours, and redeeming rewards. This repository contains the six module contributions (M1–M6) that make up the integrated group report.

## Module map

| Module | Responsibility | Folder |
|---|---|---|
| **M1** | Data preparation: source discovery, collection, cleaning and quality checks | `Member1/` |
| **M2** | Database constraints and initialization: schema, keys, triggers, seed data, full dump | `Member2/5003-M2-constraint_init/` |
| **M3** | Activity discovery: search, filters, detail pages, query evaluation | `Member3/M3_Activity_Discovery/` |
| **M4** | Personalised recommendations: preferences, SQL scoring, ranking page | `Member4/M4_Recommendation/` |
| **M5** | Participation and authentication: accounts, saved activities, plans, hours, verification | `Member5/M5_Participation/` |
| **M6** | Rewards and analytics: points ledger, reward store, redemption, dashboard | `Member6/M6_Rewards_Analytics/` |

`Member6/M6_Rewards_Analytics/` is the most complete integrated build. Its backend includes the M4, M5 and M6 packages, and its frontend exposes discovery, recommendation, rewards, points and account routes. Start there for a runnable demo; the other member folders are self-contained handoff packages for their modules.

## Technology stack

| Layer | Technology |
|---|---|
| Frontend | Vue 3, Vite, JavaScript, hash-based routing |
| Backend | FastAPI, SQLAlchemy 2, Python 3.11+ |
| Database | MySQL 8.x, database `community_connect` |
| Data preparation | Python, pandas, Jupyter notebooks |
| Testing | pytest, Vitest, Vue Test Utils, Playwright |
| Deployment | Railway (demo application) |

The browser talks to FastAPI under `/api`; FastAPI reads and writes MySQL. M5 owns the login cookie and session identity, and every other module reuses that identity instead of accepting a user ID from the client.

## Repository layout

```text
CommunityConnect_Submission/
├── Member1/                         # raw sources, cleaning notebooks, cleaned CSV/JSON
├── Member2/5003-M2-constraint_init/ # SQL schema, constraints, dump, import scripts
├── Member3/M3_Activity_Discovery/   # Vue pages, FastAPI app, SQL, tests, benchmarks
├── Member4/M4_Recommendation/       # preference APIs, ranking SQL, Vue page, validation
├── Member5/M5_Participation/        # auth, participation, verification, tests
└── Member6/M6_Rewards_Analytics/    # points ledger, store, redemption, dashboard, docs
```

## Data and database

M1 combines City of Toronto recreation data (`Drop-in.csv`, `registered_programs.csv`, `Facilities.csv`, `Locations.csv`) with VolunteerConnector JSON exports. The cleaning notebooks normalise dates, identifiers and categorical fields, check missing values and duplicates, and produce the relational JSON used by the import scripts.

M2 provides the MySQL schema and a full snapshot. The snapshot contains **19,929 activities** and **37,719 scheduled sessions**, together with reference data, demo users, rewards and ledger rows. It also contains the step-10 indexes, participation-consistency triggers, soft-delete columns, badges and notifications tables.

The full dump is about 24 MB and is repeated in the member packages that need a standalone database. The original Toronto JSON files in `Member1/` are large (about 99 MB and 105 MB), which is why the whole submission is distributed as a compressed archive.

## Quick start — integrated build

Requirements: MySQL 8.x, Python 3.11+, Node.js 22+.

### 1. Database

Restore the M2 snapshot into a **new or disposable** MySQL instance. The dump contains `CREATE DATABASE`, `USE community_connect` and `DROP TABLE` statements; do not run it over an existing team database.

```bash
mysql -uroot -p --default-character-set=utf8mb4 < Member2/5003-M2-constraint_init/sql/community_connect_full_dump.sql
```

### 2. Backend

```bash
cd Member6/M6_Rewards_Analytics/backend
python -m venv .venv
# Windows: .venv\Scripts\python -m pip install -r requirements.txt
.venv/bin/pip install -r requirements.txt
cp .env.example .env          # set DB_HOST, DB_USER, DB_PASSWORD
python migrate_m5.py          # only if the M5 tables are not present yet
python migrate_m6.py
python migrate_m6_points.py
.venv/bin/python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

The database account needs write access to users, participations, saved activities, points, rewards, redemptions, notifications and badges. The read-only `m3_reader` account is not sufficient for M5/M6.

### 3. Frontend

```bash
cd ../frontend
npm ci
npm run dev -- --host 127.0.0.1
```

Open `http://127.0.0.1:5173/#/rewards`. Demo accounts from the M2 seed are `alice@example.com`, `bob@example.com` and `carol@example.com`, all with password `Test1234!`. These are demonstration credentials only; replace them in any real deployment.

To demonstrate volunteer-hour verification, set `M5_VERIFIER_USER_IDS` to the user ID of a trusted verifier in `backend/.env`, restart the backend, and confirm a volunteer record from that account.

## What each module does

### M1 — Data preparation

Identified the open data sources, downloaded the Toronto recreation and VolunteerConnector datasets, and cleaned them for relational import. The notebooks cover date and value normalisation, identifier handling, duplicate detection, missing-value review and relational-link checks. Outputs are the cleaned CSV/JSON files used by M2.

### M2 — Database constraints and initialization

Designed the `community_connect` schema for reference data, organisations, venues, activities, schedules, facilities, categories, regions, users, participation, points and rewards. Implemented primary keys, unique keys, foreign keys, selected CHECK constraints, supporting indexes and participation-consistency triggers. Delivered a staged initialization path (small sample first, then full Toronto/VolunteerConnector import), validation queries and a reproducible full dump.

### M3 — Activity discovery

Vue 3 discovery page and FastAPI endpoints for keyword search, structured filters, activity details and dated sessions. Supports activity-level pagination, source-specific category taxonomies, three time-matching modes, error and empty states, and read-only schema checks. The module README records 24 backend tests, 10 frontend tests, and three benchmark scenarios.

### M4 — Recommendations

Signed-in users save weighted interests and weekly availability. A SQL ranking query awards up to 70 interest points and 30 availability points when a complete occurrence fits; strict mode requires confirmed time compatibility. Planned or externally registered activities are excluded, and results include reasons, pagination and links to discovery/participation. No new business tables are required.

### M5 — Participation and authentication

Registration, login, logout and session restoration with Argon2id password hashing and 12-hour HttpOnly sessions. Users can save activities, join participation plans for a specific session or a sessionless volunteer opportunity, and move through planned/registered/completed/cancelled states. Volunteer hours are reported separately from verification; authorised verifiers confirm records, and the action is audited. Summary queries use CTEs, conditional aggregation and window functions.

### M6 — Rewards and analytics

The points ledger treats `point_transactions` as the single source of truth: every balance is the sum of the ledger, never a separately writable column. Verified volunteer hours earn 15 points per hour (2.5 h → 38 points), with a unique index preventing a second award for the same participation. The reward store provides 14 rewards, search, sorting, affordability filters and shortfall explanations. Redemption runs in one transaction that locks the user row, ledger rows and reward row, validates balance and stock, decrements stock, and writes the redemption, negative ledger entry, notification and badge. A request key makes retries idempotent. The dashboard adds a 12-month chart, a running-balance ledger, recent redemptions, badges and aggregate platform metrics.

## Validation

| Module | Recorded evidence |
|---|---|
| M3 | 24 backend tests, 10 frontend tests, three benchmark scenarios |
| M4 | pytest/Vitest suites and a Playwright live validation script |
| M5 | Backend and frontend suites, plus real-MySQL participation tests |
| M6 | 46 automated tests (24 unit, 11 MySQL, 11 frontend) and 31 browser checks; ledger page p95 24.6 ms at 5,000 rows |

Module-specific results and caveats are in each folder's README and `docs/` directory. The M6 package also records a cross-module browser workflow (join → submit hours → verify → points → redeem → dashboard).

## Demo deployment

The team demo application is deployed on Railway:

<https://web-production-a8a4af6d.up.railway.app/>

The deployment may sleep when idle. For local work, use the quick-start commands above rather than relying on the demo instance.

## Documentation

- M2: `Member2/5003-M2-constraint_init/DB_Constraint_Init_Handover.md`
- M3: `Member3/M3_Activity_Discovery/docs/HANDOFF_EN.md`
- M4: `Member4/M4_Recommendation/README.md` and `validation/REPORT.md`
- M5: `Member5/M5_Participation/docs/` and `README.md`
- M6: `Member6/M6_Rewards_Analytics/README.md`, `docs/ARCHITECTURE.md`, `docs/API.md`, `docs/TESTING.md`

## Known limitations

- This is a course/demo system, not a production service. The data snapshot is fixed at November 2026 and the demo credentials are public by design.
- M6 was validated locally on MySQL 9.7.2; the target is MySQL 8.x, so the MySQL suite should be rerun on the team instance.
- M3 did not have a complete automated browser E2E suite at packaging time; its component and backend tests are recorded instead.
- M4 scores interests and availability only. Skills, eligibility, price, distance and capacity are not scored, and there is no minimum relevance threshold.
- M5 verification is disabled by default and must be enabled for a trusted verifier account.
- The M1 raw JSON files are large; use the compressed submission archive rather than committing them as ordinary Git objects.
- Passwords, local database storage, virtual environments and installed dependencies are intentionally excluded. Configure `.env` locally and never commit it.
