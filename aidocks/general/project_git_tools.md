---
name: project_git_tools
description: The build/ folder holds git_tools, a screen-reader-friendly git helper; it is now tracked in git (2026-12-19) but excluded from the published site via _config.yml
metadata:
  type: project
---

The build/ folder holds a development tool: git_tools.py, launched by
git_tools.bat with Python 3.12. It is an accessible, interactive text-menu git
helper (commit, undo, push, history, create and copy tags, soft and hard
reset), with Y/N prompts that accept Enter for yes because a screen reader does
not voice capital letters. It finds the repo root via git rev-parse.

**Why:** Originally kept out of version control (2026-12-18) so it would not be
served, since this is a GitHub Pages site where committed files are public. On
2026-12-19 Tony decided to TRACK it so it survives a fresh clone, once we had a
way to keep it off the published site: _config.yml excludes build (along with
aidocks and CLAUDE.md), so Jekyll does not copy it into the served site even
though it lives in the repo. Note: being in a public repo, build/ is still
readable on github.com; the exclude only governs the website.

**How to apply:** build/ is tracked but must stay in _config.yml's exclude list
so it is never served. The old gitignore entries for build/, lib/ and releases/
were removed (Tony dropped lib/ and releases/ on purpose too). aidocks/ and
CLAUDE.md are likewise tracked-but-excluded. See
[[feedback_no_separate_asset_files]].
