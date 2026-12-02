# Changelog

## 2026-12-02 — Coddy 1.4.61

- `coddy` copied from `ghcr.io/coddy-project/coddy-agent:1.4.61` (was 1.4.28). The binary path,
  `coddy serve -H :: -P` and the `CODDY_HTTP_TOKEN` / `CODDY_HTTP_PASSWORD` gates are unchanged.
- New upstream since 1.4.28: optional OIDC sign-in for the web UI (`httpserver.login.oidc`, off
  unless configured), JavaScript UI extensions with their own settings, Git branch and graph views,
  diff review controls, standing instructions for compaction, one provider sign-in flow shared by
  Settings and first run, and fixes for remote-token refresh and Kimi tool-call recovery.

### Upgrading an existing deployment

Nothing to change. Sessions, skills and settings under `/data/coddy` and the workspace under
`/data/workspace` are kept, and the generated token and password stay the same.
