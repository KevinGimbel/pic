# CHANGELOG

There's no releases but here's a changelog now.

## 2026-12-17

- **Updated** pi to 1.10.0
- **Changed**: pin node image to `node:26.15-trixie-slim`

## 2026-11-12

- **Updated** pi to 1.5.2

## 2026-11-05

- **Added** new volume mount `--volume "$HOME/.pi/agent/sessions:/home/node/.pi/agent/sessions:rw,nodev,nosuid,noexec"` so sessions are shared with the host system. This allows integrating the sessions with other toolings, like [atuin threads](https://docs.atuin.sh/latest/ai/threads/)
- **Added** executable `pic` which runs the shellscript (`run-pi-podman.sh`)
- **Added** instructions for setting up a symlink for `pic` executable to `pi`/`pic` so external tools (like atuin) can use `pic`
- **Updated** pi to 1.5.0
