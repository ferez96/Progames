# Commit Standard

[Conventional Commits](https://www.conventionalcommits.org/), with these project-specific choices.

- Format: `<type>: <subject>`. No scope.
- Subject: imperative, lowercase, no trailing period, max 72 characters. Body only when the why is not obvious.
- Types: `feat`, `fix` (includes spec drift corrections), `refactor`, `test`, `docs`, `chore`, `ci`, `deps` (dependency bumps; project-specific).
- Fixing spec drift: cite the section in the subject, e.g. `fix: record stale artifacts on build failure (SPECS §16.4)`.
- Batch related changes into one commit. Split only when the changes would be reverted separately.
