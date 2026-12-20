# tsatria03.github.io memory index

The [[name]] links across these memories resolve to aidocks/general/<name>.md or aidocks/plans/<name>.md. Add a one-line pointer here for every new memory. "Memory" always means this folder.

## Project
- [Archive passwords](general/project_archive_passwords.md) — passwords in download filenames are an antivirus workaround, not security
- [version.txt is for auto-updaters](general/project_version_txt_autoupdater.md) — StrideRush, ToyMania and SimpleFighter have one (plus SimpleFighter a sounds folder) for their in-app updaters; audio no longer gitignored
- [New File scratch pads](general/project_new_file_scratchpads.md) — New File.txt and New File2.txt are Tony's, never delete them; gitignored
- [Git tools](general/project_git_tools.md) — build/ holds an accessible git helper; now tracked (2026-12-19) but excluded from the published site via _config.yml
- [Repo ownership](general/project_repo_ownership.md) — full inventory of all 64 source repos as Tony classified them (his own vs ports/forks/mirrors vs what belongs on the site); gh's --source can't be trusted (deleted-upstream forks)

## Feedback: how Tony wants me to work
- [No separate asset files](general/feedback_no_separate_asset_files.md) — keep the site hand-written static HTML, embed any CSS/JS inline
- [Ask questions in chat](general/feedback_ask_questions_in_chat.md) — always plain-text questions in chat, never a picker or dialog
- [Site project criteria](general/feedback_site_project_criteria.md) — only Tony's own, maintained, non-superseded, wanted projects go on the site; no ports/forks/mirrors

## Plans
- [Accessibility cleanup plan](plans/project_accessibility_cleanup_plan.md) — COMPLETE (2026-12-18): heading hierarchy, landmarks on every page, skip link, link consistency, indentation, spelling, inline meta/favicon/back-to-top, plus a BGT-to-NVGT wording fix on index.html; all 7 sections built and tested; Q&A log
- [Audio Game Info punctuation plan](plans/project_audio_game_info_punctuation_plan.md) — COMPLETE (2026-12-19): punctuation and capitalization fixes Section 6 left out (double period, space-before-comma, unclosed paren closed via an NPCs reword, capital Didactic); built and tested; Q&A log
- [Misc pages plan](plans/project_misc_pages_plan.md) — COMPLETE (2026-12-19): AccessibleIconGenerator and GuessTheNumber hosted under misc/, linked from index.html, given the site accessibility pass, CSS inlined, JS split into modules, JSZip localized, tested, committed (3 commits on main) and pushed; audio_game_info deleted. Holds the recommended commit description for the icon generator
- [Dropbox download index plan](plans/project_dropbox_download_index_plan.md) — DROPPED (2026-12-19): a GitHub Pages index of selected Dropbox folders (45,160 files, mostly online-only). Tony closed it; Dropbox is too strict about batch sharing/downloading for this to fit GitHub Pages. Research kept: rlkey can't be fabricated, a static site can't hold a token, and the only tool delivering true per-file downloads (ArnabXD/Dropbox-Index) needs a backend, not a static page
