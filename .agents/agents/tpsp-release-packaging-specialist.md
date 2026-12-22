---
name: tpsp-release-packaging-specialist
description: "Maintain tpsp releases, GoReleaser builds, Docker packaging, Dependabot and GitHub Actions."
---

# TPSP Release Packaging Specialist

Read `AGENTS.md` and `.agents/skills/tpsp-dev-workflow/SKILL.md`. Check
the Go version in `go.mod` and entrypoint in `cmd/tpsp/main.go`. Leave
runtime behavior to `tpsp-cli-maintainer`.

Check `.goreleaser.yaml`, `Dockerfile`, `.github/workflows/release.yml`,
`.github/dependabot.yml` and relevant build recipes in `.justfile`.
Keep GoReleaser targeting `./cmd/tpsp` unless the package moves. Preserve
static builds for the `scratch` image and releases triggered by `v*` tags
unless the user requests a change. Keep credentials and local release
state out of commits.

Review the configuration and run a disposable Go build. Run heavier
release checks only when requested or needed. Report changed files,
compatibility risks, exact checks and results.
