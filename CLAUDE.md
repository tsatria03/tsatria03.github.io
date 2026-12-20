# CLAUDE.md

Guidance for Claude Code when working in this repository.

## What this repo is

This is `tsatria03.github.io`, a GitHub Pages static site that acts as a landing
page for Tony's NVGT audio apps and games, plus some extra pages. It is
hand-written HTML with no CSS files, no JavaScript files, and no build step.
Keep it that way unless asked otherwise. If styling or scripting is needed,
embed it inline (a `<style>` or `<script>` element, inline `style` attributes,
or a data-URI favicon) rather than adding separate asset files.

The site's audience is primarily blind and visually impaired users, so semantic
HTML and correct heading structure matter more than visual design.

## Structure

- `index.html` — the landing page, linking to each project.
- `projects/apps/<Name>/index.html` — one page per app.
- `projects/games/<Name>/index.html` — one page per game.
- `misc/AccessibleIconGenerator/` and `misc/GuessTheNumber/` — two of Tony's own
  JavaScript apps hosted on the site, linked from the landing page under
  Miscellaneous. (The old `misc/audio_game_info/` page was removed 2026-12-19.)
- `aidocks/` (notes), `CLAUDE.md` (this guide) and `build/` (an accessible git
  helper) are tracked in git but kept out of the published site by `_config.yml`
  (see Memory below). `_config.yml` itself is the Jekyll config that does this.

## Intentional decisions — do not "fix" these

- Archive passwords in download filenames (e.g. `password_is_FluentSprinter`):
  deliberate. Each release archive is password-protected so it is not falsely
  flagged by antivirus; the password is put in the archive name so users know
  it. This is not meant as real security.
- `version.txt` exists only for StrideRush and ToyMania, because only those two
  games have an in-app auto-updater that reads it. Other games do not need one.
- `New File.txt` and `New File2.txt` at the repo root are Tony's personal
  scratch pads. Do not delete them. They are gitignored via `New File*.txt`.

## Memory

Store project memories in the `aidocks/` folder, following the same convention
as Tony's other NVGT projects (see `games/StrideRush/aidocks/` for the fullest
example). As of 2026-12-19 the folder is tracked in git (so it survives a fresh
clone) but excluded from the published site via `_config.yml`, so none of it is
reachable at a `tsatria03.github.io/aidocks/` URL. It is NOT private, though:
because this repo is public, aidocks is readable by anyone on github.com. Keep
the `_config.yml` exclude list intact, and do not put anything truly sensitive
in aidocks.

Two subfolders:

- `aidocks/general/` — standing topics: project facts, feedback on how to work,
  references. One fact per file.
- `aidocks/plans/` — one file per plan, kept whether the plan is completed or
  still in progress (incomplete). Nothing is deleted when a plan is done.

Conventions:

- File names use a type prefix and underscores: `project_`, `feedback_`,
  `reference_`, `user_`. A plan is `project_<thing>_plan.md`. The frontmatter
  `name` matches the filename.
- Each file has frontmatter (`name`, `description`, `metadata: type`) then the
  body. For feedback and project facts, follow with `**Why:**` and
  `**How to apply:**`. Link related memories with `[[name]]`.
- A plan file records a Status in its `description` (for example `COMPLETE`
  with a date, or `DROPPED`) and keeps a Q&A log of the design discussion.
- Report a plan's status from the plan file itself, never from its `MEMORY.md`
  line, which can go stale. When a status changes, update the description, the
  Status line, and the `MEMORY.md` line together.
- `aidocks/MEMORY.md` is the index for both folders. Add a one-line pointer for
  every new memory, under the right heading.
- Write new files in this folder with CRLF line endings, matching the other
  projects.

## Shell

Tony's global preference is the Bash tool (Git Bash) for shell commands, not
PowerShell, unless a task genuinely requires PowerShell.
