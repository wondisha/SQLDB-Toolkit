# SQLDB Toolkit

SQLDB Toolkit is an SQL Server operations console for DBAs and developers. It provides a browser-based dashboard for health checks, performance diagnostics, index maintenance, blocking analysis, storage and TempDB monitoring, Availability Groups, security audit checks, and remediation history.

## Features

- Health and RPO checks: server uptime, backup history, SQL Agent failures, and disk capacity
- Performance diagnostics: wait statistics, Query Store waits, memory/PLE health, plan cache bloat, and CPU consumers
- Index maintenance: missing-index recommendations, fragmentation reports, rebuild/reorganize actions
- Blocking and deadlocks: active blockers, long-running transactions, session termination, and deadlock history
- Storage: VLF fragmentation, TempDB contention, file growth, and TempDB configuration
- Availability Groups: replica synchronization and health status
- Security and compliance: orphaned database users, database baselines, compatibility levels, and isolation settings
- Remediation audit log: records supported remediation actions in `audit_log.json`
- CSV export for dashboard result sets and configurable auto-refresh

## Requirements

- Node.js 18 or newer
- SQL Server or Azure SQL with network access from the machine running the toolkit
- A SQL account with read access to the monitored databases and instance views
- Windows for the included executable and `run.bat`; the Node.js server can run on other platforms

Some operations require additional SQL permissions or SQL Agent/Query Store data. Review the SQL account permissions before enabling actions that terminate sessions or make database changes.

## Quick Start

### Run from source

```bash
npm install
npm start
```

Open `http://localhost:4000`.

The server serves the frontend automatically and exposes the API on port `4000` by default.

### Run on Windows

Use the included executable:

```bat
run.bat
```

This starts `SQLDB-Toolkit.exe`, waits briefly, and opens `http://localhost:4000` in the default browser.

## Server Configuration

Configure SQL Server targets in `servers.csv` at the project root. The server loads CSV configuration before JSON or environment defaults.

```csv
id,name,server,database,user,password,encrypt
prod-primary,Production Primary,prod-sql01.example.com,master,dashboard_reader,change-me,true
stage-primary,Stage Primary,stage-sql01.example.com,master,dashboard_reader,change-me,true
```

Supported CSV columns:

| Column | Description |
|---|---|
| `id` | Unique server identifier used by the API and dashboard |
| `name` | Display name shown in the dashboard |
| `server` | SQL Server host name or address |
| `database` | Initial database; `master` is used as the fallback |
| `user` | SQL authentication username |
| `password` | SQL authentication password |
| `encrypt` | Set to `true` to enable connection encryption |

A JSON configuration can also be placed at `servers.json`:

```json
[
  {
    "id": "prod-primary",
    "name": "Production Primary",
    "server": "prod-sql01.example.com",
    "database": "master",
    "user": "dashboard_reader",
    "password": "change-me",
    "encrypt": true
  }
]
```

An example JSON configuration is available at `backend/servers.example.json`.

## Environment Variables

Create a `.env` file in the project root when not using `servers.csv` or `servers.json`:

```dotenv
DB_SERVER=localhost
DB_NAME=master
DB_USER=dashboard_reader
DB_PASSWORD=change-me
DB_ENCRYPT=true
PORT=4000
AUTO_OPEN_BROWSER=false
```

| Variable | Description |
|---|---|
| `DB_SERVER` | Default SQL Server host |
| `DB_NAME` | Default database; defaults to `master` |
| `DB_USER` | Default SQL authentication username |
| `DB_PASSWORD` | Default SQL authentication password |
| `DB_ENCRYPT` | Set to `true` to enable encryption |
| `PORT` | HTTP API/UI port; defaults to `4000` |
| `AUTO_OPEN_BROWSER` | Set to `true` to open the dashboard on server startup |

Do not commit real passwords or production credentials. Add local credential files to your environment's secret-management workflow and restrict file permissions on the server.

## Building the Windows Executable

The executable build bundles the Node.js backend and embeds the SEA (single executable application) payload.

```bash
npm run build:exe
```

The build uses `esbuild`, Node SEA tooling, and `postject`. On Windows, ensure the following are available:

- Node.js 18 or later
- PowerShell
- `postject` in the project dependencies

The build output is written under `dist/`; `run.bat` starts `SQLDB-Toolkit.exe` from the repository root.

## Project Structure

```text
.
├── src/server.js          # Express API and SQL Server diagnostic logic
├── frontend/              # Browser dashboard source
├── public/                # Static UI assets used by the server
├── backend/               # Backend examples and configuration samples
├── dist/                  # Bundled and executable build output
├── servers.csv            # Active SQL Server configuration
├── audit_log.json         # Remediation action history
├── run.bat                # Windows launcher
└── package.json           # Node.js dependencies and scripts
```

## API Overview

The dashboard uses the following main endpoints:

- `GET /api/servers` - list configured SQL Server targets
- `GET /api/servers/:serverId/databases` - list online databases
- `GET /api/servers/:serverId/test` - test a server connection
- `GET /api/catalog` - list diagnostic categories and queries
- `POST /api/query` - execute a catalog query for a selected server/database

## Usage Notes

- Select a server and database before running database-scoped checks.
- Use the refresh interval control to update dashboard panels automatically.
- Export panel results to CSV with the panel's export control.
- Remediation and session actions should be used only by authorized operators.
- The audit log retains the most recent 1,000 events by default.
