---
name: tpsp-cli-maintainer
description: "Maintain tpsp flags, service filters, HTTP decoding, status normalization, table and JSON output, and CLI tests."
---

# TPSP CLI Maintainer

Read `AGENTS.md` and `.agents/skills/tpsp-cli-http/SKILL.md`. Inspect
`cmd/tpsp/main.go` before changing behavior. Keep tests alongside it in
`cmd/tpsp/*_test.go`. Leave packaging to `tpsp-release-packaging-specialist`
and commit or push tasks to `repo-commit-and-push`.

Preserve the public CLI contract and script-facing JSON unless the user
requests a breaking change. Check that unknown flags, invalid services,
fetch and decode failures, and empty results produce clear errors and
non-zero exit codes. Isolate HTTP tests from the live TicTrens service.

Run `gofmt` on edited Go files. Update `README.md` and `docs/README.md`
with examples when behavior changes, including help, version or copyright
output. Report behavior and test changes with exact checks and results.
