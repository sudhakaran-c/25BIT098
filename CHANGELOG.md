# Changelog

All notable commit-by-commit progressions for this project are documented in this file (most recent first).

---

## [9d088f3] - 2026-12-18 00:31:02 IST

- **Progression**: `None (Initial Commit)` --> `9d088f3`
- **Old Commit Hash**: `None (Initial Commit)`
- **New Commit Hash**: `9d088f3`
- **Timestamp (IST)**: `2026-12-18 00:31:02 IST`
- **Commit Message**: `Initial commit: set up Common-Template project`

### Progression Summary
Initialized the Common-Template repository with root documentation (`README.md`, `PROMPT.md`), `.gitignore`, and `opencode.json`.
Added starter workspace directories and placeholders under `Source-Code/`, `apk/`, and `assets/screenshots/`.
Included the `setup/` agent configuration (`AGENTS.md`, `COMMIT_COMMAND.md`, `setup/README.md`) and the `commit-progression-changelog-builder` skill with `update_changelog.py`.
Added the Windows keylogger source and helper scripts (`klog_main.cpp`, `build.ps1`, `run.ps1`, `check.ps1`) with `logs/.gitkeep` tracked and logs/binaries ignored.

### Keylogger Report
`setup/keylogger/Windows/logs/2026-12-17__22-04-54.log` (1.8 KB, updated 2026-12-17 22:15:54) is the newest session log and remains untracked per `.gitignore`.
It captures VS Code edits to `README.md` in `Common-Template-main` (including backspacing and copying template text), brief `/comm` typing, and browser window switches.
Earlier log `2026-12-17__21-29-07.log` records `klog_main.cpp` edits and C++ compilation checks prior to this session.
Later Git initialization, remote linking, and staging occurred after the latest log ended, so they are not recorded in the keylog file.

---

## [a2b4a70] - 2026-12-10 23:51:22 IST

- **Progression**: `a46535e` --> `57bde24` --> `a2b4a70`
- **Old Commit Hash**: `a46535e`
- **New Commit Hash**: `a2b4a70`
- **Timestamp (IST)**: `2026-12-10 23:51:22 IST`
- **Commit Message**: `chore(template): single-copy agent layout and 5-step build prompt`

### Progression Summary
Removed the duplicate root .agents/, keylogger/ and .opencode/commands copies so setup/ is the single home for the agent.
Added a root opencode.json that registers the nested skill, loads setup/AGENTS.md and defines /commit from setup/COMMIT_COMMAND.md.
Renamed the app folder SRC/ to Source-Code/ and rewrote PROMPT.md as a five-step build plan with commit checkpoints, screenshots, APK and AAB output.
Deleted the 53.63 MB apk/app-release.apk artifact and repointed setup docs, SKILL.md and update_changelog.py to setup/ paths.

### Keylogger Report
setup/keylogger/Windows/logs/2026-12-10__22-20-26.log (6.8 KB) covers this session in VS Code on application-02.
It records the OpenCode chat asking which files matter, the request to stop duplicating the agent, and the SRC to Source-Code rename.
It also shows edits to PROMPT.md, README.md and COMMIT_COMMAND.md, plus typing /commit.
A newer log, 2026-12-10__23-00-00.log, is empty, and no root keylogger/ logs exist because that folder was removed.

---

## [a46535e] - 2026-12-10 22:34:40 IST

- **Progression**: `None (Initial Commit)` --> `a46535e`
- **Old Commit Hash**: `None (Initial Commit)`
- **New Commit Hash**: `a46535e`
- **Timestamp (IST)**: `2026-12-10 22:34:40 IST`
- **Commit Message**: `first commit on the opencode`

### Progression Summary
Added the commit-progression-changelog-builder skill and the /commit slash command.
Documented the mandatory two-commit changelog workflow in AGENTS.md and PROMPT.md.
Promoted the keylogger to keylogger/ with logs/.gitkeep tracked and binaries/logs ignored.
Captured the initial project template (docs, assets, APK) in the repository's first commit.

### Keylogger Report
keylogger/Windows/logs/ contains only .gitkeep; no promoted-keylogger .log exists for this session.
The active keylogger is klog_main.exe (pid 11636) running from setup/keylogger/Windows/, writing to setup logs.
Its newest log, 2026-12-10__22-20-26.log, records the VS Code edits and git add/commit typing behind this commit.
No root-path keylog matched this commit; start the promoted keylogger/Windows copy to populate that folder.

---
