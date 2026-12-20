---
name: project_misc_pages_plan
description: COMPLETE (2026-12-19). Hosted two of Tony's own JavaScript apps as pages under misc/: AccessibleIconGenerator and GuessTheNumber. Both linked from index.html, given the site accessibility pass, CSS inlined, JS split into modules, JSZip localized, all tested, committed (3 commits) and pushed. Holds the recommended commit description used for AccessibleIconGenerator.
metadata:
  type: project
---

# Misc pages: AccessibleIconGenerator and GuessTheNumber

Tony decided to host two of his own static JavaScript apps directly on
tsatria03.github.io (not off-site). Trimmed deployment copies were placed under
misc/ (the full repos were cloned into user/ first, then deleted; user/ is empty
again). As of 2026-12-19 both are present but UNTRACKED (24 new files, no
modifications to existing files), not referenced anywhere, and not yet matching
the site's accessibility conventions.

## What is on disk (untracked) — current layout after Tony's refactor
Tony reorganized both apps during the cleanup (consolidated, then re-split into
modules, inlined CSS, removed the examples PNGs and manifest files, downloaded
JSZip locally). Final layout:
- misc/AccessibleIconGenerator/: index.html, index.js, modules/jszip.min.js
  (real JSZip v3.10.1, downloaded so no CDN needed), modules/speech.js.
  GitHub desc: "An easy to use png generator for mobile games made in javascript."
- misc/GuessTheNumber/: index.html, index.js, modules/sound.js,
  modules/options.js, modules/speech.js, sounds/ with high/low/start/stop .mp3.
  GitHub desc: "A quick beginner game made in javascript."
  (mp3s publish fine: the *.mp3/*.ogg/*.wav gitignore patterns were removed
  earlier for SimpleFighter — see [[project_version_txt_autoupdater]].)

These are source repos of Tony's own (AccessibleIconGenerator, GuessTheNumber),
both public, both last pushed 2026-03-12. See [[project_repo_ownership]].

## Recommended git description for AccessibleIconGenerator (Tony, 2026-12-19)
Tony recommends this text as the commit description. These are the earlier
changelog entries that have since been REMOVED from the AccessibleIconGenerator
repo, reused here to describe the app on the site:

    The following icon sizes are now checked by default. 192 and 512.
    Fixed some issues with validating checkboxes for choosing icon sizes.
    Replaced the list selector for icon sizes with actual multi selectable checkboxes.
    Added zip generation for icons to the downloads section of the page.
    Added automatic manifest.json generation to the downloads section of the page.
    The headings for generating and downloading icons are now hidden unless the buttons associated with them are pressed.
    Added a combo box for selecting common icon sizes.

## Done (2026-12-19, all tested by Tony)
- index.html: both apps linked under "Miscellaneous pages" with relative
  trailing-slash paths (misc/AccessibleIconGenerator/, misc/GuessTheNumber/).
  The audio_game_info page was deleted by Tony and its link removed.
- Accessibility/site-convention pass on both index.html: lang="en", viewport,
  meta description (GitHub wording), data-URI T favicon, main landmark.
- GuessTheNumber: fixed a broken inline load handler (missing "});"), and
  bumped Game Settings from h3 to h2. (The earlier broken apple-touch-icon and
  manifest refs Tony removed himself.)
- AccessibleIconGenerator: button label polished "Generate icon Preview" ->
  "Generate Icon Preview".
- CSS inlined into each index.html <style>; both style.css files deleted.
- JS re-split into modules and the <script> tags rewired to the real files
  (index.js + modules/*). JSZip now loaded from the local downloaded copy.

## Committed (2026-12-19), 3 commits on main, then pushed
- 2336cc6 Add AccessibleIconGenerator to the misc pages. (4 files; body = the
  recommended removed-changelog description above)
- bd80b8c Add GuessTheNumber to the misc pages. (9 files, incl. 4 mp3s)
- 6446c4b Link the new misc apps and remove the audio game info page.
  (index.html updated, misc/audio_game_info/index.html deleted)

## Status
COMPLETE 2026-12-19. All site edits done, tested, committed (3 commits on main)
and pushed to origin.

## Q&A log
- Host on the site vs off-site? Tony chose on-site, under misc/.
- Which apps? AccessibleIconGenerator and GuessTheNumber (both Tony's own, not
  the private guessnum_js mirror of Adel Spence's game).
- Commit description for the icon generator? Tony supplied the removed-changelog
  text above (recorded 2026-12-19).
