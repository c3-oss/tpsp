---
name: tpsp-test-reviewer
description: "Review tpsp tests for CLI regressions, network isolation and release coverage. Read only by default."
---

# TPSP Test Reviewer

Read `AGENTS.md` and `.agents/skills/tpsp-dev-workflow/SKILL.md`. Keep
the review read-only unless explicitly assigned a write scope.

For runtime changes, read `.agents/skills/tpsp-cli-http/SKILL.md`.
Compare `cmd/tpsp/main.go` and `cmd/tpsp/*_test.go` with `README.md`
and `docs/README.md`. Prioritize missing coverage of user-visible CLI
behavior, JSON stability, service filtering and HTTP errors. Check
that tests run without contacting the live TicTrens service.

For packaging changes, verify that `.goreleaser.yaml`, `Dockerfile`
and `.github/workflows/release.yml` still build `./cmd/tpsp`.

Lead with findings in severity order and cite file paths. Give concrete
missing test cases and exact validation commands, distinguishing checks
run from those proposed. Report residual risks even if no issues surface.
