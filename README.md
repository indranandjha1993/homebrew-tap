# Homebrew Tap

Homebrew formulae and casks for my open-source projects.

## Install

```bash
brew tap indranandjha1993/tap
brew install devvm
brew install --cask linkrouter
xattr -dr com.apple.quarantine /Applications/LinkRouter.app  # release is ad-hoc signed, not notarized
```

## Formulae

| Formula | Description |
|---------|-------------|
| `devvm` | [devvm](https://github.com/indranandjha1993/devvm) — developer VM manager for OrbStack: 6 languages, MySQL/PostgreSQL/Redis/MinIO, Grafana observability, app hosting. After `brew upgrade devvm`, run `devvm upgrade` to sync the VM. |

## Casks

| Cask | Description |
|------|-------------|
| `linkrouter` | [LinkRouter](https://github.com/indranandjha1993/LinkRouter) — tiny, fast browser router for macOS; routes every link to the browser you choose. Clear quarantine after install (see above) because releases are not notarized. |
