---
paths:
  - "internal/store/**"
  - "internal/service/**"
  - "internal/submission/**"
  - "internal/matchexec/**"
---

# Status values and schema

- `submissions.status`, `matches.status`, `agents.type`, `agents.status` are raw strings; no typed enums exist. Allowed values and transitions: `SPECS.md` §14.5 (LOCKED). They are set in `internal/store/match.go`, `internal/store/agent.go`, `internal/store/store.go` (system agent seed) and `internal/submission/submission.go` (`compiled` / `invalid`). Before adding or changing one, grep every consumer (`service`, `web`, `matchexec`, `obs`).
- Game results: use the `service.Result*` constants in `internal/service/model.go`, not raw strings.
- No migration framework: `internal/store/schema.go` is `CREATE TABLE IF NOT EXISTS`, so changing an existing column never reaches an existing DB. That needs an explicit decision.
