---
name: project_dropbox_download_index_plan
description: DROPPED (2026-12-19). Plan for a GitHub Pages index page that links to Tony's Dropbox files/folders for download. Tony closed it: a per-file download index is out of scope for GitHub Pages because Dropbox is strict about batch file sharing/downloading. Research kept below in case it is ever revisited.
metadata:
  type: project
---

# Dropbox download index

Tony's idea: a page under misc/dropbox_files/ that indexes selected Dropbox
folders as a file-explorer-like listing, where each file is a direct download
(Dropbox dl=1 link). Possibly per-subfolder index pages later so the main page
does not get huge.

## Folders in scope (all confirmed to exist on disk 2026-12-19)
Under C:\Users\tonys\Dropbox\computer\Laptop77smbaai\ :
- apple/Applications (85 files, 2 subdirs)
- apple/Sound libraries (602 files, 23 subdirs)
- google/Aplications (77 files)
- google/Miscellaneous/Audio files (274 files, 33 subdirs)
- google/Miscellaneous/Daisy books (52 files)
- google/Miscellaneous/Movies (48 files)
- google/Miscellaneous/Music (1,339 files)
- google/Miscellaneous/Podcasts (928 files)
- google/Miscellaneous/Regular books (212 files)
- google/Miscellaneous/Ringtones (34,856 files, 1,591 subdirs)
- microsoft (6,687 files, 250 subdirs)
Total: 45,160 files. Ringtones is ~77% of everything.

## Hard constraints discovered
- Online-only placeholders: most of Dropbox is not materialized on disk (641 GB
  real vs 5.6 GB on disk for the laptop folder). So the local filesystem gives
  file/folder NAMES and structure, but NOT real sizes and NOT download links.
  Real sizes would have to come from Dropbox metadata/API.
- rlkey cannot be fabricated: a Dropbox link's rlkey is a server-assigned
  sharing token. You cannot compute a file's share URL from its path. A share
  must be created (or looked up) via Dropbox, per file or per folder.
- Static site cannot hold a secret: the site is static HTML/JS on GitHub Pages,
  so no Dropbox API token can live in client-side JS (it would be public and
  expose the whole account). Click-time link generation in the browser is
  therefore NOT possible. Links must be pre-made, or a server/serverless holds
  the token (which this project does not want).
- dl=0 vs dl=1: once a real shared link exists, dl=0 is the preview page and
  dl=1 forces download. That swap is trivial in JS; only the base link can't be
  fabricated. (Tony already understood this.)
- Dropbox polices sharing: on 2026-12-19 Tony hit "We've interrupted your
  sharing activity" after only a little manual sharing. This is Dropbox's
  anti-abuse limiter. Strong evidence that mass per-file link creation (Options
  B/C below) is not viable; Dropbox is built around sharing a FOLDER, not
  minting thousands of per-file links.

## Options (cheapest to most expensive)
- Option A (RECOMMENDED): one shared folder link per top-level folder (~11
  links total, created slowly to avoid the limiter). The index links to those
  Dropbox folder pages; Dropbox itself shows sizes and does per-file and
  whole-folder (zip, dl=1) downloads. No API, no token, no secret, fewest links.
- Option B: per-file links via the Dropbox API (needs an access token on Tony's
  machine, links baked into the page) only for the SMALL folders; Ringtones and
  microsoft stay as folder links. Moderate effort; still risks the limiter.
- Option C: per-file links for all 45k files. Advised against (time, rate
  limits, page size, and now the sharing interruption).

## Possible shortcut, UNVERIFIED
If a single shared FOLDER link supports addressing a file inside it by subpath,
then Option A could give near-per-file behavior with no token: JS appends the
file's relative path (and dl=1) to the one public folder link. Two formats were
drafted to test:
- base ?rlkey=...&subpath=%2FGames%2Ffile.ext&dl=1
- base /Games/file.ext ?rlkey=...&dl=1
Also worth testing: ?preview=name&dl=1, and dl.dropboxusercontent.com host.
A first attempt used a NORMAL address-bar link (not a created share) and
returned text/html (expected, invalid test). The real test needs a genuine
public shared folder link, tested from logged-out curl: folder base with dl=1
should return a zip (content-disposition attachment) to prove the link is
public, then try the per-file formats for a real download.

## Status
DROPPED 2026-12-19 by Tony. He decided the whole feature is out of scope for
what GitHub Pages can offer, once it was clear Dropbox is extremely strict about
batch file sharing/downloading (the "We've interrupted your sharing activity"
limiter). No code was written to the site; nothing to revert. The subpath
per-file test was never completed (it was waiting on a sharing cooldown and on a
genuine public shared folder link).

If ever revisited: the only path that delivers the true "click a file, it
downloads" vision is a small backend (Path 2 above, ArnabXD/Dropbox-Index on a
free Cloudflare Worker with a read-only App-folder token) — not a static page.
The static Option A (a handful of shared folder links) remains possible too but
hands browsing off to Dropbox's own pages.

