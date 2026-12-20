---
name: project_git_tools
description: The build/ folder holds git_tools, a screen-reader-friendly git helper; it is gitignored, not published
metadata:
  type: project
---

The build/ folder holds a development tool: git_tools.py, launched by
git_tools.bat with Python 3.12. It is an accessible, interactive text-menu git
helper (commit, undo, push, history, create and copy tags, soft and hard
reset), with Y/N prompts that accept Enter for yes because a screen reader does
not voice capital letters. It finds the repo root via git rev-parse.

**Why:** Tony keeps it in the repo working tree but out of version control
(2026-12-18), because this is a GitHub Pages site where anything committed is
served publicly, and git_tools is dev tooling, not site content.

**How to apply:** build/ is gitignored, alongside aidocks/ and CLAUDE.md. Do not
commit it or suggest publishing it. See [[feedback_no_separate_asset_files]].
