# Otto — Homebrew tap

**Website: [dockndevai.github.io/orrin-site](https://dockndevai.github.io/orrin-site/)**


[Otto](https://github.com/dockndevai/otto-assist) is a voice & a screen for the Claude you
already run: a macOS menu-bar assistant that talks to your own Claude Code (your MCP servers,
subagents, skills, `CLAUDE.md`) and renders answers on a JARVIS-style canvas.

## Install

Otto's app repo is private, so install from the tip of `main` over your SSH key:

```bash
brew tap dockndevai/otto https://github.com/dockndevai/homebrew-otto.git
brew install --HEAD dockndevai/otto/otto
otto setup          # one-time: builds the Python env + downloads the Whisper model
```

Then run it:

```bash
otto start                 # foreground — dashboard at http://127.0.0.1:8000
# or keep it in your menu bar, starting at login:
brew services start otto
```

You need read access to `dockndevai/otto-assist` and an SSH key on your GitHub account.

## Update

```bash
brew upgrade --fetch-HEAD dockndevai/otto/otto
```

## Uninstall

```bash
brew services stop otto
brew uninstall otto
brew untap dockndevai/otto
```

## What the formula does

- Installs `ffmpeg`, `portaudio`, `python@3.12`.
- Vendors Otto's source into the Cellar and puts an `otto` launcher on your `PATH`.
- On first `otto` run, builds a virtualenv in `~/Library/Application Support/Otto/venv`
  (the heavy Whisper/torch deps are too large to ship as Homebrew resources).
- `brew services` manages the menu-bar login item (label `homebrew.mxcl.otto`).
