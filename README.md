# Codex Desktop RPM for Fedora

ChatGPT Desktop (formerly Codex Desktop) packaged as RPM for Fedora.

- Upstream version: 26.707.62119
- Electron 42.1.0
- Built from [ilysenko/codex-desktop-linux](https://github.com/ilysenko/codex-desktop-linux)
- **No auto-updater** — no Rust compilation needed
- Auto-updated via DNF repo

## Install

```bash
sudo dnf config-manager --add-repo https://abboskhonov.github.io/codex-desktop-rpm/codex-desktop.repo
sudo dnf install codex-desktop
```

Future updates: `sudo dnf update codex-desktop`

RPM available in [Releases](https://github.com/abboskhonov/codex-desktop-rpm/releases) for manual download.
