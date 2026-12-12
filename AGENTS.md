# AGENTS.md

Invariants for developing in this repository. Reference material lives in [`README.md`](README.md) and `docs/`; scope-specific rules load from `.claude/rules/`; how to work with docs is in [`docs/AGENTS.md`](docs/AGENTS.md).

## Source of truth

1. `docs/product/SPECS.md` – product behavior (normative)
2. `docs/engineering/decisions/ADR-*.md` – why architectural choices were made
3. Code – how it is implemented

Spec and request conflict: align to the spec and call out the conflict. Do not edit `SPECS.md` unless asked; sections marked LOCKED change only by explicit decision.

## Commands

```bash
make build         # compile to bin/progames
make test          # all tests; Docker-dependent tests SKIP silently when the daemon is unreachable
make check         # vet + lint + vuln
go test -run TestName ./internal/<pkg>/    # single test

# before every commit (required)
go fmt ./cmd/... ./internal/... ./pkg/...
go mod tidy
```

A change in `internal/matchexec` or `internal/submission` is verified only when `go test -v ./internal/matchexec/ ./internal/submission/` runs with a reachable Docker daemon and shows no `SKIP`.

## Guardrails

- Tooling scope is `./cmd/... ./internal/... ./pkg/...` (the Makefile's `PACKAGES`). Never bare `./...` with `go vet`, `gofmt`, `govulncheck`: `artifacts/` holds intentionally invalid Go source.
- `artifacts/` is runtime data (user bot sources and binaries). Do not modify.
- Never run bare `go build ./cmd/progames/` (drops a binary at the repo root); use `make build`.
- Each package has one scope and imports only in the direction fixed by `docs/engineering/architecture/system-overview.md`. Corollaries: no display logic in `service`; `web` reaches data only through `service`. Changing a direction needs an explicit decision.
- A change to a package boundary, config/env var, command, or delivery state updates the owning doc in the same change (map: [`docs/AGENTS.md`](docs/AGENTS.md)).
- Commits: Conventional Commits; project deltas in [`docs/engineering/commit-standard.md`](docs/engineering/commit-standard.md).

## Workflow

1. Read the target files and nearby tests; follow existing patterns.
2. TDD: write the failing test first, watch it fail for the right reason, then implement.
3. Verify with the commands above.
