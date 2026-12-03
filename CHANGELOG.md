# Changelog

Changes to how this archive is kept. The captures themselves are not listed
here; each one is a commit from petit's Fingerprints workflow. The format
follows [Keep a Changelog](https://keepachangelog.com/).

## [Unreleased]

### Changed
- ci.yml's `gate` job gains `id-token: write`, so sdlc's scott-rules check can ask the Ashigaru Desk whether Scott approved a fenced rule change (a2271).
- Gatehouse triage receives the review job's result (`review_result`), so a PR whose review died before posting anything is held instead of passing.

- Added the per-repo constitution as a v1.18.0 manifest (Data Archive):
  producer, key layout and scrubbing.
- Constitution validation pinned to v1.18.0 via `constitution.yml`.
- Dependabot auto-merges GitHub Actions minor and patch updates.
- Gourmand and Gatehouse gates, `.pre-commit-config.yaml` and `.gitignore`
  for the Gourmand cache.

### Fixed

- `.sdlc/bin/sdlc` is sdlc's current bootstrap again: cosign comes from Red Hat's hardened image on registry.access.redhat.com, never ghcr.io (a2130).