## Existing tools Tony surfaced (2026-12-19)
Two zips in Tony's Downloads, both examined (read only, not run):
- dropbox-index 0.5.0 (KosciaK/Tommy MacWilliam, ~2013-2014): Python 2 script,
  walks a local dir and writes index.html per folder with a sortable
  Name/Size/Last-Modified table and file-type icons. Links to files RELATIVELY
  (just the filename next to the index).
- pyndexer 1.1.1 (Eliphas Levy Theodoro, ~2011): Python 2, same recursive
  index.html idea, plus optional readme embed, optional AES password encryption
  of the listing, and a Flash (JW player) inline media player. Non-viewable
  files get a "?dl" suffix. Links relatively too.
Both were built explicitly for the Dropbox PUBLIC FOLDER (dl.dropbox.com/u/UID/
...), a feature Dropbox retired for free accounts in 2017 and later removed. So
neither works with today's Dropbox as-is; both are also Python 2 and pyndexer's
player is dead Flash. KEY POINT: they prove the generator half is trivial, but
they escaped the link problem only by relying on the now-dead Public folder,
which gave relative-URL file serving. That same relative-link model is exactly
how GitHub Pages serves files — so if the files fit in the repo it would just
work, but 641 GB vs GitHub's ~100 MB/file and ~1 GB repo limits rules that out.
Reusable takeaway: borrow their design for a small Python 3 generator; the link
scheme (Option A folder links, or a verified per-file subpath) still has to be
decided separately.

## Maintenance check + modern alternatives (web search, 2026-12-19)
Tony's two tools are effectively dead for modern Dropbox:
- dropbox-index: original was on Google Code (shut down 2016). jaraco/dropbox-
  index is only a packaging fork (2 stars; recent "pushes" are CI/skeleton
  bumps, not functional updates); the code is still Public-folder era. Not
  usable with today's Dropbox.
- pyndexer: no live GitHub repo found; Tony's zip is the 2011 build. Dead.

All the other STATIC, no-token indexers found are the same era/model (serve
files alongside the index, which needs the dead Public folder or GitHub Pages):
dropsite (Ruby, 2011), tlatsas/dropbox-autoindex (2011), kisssandoradam/Static-
HTML-file-browser-for-Dropbox (Py2.7, 2016), silvansky/Dropbox-XHTML-generator
(2013), ffes/dropbox-public-folder-emulator (2017), jayanta525/apindex (ARCHIVED;
indexes files IN a GitHub repo, not Dropbox). None can host 641 GB.
droplink (anderspitman, 2021) only converts ONE share link to a direct link
client-side; not a bulk/index solution.

The one LIVING, capable tool: ArnabXD/Dropbox-Index (actively maintained, ~157
commits, 31 stars, pushed Oct 2026, TypeScript/Hono + Alpine.js). It does
exactly Tony's vision: browse folders with breadcrumbs, search, sort by
name/size/date, previews (image/video/audio/markdown/text), per-file permanent
download links. BUT it is a SERVER app, not static. Needs a Dropbox app key +
secret + refresh token (refresh token never expires); hosts on Cloudflare
Workers (recommended, free), Vercel, or any Node host (VPS/Docker/Railway/Fly).
The token stays server-side, so it solves the "static site can't hold a secret"
problem, and it generates a fresh link per file on demand (far fewer Dropbox
calls than bulk-minting 45k links, so much friendlier to the sharing limiter).
Rate/size limits: not documented. KEY SECURITY NUANCE: its own warning is
"everything the app can see is public." A Dropbox App-folder app only sees a
dedicated app folder (safe, but Tony would have to put the shareable files
there). Pointing it at his EXISTING folders needs a Full-Dropbox-access token,
which could read his whole Dropbox — so anything it can see would be public.
App-folder scoping is the safe route. Accessibility of its Alpine.js UI is
unverified and would need testing for the blind audience.

## Two viable paths (reframed after the search)
- Path 1 = Option A, STATIC: stay on GitHub Pages, ~11 shared folder links
  created slowly; Dropbox's own pages do browsing/sizes/downloads. No token, no
  backend, no maintenance. Loses per-file links on Tony's own page.
- Path 2 = ArnabXD/Dropbox-Index, SMALL BACKEND: deploy a free Cloudflare
  Worker with a read-only Dropbox token. Delivers the full "click a file, it
  downloads" vision with search/previews. Costs: a separate deploy/host (not the
  static site), one-time Dropbox app setup, the App-folder-vs-Full-Dropbox
  security choice above, and unverified screen-reader accessibility.

## Q&A log
- Scope for v1? Undecided. Recommended starting with Option A to validate the
  browsing experience before any API work.
- Dropbox API token? Not yet discussed in depth; only needed beyond Option A.
- Per-file click-time generation on the static site? Not possible (secret
  problem); explained and accepted.
- Host still Dropbox? Open question raised after the sharing interruption;
  alternatives not yet explored.
