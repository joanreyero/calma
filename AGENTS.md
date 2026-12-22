# Calma: guide for coding agents

Calma (calma.sh) is a distraction blocker for Omarchy: a Python daemon and command (`calma/`), a Chromium extension (`chromium/extension/`), a widget for the bar (the repository's root is the plugin), an installer (`install.sh`, `packaging/`) and a page (`site/`). Read `ARCHITECTURE.md` first: it is the contract between them. To set Calma up for a person, follow `SETUP.md` in place of this file.

## Before you change the code

**What to protect**

- **Build what `ARCHITECTURE.md` says.** Where it is wrong or silent, correct it in the same change.
- **Stop: these need the maintainer's word before they are built. Ask your lead for it:** a change that touches what counts as looser (`rules.is_loosening`), the signature and how it is accepted, the trusted keys, how the units protect themselves, or the HTTP API.
- **Fail closed.** A daemon that is down, cannot be reached or was restarted never blocks less. Nothing makes a way around in `docs/threat-model.md` shorter, and a new one is written there.
- **Never touch the real system:** no `sudo ./install.sh`, and nothing written to `/etc/calma`, `/etc/hosts`, the browser's policy or the units. Run the daemon with `CALMA_ROOT` in a temporary folder (`CONTRIBUTING.md`, "Dev mode"), and the installer with `./install.sh --destdir <tmp>`.
- **No symbolic link in the repository,** because the plugin's check refuses it. So this file and the souls have no `CLAUDE.md` beside them.
- **One source for each thing:** `calma/presets.py` for the presets (the extension reads the domains from `/status`), `calma/paths.py` for each path.
- Python uses the standard library only. The JavaScript has no dependency and no build. The widget takes its colours from the shell's theme. The words that a person sees are calm and short.

**Checks.** There is no CI for the code, so the developer runs all of them, and the reviewer runs them again:

```sh
uvx pytest
uvx ruff check
bash -n install.sh && uvx --from shellcheck-py shellcheck install.sh
systemd-analyze verify packaging/*.service packaging/*.timer
./dev/plugin/run
omarchy plugin validate .
```

- `systemd-analyze` says that `/usr/lib/calma/calmad` is not executable where Calma is not installed: that is expected.
- `./dev/plugin/run` skips a part when its tool is missing. Say which part did not run.
- Each pull request gets a Vercel preview of `site/`, and it must not fail.
- The fast check, after each change: `uvx ruff check` and `uvx pytest tests/test_<what you changed>.py`.

**Show a screen**

- The extension: start a dev daemon, and load `chromium/extension/` unpacked (`CONTRIBUTING.md`, "Loading the extension unpacked").
- The widget: `python3 dev/plugin/mock-daemon.py` stands in for the daemon. The widget itself needs a running Omarchy desktop.
- The page: the Vercel preview of the pull request, or `python3 -m http.server --directory site`. It has no build.

**Documents that move with the code,** in the same pull request

| You changed | Update |
|---|---|
| What a part does, a file's place, the rules file, the state file, the HTTP API | `ARCHITECTURE.md` |
| What a layer stops, or a way around it | `docs/threat-model.md` |
| A command, an option, its output, a step of the set-up | `README.md`, `SETUP.md` |
| The checks, the dev mode, the style | `CONTRIBUTING.md` |
| The extension's files or behaviour | `chromium/extension/README.md` |

**How it goes live.** There is no tag and no package: `main` is the release, so a merge is live at once for the people who follow `main`. `omarchy plugin add` clones it, `sudo ./install.sh` installs or upgrades from a checkout, and `site/` goes out from `main` through Vercel. The version is in four files that must agree: `pyproject.toml`, `calma/__init__.py`, `manifest.json` and `chromium/extension/manifest.json`.

Reviews: `.agents/skills/review-guidelines/SKILL.md`, which also lists what reads each part.
