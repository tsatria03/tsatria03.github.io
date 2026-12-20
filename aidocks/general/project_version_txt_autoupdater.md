---
name: project_version_txt_autoupdater
description: Which games have version.txt (StrideRush, ToyMania, SimpleFighter) and why, for their in-app auto-updaters
metadata:
  type: project
---

StrideRush (5.2), ToyMania (5.2) and SimpleFighter (15.0) have a version.txt
file in their project folder.

**Why:** those games ship an in-app auto-updater that reads version.txt over the
Pages site to decide whether a newer release exists. SimpleFighter's updater
also pulls a sound from the site (projects/games/SimpleFighter/sounds/pi2.ogg,
an online-progress sound). ClassicStand and CookieCraze have no auto-updater, so
they need no version.txt.

**How to apply:** Only give a game a version.txt (or a sounds folder) if it
actually has an updater; do not add them elsewhere for consistency, and do not
treat the partial coverage as a bug. For the updater to work these must stay
tracked and published, so the repo's .gitignore no longer ignores
*.ogg/*.mp3/*.wav (Tony removed those lines 2026-12-19). SimpleFighter's
version.txt and sounds were recovered from history (commit 708af88^) on
2026-12-19 when its page was restored. See [[project_repo_ownership]].
