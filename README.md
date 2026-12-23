<div align="center">

# Magicloder

**Concurrent, crash-safe download and upload engine written in Go, with a SQLite store, REST/WebSocket API, and Tauri v2 + React desktop client.**

[![Go](https://img.shields.io/badge/Go-1.27-00ADD8?style=flat-square&logo=go&logoColor=white)](go.mod)
[![SQLite](https://img.shields.io/badge/SQLite-modernc-003B57?style=flat-square&logo=sqlite&logoColor=white)](migrations/001_initial_schema.sql)
[![OpenAPI](https://img.shields.io/badge/API-OpenAPI_3.0.3-6BA539?style=flat-square&logo=openapiinitiative&logoColor=white)](api/openapi.yaml)
[![Tauri](https://img.shields.io/badge/Desktop-Tauri_v2_%2B_React_18-FFC131?style=flat-square&logo=tauri&logoColor=black)](frontend/desktop)

[Architecture](ARCHITECTURE.md) • [OpenAPI Spec](api/openapi.yaml) • [Migration Notes](docs/MIGRATION.md) • [Quick Start](#installation--quick-start) • [Security](#security)

</div>

---

## Overview

**Magicloder** is being engineered as a decoupled, resilient transfer engine replacing single-script download utilities:
- **Core engine (Go 1.27):** Modular packages for configuration, SQLite persistence, HTTP ranged chunking, single/multi-connection downloads, Tus-style resumable uploads, scheduler, security validation, REST API (`/api/v1`), and WebSocket event hub.
- **Desktop client (`frontend/desktop`):** Tauri v2 + React 18 + TypeScript + Vite `^6.4.6` interface communicating strictly over HTTP/WebSocket.
- **Legacy script (`YouTube-Downloader.py`):** Kept in the repository root from the original project; see [docs/MIGRATION.md](docs/MIGRATION.md).

> **Implementation status (honest disclosure):** Core internal Go packages and unit tests are implemented under `internal/`, and the OpenAPI contract lives in `api/openapi.yaml`. However, `cmd/magicloder/main.go` currently runs config validation/directory setup for `serve` without yet wiring the HTTP server loop, and CLI subcommands (`add`, `list`, `info`, `pause`, `resume`, `cancel`, `retry`, `remove`) are Phase 13 placeholders. See [Roadmap](#roadmap).

---

## Architecture

```mermaid
flowchart TD
    subgraph Clients["Clients"]
        CLI["CLI (cmd/magicloder)"]
        Desktop["Desktop UI\n(Tauri v2 + React 18 + Vite)"]
    end

    subgraph Interface["Interface Layer"]
        API["REST Router (/api/v1)\ninternal/api"]
        WS["WebSocket Hub (/api/v1/events)\ninternal/events"]
        Sec["Security Guards\ninternal/security (SSRF / Path)"]
    end

    subgraph Engine["Transfer Engine (internal/engine)"]
        Sched["Scheduler & State Machine\ninternal/engine/scheduler"]
        DL["Downloader & Chunk Planner\ninternal/engine/downloader & chunk"]
        UL["Resumable Uploader (Tus)\ninternal/engine/uploader"]
    end

    subgraph Storage["Persistence"]
        DB[("SQLite (modernc.org/sqlite)\nmigrations/001_initial_schema.sql")]
        FS["Local Filesystem (.part -> final)"]
    end

    CLI --> API
    Desktop -->|"HTTP"| API
    Desktop -.->|"WebSocket Events"| WS
    API --> Sec
    API --> Sched
    WS <-.-> Sched
    Sched --> DL
    Sched --> UL
    Sched --> DB
    DL --> Sec
    UL --> Sec
    DL --> FS
    UL --> FS
```

For design invariants, module dependency boundaries, and platform targets, see [ARCHITECTURE.md](ARCHITECTURE.md).

---

## Technology Stack

| Layer | Technology | Implementation |
| :--- | :--- | :--- |
| Core Engine | Go `1.27.0` | `cmd/magicloder`, `internal/` |
| Database | SQLite (`modernc.org/sqlite v1.58.0`) | `internal/storage/sqlite.go`, `migrations/001_initial_schema.sql` |
| WebSocket | `gorilla/websocket v1.5.3` | `internal/events/hub.go` |
| Identifiers | `google/uuid v1.6.0` | Transfer/job IDs |
| API Contract | OpenAPI `3.0.3` | `api/openapi.yaml` |
| Desktop UI | Tauri v2, React `18.3`, TypeScript `5.5`, Vite `^6.4.6`, Vitest `^4.1.11` | `frontend/desktop/` |
| Legacy | Python 3 (`pytube`) | `YouTube-Downloader.py` (deprecated) |

---

## Project Structure

```text
Magicloder/
├── api/
│   └── openapi.yaml            # REST API v1 specification (http://127.0.0.1:8321/api/v1)
├── cmd/magicloder/
│   └── main.go                 # CLI entrypoint (`serve`, `version`, Phase 13 stubs)
├── docs/
│   └── MIGRATION.md            # Migration notes from legacy Python script
├── frontend/desktop/           # Tauri v2 + React + TypeScript + Vite desktop app
│   ├── src/
│   ├── src-tauri/
│   ├── package.json
│   └── vite.config.ts
├── internal/
│   ├── api/                    # HTTP server, middleware, response helpers, tests
│   ├── config/                 # Runtime config defaults & validation invariants
│   ├── engine/                 # chunk/, downloader/, scheduler/, uploader/
│   ├── events/                 # WebSocket hub & event types
│   ├── model/                  # Domain entities & state transitions
│   ├── security/               # SSRF / IP filtering (network.go) & path sanitization (path.go)
│   ├── storage/                # SQLite repository & tests
│   └── version/                # Version metadata
├── migrations/
│   └── 001_initial_schema.sql  # Initial SQLite schema
├── ARCHITECTURE.md             # Detailed architecture & operational invariants
├── go.mod
└── YouTube-Downloader.py       # Legacy Python script
```

---

## Installation & Quick Start

### Prerequisites
- Go `1.27+`
- Node.js `20+` and npm (for `frontend/desktop`)
- Rust toolchain + OS WebView dependencies (only if building Tauri native desktop bundles)

### Build & Test the Go Engine

```bash
git clone https://github.com/ashishsinghbora/Magicloder.git
cd Magicloder

# Run Go unit tests
go test ./...

# Build CLI binary
go build -o bin/magicloder ./cmd/magicloder

# Validate config and inspect flags
./bin/magicloder --help
./bin/magicloder version
./bin/magicloder serve --bind 127.0.0.1:8321
```

### Build the Desktop Frontend

```bash
cd frontend/desktop
npm ci
npm run build     # Runs tsc && vite build (Vite 6.4.6)
npm run dev       # Local dev server on http://localhost:5173
```

> **Known test issue:** `npm test` in `frontend/desktop` currently fails 5/5 tests in `src/services/websocket.test.ts` due to a pre-existing Vitest v4 incompatibility (`vi.fn().mockImplementation(() => mockWebSocket)` uses an arrow function instead of a `function`/`class` when called with `new WebSocket(...)`).

---

## Configuration Defaults (`internal/config/config.go`)

| Option | Flag (`serve`) | Default | Notes |
| :--- | :--- | :--- | :--- |
| `bind_addr` | `--bind` | `127.0.0.1:8321` | Enforced loopback unless `--remote` is set |
| `data_dir` | `--data-dir` | `~/.magicloder` | Holds `magicloder.db` (`0750`) |
| `download_dir` | `--download-dir` | `~/Downloads` | Target directory (`0755`) |
| `remote_enabled` | `--remote` | `false` | Requires `--auth-token` when `true` |
| `auth_token` | `--auth-token` | `""` | Bearer token required for remote mode |
| `max_concurrent_downloads` | config | `3` | Valid range: `1–100` |
| `default_workers_per_download` | config | `4` | Valid range: `1–32` |
| `min_chunk_size` | config | `1 MiB` | Minimum: `64 KiB` |
| `max_chunk_size` | config | `64 MiB` | Must be `>= min_chunk_size` |
| `max_global_bandwidth` | config | `0` | Bytes/sec (`0` = unlimited) |
| `tus_default_chunk_size` | config | `2 MiB` | Minimum: `256 KiB` |

---

## Security

- **Loopback enforcement:** `Config.Validate()` rejects non-loopback `bind_addr` unless `remote_enabled` is `true` and a non-empty `auth_token` is supplied.
- **SSRF & path defenses:** `internal/security/network.go` and `internal/security/path.go` validate remote hosts and sanitize untrusted filenames (covered by unit tests).
- **Frontend dependencies:** `frontend/desktop` uses Vite `^6.4.6` (nested `vite@8.3.0` removed via lockfile deduplication) and `esbuild 0.25.12`, resolving all critical Dependabot alerts.
- Open security/hardening tasks are tracked in issues [#11](https://github.com/ashishsinghbora/Magicloder/issues/11), [#12](https://github.com/ashishsinghbora/Magicloder/issues/12), and [#26](https://github.com/ashishsinghbora/Magicloder/issues/26).

---

## Roadmap

- **Implemented:** Core config validation, domain models, SQLite schema/storage, chunker, downloader, uploader, scheduler, SSRF/path security packages, API/events packages, OpenAPI 3.0.3 spec, Tauri + React scaffold.
- **In progress / Planned:** Wiring `internal/api` server lifecycle into `cmd/magicloder serve`, completing Phase 13 CLI subcommands (`add`, `list`, `info`, `pause`, `resume`, `cancel`, `retry`, `remove`), fixing `websocket.test.ts` Vitest v4 mock, cross-platform CI/release packaging (issues [#13](https://github.com/ashishsinghbora/Magicloder/issues/13)–[#16](https://github.com/ashishsinghbora/Magicloder/issues/16)).

---

## Contributing & License

Contributions are welcome via fork and pull request (see open issues, including [#25](https://github.com/ashishsinghbora/Magicloder/issues/25)).

**License note:** No `LICENSE` file is currently present in the repository root; please confirm/add the intended license before redistributing.
