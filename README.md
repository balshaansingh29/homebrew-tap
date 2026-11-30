# 🍺 Homebrew Tap for Cloud Gallery

Official Homebrew Tap (Formula + Cask) for [**Cloud Gallery**](https://github.com/balshaansingh29/CloudGallery).

## Install via Formula *(One-Liner — Builds from Source → `/Applications` + `cloud-gallery` CLI)*

```bash
brew tap balshaansingh29/tap && brew trust balshaansingh29/tap && brew install --formula balshaansingh29/tap/cloud-gallery && ditto "$(brew --prefix)/opt/cloud-gallery/CloudGallery.app" /Applications/CloudGallery.app
```

## Install via Cask *(One-Liner — Pre-Built DMG → `/Applications`)*

```bash
brew tap balshaansingh29/tap && brew trust balshaansingh29/tap && brew install --cask --no-quarantine balshaansingh29/tap/cloud-gallery
```
