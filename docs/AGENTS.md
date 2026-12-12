# Working with docs

Applies to everything under `docs/`. Repo-wide invariants are in the root [`AGENTS.md`](../AGENTS.md).

## Scopes

| Scope | Answers | Location | Authority |
|---|---|---|---|
| Product | What the system does, for whom, in what order | `product/` | `SPECS.md` is normative |
| Engineering | How it is built and why | `engineering/` | ADRs record decisions; `architecture/` maps current shape |

Product docs never prescribe implementation; engineering docs never redefine behavior. If one needs the other, link, do not copy.

## Where things go

| Content | File |
|---|---|
| Product behavior and contracts | `product/SPECS.md` |
| Milestone delivery state | `product/ROADMAP.md` |
| User stories | `product/epics/epic-NNN-<name>/stories/us-NNN-<slug>.md` |
| Bugs | `product/epics/epic-NNN-<name>/bugs/bug-NNN-<slug>.md` |
| Architecture decision | `engineering/decisions/ADR-NNN_<slug>.md` |
| Current layer map, packages, extension guides | `engineering/architecture/system-overview.md` |
| Commit format | `engineering/commit-standard.md` |
| Operational or design notes for one concern | `engineering/<concern>.md` |
| Setup, run, test, tech stack | root `README.md` |
| Rule that holds repo-wide | root `AGENTS.md` |
| Rule for one area of code | `.claude/rules/<area>.md` with `paths:` |

New file: put it in the matching scope directory, then link it from the nearest index (`product/README.md` for product docs, root `README.md` for engineering docs). `docs/` root holds only this file.

## Reading

- Behavior question: `SPECS.md` first; `product/README.md` lists which sections to follow.
- Structure question: `system-overview.md`, then the code.
- "Why was it done this way": ADRs.

## Writing and updating

- Epics, stories, bugs: must not conflict with `SPECS.md`; keep the section reference when the spec is renumbered.
- ADRs: new decision is a new number. Do not rewrite an accepted ADR; supersede it with a new one and update the old one's Status. Required sections: Status, Date, Deciders, Normative source, Context, Decision, Consequences.
- Change a package boundary, import rule, or extension point: update `system-overview.md` in the same change.
- Change delivery state (story done, milestone moved): update `ROADMAP.md` and the story file.
- Add or rename a config/env var, command, or prerequisite: update `README.md`.
- Same fact in two places is a defect. Keep it in the owning file and link.
- Relative links only; CI (`docs-check.yml`, lychee) fails on a broken link in any `*.md`.
- Language: English, American spelling.
