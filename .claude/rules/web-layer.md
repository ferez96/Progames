---
paths:
  - "internal/web/**"
---

# Web layer

- `fe.go` defines the service interfaces injected into `Frontend`; start there when adding a handler.
- `bff_*.go` converts service types to view models; display strings live here.
- Known debt: `bff_match.go` and `bff_practice.go` use `sql.Null*` in view models, and their outcome vocabularies differ. Do not spread either; do not fix inline unless asked.
