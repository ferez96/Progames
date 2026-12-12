# Progames

A platform for running code-based agents in competitive turn-based games. Players submit Go bots that compete in Caro (Gomoku) matches; the system compiles, sandboxes, and orchestrates execution.

> Built as a hands-on project exploring layered Go architecture, sandboxed process execution, and event-driven match reporting.

Product specification: [`docs/product/SPECS.md`](docs/product/SPECS.md) — normative source of truth.  
Architecture: [`docs/engineering/architecture/system-overview.md`](docs/engineering/architecture/system-overview.md)

---

## Current state

Foundation milestone (SPECS §16) is delivered:

- User sign-up / sign-in with session + CSRF
- Online code editor and file upload → Go compilation → agent creation
- Practice matches: one user bot vs one system opponent, two games per match, full tie-break logic
- Match result, execution logs, and move-by-move board replay
- Docker container isolation for bot processes (local process fallback without Docker)
- Configurable match queue: async, context-aware, graceful shutdown

Not yet built: tournaments, versioned DB migrations, multi-language support.

---

## Tech stack

| Area | Choice |
|---|---|
| Language | Go 1.26 |
| HTTP router | [chi](https://github.com/go-chi/chi) |
| Templating | `html/template`, server-rendered, embedded in the binary via `go:embed` |
| Frontend | [HTMX](https://htmx.org) 1.9 (no JS framework, no build step), Bootstrap 5.3 + Bootstrap Icons and [SVG.js](https://svgjs.dev) 3 (replay board), all from CDN |
| Persistence | SQLite via `modernc.org/sqlite` (pure Go, no CGO) and [sqlx](https://github.com/jmoiron/sqlx) |
| Auth | Cookie sessions stored in SQLite, argon2id password hashing (`golang.org/x/crypto`), per-session CSRF token checked server-side; no external provider |
| Bot isolation | Docker (`github.com/moby/moby/client`); process runner as fallback |
| Logging / metrics | [zap](https://github.com/uber-go/zap); in-process counters in `internal/obs` |
| IDs | UUIDv7 artifact IDs (`github.com/google/uuid`) |
| Lint / security | golangci-lint, govulncheck |

**Auth cookies:** `HttpOnly`, `SameSite=Strict`, `Secure` when TLS is detected or `ForceSecureCookie` is set.

**Bot isolation:** bots are compiled inside a network-disabled `golang:1.26` container and executed inside a `scratch` image. See `internal/sandbox/`.

**Schema management:** no migration framework. The schema is applied idempotently with `CREATE TABLE IF NOT EXISTS` in `internal/store/schema.go` at startup. Fine for single-node SQLite; a migration tool (e.g. goose) is needed before any destructive schema change.

**Testing:** standard library `testing` only (no testify or gomock). `make test` runs everything; `go test -short` skips Docker. Docker integration tests in `internal/submission` and `internal/matchexec` need a live daemon and skip when it is unreachable. Shared helpers: `internal/testhelper`. E2E tests live in [ferez96/progames-tests](https://github.com/ferez96/progames-tests) (Playwright, TypeScript) and run against a live instance.

**CI** (`.github/workflows/`):

All workflows run on push and PR to `master`, filtered by `paths:`.

| Workflow | Notes |
|---|---|
| `ci.yml` | build + test on Go changes |
| `lint.yml` | golangci-lint |
| `security.yml` | govulncheck; also weekly cron |
| `docker.yml` | image build; push only on push events |
| `docs-check.yml` | lychee link check on `**/*.md` |

**Build and deploy:** `Makefile` (`make build|test|check`), `Dockerfile` (production image), `docker-compose.yml` (local full stack with container isolation).

---

## Running

### Prerequisites

- Go 1.26+
- Docker (optional; process runner used as fallback)

### With docker-compose

```bash
docker-compose up --build
```

### Local (no Docker isolation)

```bash
go run ./cmd/progames
```

### Make targets

```bash
make build   # compile to bin/progames
make test    # tests; Docker-dependent tests skip without a daemon
make check   # vet + lint + vuln
```

---

## Contributing

Agent and contributor rules: [`AGENTS.md`](AGENTS.md). Production readiness checklist: [`docs/engineering/production-readiness.md`](docs/engineering/production-readiness.md). Docs layout and update rules: [`docs/AGENTS.md`](docs/AGENTS.md). Commit format: [`docs/engineering/commit-standard.md`](docs/engineering/commit-standard.md).

---

## Author

**Dương Thái Minh** — distributed systems, cloud architecture, system design.

## License

MIT
