# System Overview

`docs/product/SPECS.md` is normative. This doc maps the current implementation shape and extension directions.

---

## Layer map

```
┌────────┐
│  User  │
└────┬───┘
     │
     ▼
┌──────────────┐
│     Web      │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│   Service    │
└───┬─────┬────┘
    │     │
    │     ▼
    │ ┌──────────────┐
    │ │  MatchExec   │
    │ │ Queue/Runner │
    │ └──────┬───────┘
    │        │
    ▼        ▼
┌──────────────────┐
│      Store       │
│ SQLite + Files   │
└──────────────────┘
```

```
Web (BFF)
  │
  ▼
Service
  ├─ Read/Write data ─────► Store
  └─ Enqueue match jobs ──► MatchExec (via injected Queue interface)
                               ├─ Persist events ──► Events ──► Store
                               └─ Persist results ──────────────► Store
```

**Import rules (actual, non-test imports):**
```
web
 ├── service
 ├── auth
 └── obs

service
 ├── store
 └── submission

submission
 ├── artifact
 ├── config
 ├── obs
 ├── internal/pkg/agentname
 └── store

matchexec
 ├── artifact
 ├── events
 ├── obs
 ├── runner
 ├── sandbox
 ├── service  (types/constants only; service does not import matchexec)
 ├── store
 └── pkg/engine/caro

auth
 ├── config
 └── store

sandbox
 └── artifact

events
 └── store

store
 └── config

artifact, runner, obs, config
 └── (no internal dependencies)
```

---

## Package reference

| Package | Role |
|---|---|
| `cmd/progames` | Entry point: wires all packages and manages process lifecycle |
| `internal/auth` | Session-based authentication and identity |
| `internal/config` | Environment-loaded configuration |
| `internal/events` | Append-only match event log; execution log projection; source of truth for replay |
| `internal/matchexec` | Match execution: game loop orchestration and async job queue |
| `internal/obs` | Operational metrics and counters |
| `internal/pkg/agentname` | Agent name generation used by `submission` |
| `internal/runner` | Bot process lifecycle: start, move I/O, timeout, teardown; built-in system agent |
| `internal/service` | Domain services, domain types, and store converters |
| `internal/artifact` | Storage-agnostic file repository (`Repository`, `PathResolver`) and local filesystem implementation |
| `internal/sandbox` | Docker isolation: compilation (`Compiler`) and runner image building (`BuildRunnerImage`) |
| `internal/store` | Persistence: SQL queries |
| `internal/submission` | Code validation, build orchestration, and agent creation |
| `internal/testhelper` | Shared test helpers: `NewDockerClient`, `NewStore`, `NewArtifactRepo`, `TestConfig` |
| `internal/web` | HTTP server, page handlers, BFF translation, and template rendering |
| `pkg/engine/caro` | Caro game rules: board, move validation, win detection — pure library, no I/O |

---

## Bot lifecycle

1. `submission.Service.Submit` compiles user Go source inside a `GoBuilderImage` container via `sandbox.Compiler` (`CGO_ENABLED=0`, `GOOS=linux`). The binary is stored through `artifact.Repository`; the resulting `artifact.ID` is saved to `submissions.binary_path`.
2. On match start, `matchexec.Processor.startRunners` resolves the binary through `artifact.PathResolver`, wraps it in a scratch image via `sandbox.BuildRunnerImage` (tag `<DockerImagePrefix>:<submissionID>`), and creates a container runner. Without Docker, a process runner is used.
3. Each game turn, the runner writes board state to the bot's stdin and reads one `x,y` line from stdout, bounded by `PerMoveTimeout`.
4. Match structure and tie-breaking follow `SPECS.md` §4.

Docker-related config (`GoBuilderImage`, `DockerImagePrefix`, `PerMoveTimeout`) and its defaults: `internal/config/config.go`.

---

## Target architecture (future scale-out)

```mermaid
flowchart LR
  U[User]
  W[WebApp]
  M[Manager]

  EB[(Event Bus)]

  ME["Match Executor (Worker)"]

  subgraph Storage
    DB[(RDBMS)]
    FS[(File Storage)]
  end
  
  U --> W
  W -->|HTTP| M

  M --> DB
  M -->|publish: match.created| EB

  EB -->|subscribe: match.created| ME

  ME --> DB
  ME --> FS

  ME -->|publish: match.started| EB
  ME -->|publish: game.finished| EB
  ME -->|publish: match.finished| EB

  EB --> Extra[Notification / Audit / Analytics]
```

Extension points from current implementation:

- `matchexec.Queue` → replace with an event bus consumer subscribing to `match.created`; `Processor` stays the same
- Match Executor publishes lifecycle events (`match.started`, `game.finished`, `match.finished`) back to the bus — Notification, Audit, and Analytics subscribe without touching the execution path
- `artifact.Repository` → swap `LocalRepository` for any remote backend (S3, Azure Blob, NFS) without touching `submission` or `matchexec`
- `web.Frontend` → add API handlers alongside, reusing the same service layer

---

## Extension guides

### New domain feature

Follow store -> service -> BFF -> template. `internal/web/fe.go` defines the service interfaces injected into handlers.

### Tournaments

1. Add tournament service in `internal/service/`.
2. Add bracket and entry persistence in `internal/store/`.
3. Add tournament page handlers and DTOs in `internal/web/`.
4. Bracket matches reuse the existing match execution queue; no changes to the execution path.

### Second game type

1. Implement a game engine in `pkg/engine/<type>/` matching the board/move/result contract.
2. Extract a game factory interface in `matchexec` and inject it at construction time; `Processor` currently calls the caro engine directly.
3. Game player encoding in `store` is already game-agnostic.

### Multiple concurrent workers

`matchexec.Queue` runs a single worker goroutine consuming a bounded channel. Fan out to a pool by starting multiple workers against the same channel. `Processor` is stateless between calls; no interface changes needed.

### JSON API

There is no JSON API yet. The `/api` mount (`internal/web/fe.go` `apiRoutes`) mirrors the form endpoints (`signup`, `login`, `logout`, `practice/run`) and exposes `/debug/vars`; it returns page/redirect responses, not JSON. A JSON API means new handlers there, reusing the same service layer; BFF translation stays web-only.

### Artifact storage

`internal/artifact` provides `Repository` and `PathResolver` interfaces backed by `LocalRepository`. To swap in remote storage, implement `Repository` against the target backend (S3, Azure Blob, etc.) and wire it in `main.go`; `submission` and `matchexec` require no changes. Note: `PathResolver` (used by `matchexec` to locate binaries for execution) is only implementable with a local cache layer — remote backends must download to a local path before returning it.
