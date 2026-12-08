# indranandjha1993/tap

A [Homebrew](https://brew.sh) tap for my open-source macOS tools. Each package below installs on its own — pick the one you want.

| Package | Type | What it is | Version |
|---------|------|------------|---------|
| [devvm](#devvm) | CLI (formula) | A complete developer VM on OrbStack, managed from one command | [![devvm](https://img.shields.io/github/v/tag/indranandjha1993/devvm?label=)](https://github.com/indranandjha1993/devvm/tags) |
| [LinkRouter](#linkrouter) | App (cask) | Choose which browser opens each link you click | [![LinkRouter](https://img.shields.io/github/v/release/indranandjha1993/LinkRouter?label=)](https://github.com/indranandjha1993/LinkRouter/releases/latest) |

## Add the tap

Run this once. It only tells Homebrew where to find the packages; nothing is installed yet.

```bash
brew tap indranandjha1993/tap
```

---

## devvm

A command-line tool that creates and manages an Ubuntu VM with six languages, MySQL, PostgreSQL, Redis, S3-compatible storage, Grafana observability and Nginx app hosting.

**Requires** [OrbStack](https://orbstack.dev) — `brew install orbstack`

**Install**

```bash
brew install indranandjha1993/tap/devvm
devvm init          # create the VM and install everything
```

**Update**

```bash
brew upgrade devvm
devvm upgrade       # sync the VM with the new version; your data is not touched
```

**Uninstall**

```bash
devvm destroy       # optional: deletes the VM and all data in it
brew uninstall devvm
```

Documentation and source: [github.com/indranandjha1993/devvm](https://github.com/indranandjha1993/devvm)

---

## LinkRouter

A small native macOS app you set as your default browser. Click a link in any app and pick the browser to open it in, or route links automatically with rules.

**Requires** macOS 13 (Ventura) or newer

**Install**

```bash
brew install --cask indranandjha1993/tap/linkrouter
xattr -dr com.apple.quarantine /Applications/LinkRouter.app
```

The second command is required. LinkRouter is ad-hoc signed, not notarized by Apple, so macOS will refuse to open it until the quarantine flag is cleared.

Then open LinkRouter and make it the default browser under **System Settings → Desktop & Dock → Default web browser**.

**Update**

```bash
brew upgrade --cask linkrouter
xattr -dr com.apple.quarantine /Applications/LinkRouter.app
```

**Uninstall**

```bash
brew uninstall --cask linkrouter        # add --zap to also remove its settings
```

Documentation and source: [github.com/indranandjha1993/LinkRouter](https://github.com/indranandjha1993/LinkRouter)

---

## Troubleshooting

**`brew upgrade` does not see a new version** — refresh the tap, then try again:

```bash
brew update
```

**"LinkRouter is damaged and can't be opened"** — the quarantine flag is still set. Run the `xattr` command from the install steps.

**Remove the tap** (after uninstalling the packages):

```bash
brew untap indranandjha1993/tap
```

## Issues

Report problems in the project they belong to: [devvm issues](https://github.com/indranandjha1993/devvm/issues) · [LinkRouter issues](https://github.com/indranandjha1993/LinkRouter/issues). Use this repository's issues only for problems with the Homebrew packaging itself.
