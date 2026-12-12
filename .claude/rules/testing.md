---
paths:
  - "**/*_test.go"
---

# Tests

- Standard library `testing` only; no testify or gomock.
- Edge cases are part of done: empty and invalid input, every error return, and for bots the timeout, crash, illegal-output and oversized-stdout-line paths. A happy-path-only test does not count.
- Docker-dependent tests get the client from `testhelper.NewDockerClient(t)`, never `nil`, and build config with `testhelper.TestConfig`.
