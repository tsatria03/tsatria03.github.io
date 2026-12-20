---
name: project_accessibility_cleanup_plan
description: COMPLETE (2026-12-18) — accessibility and consistency cleanup of the site HTML (heading hierarchy, landmarks on every page, skip link, link consistency, indentation, spelling) plus inline meta descriptions, favicon and back-to-top anchor, and an extra BGT-to-NVGT wording fix on index.html; all 7 sections built and tested; Q&A log
metadata:
  type: project
---

# Accessibility cleanup plan

A cleanup pass over the hand-written HTML, mostly on the root index.html and the
Audio Game Info page, to improve screen reader navigation and tidy a few
inconsistencies. No new files, no build step: any CSS stays inline per
[[feedback_no_separate_asset_files]]. Came out of a 12-point review on
2026-12-18.

## Status of each review point

- Agreed to fix: heading hierarchy, landmarks, link consistency, indentation,
  spelling.
- Unblocked, optional (depend on embedding CSS/JS inline, which is fine):
  skip link, meta descriptions, favicon, back-to-top anchor.
- Withdrawn as intentional: version.txt coverage, deleting the New File scratch
  pads, the archive passwords. See [[project_version_txt_autoupdater]],
  [[project_new_file_scratchpads]], [[project_archive_passwords]].

## Proposed sections (build order, one at a time)

Section 1, heading hierarchy (index.html): SETTLED 2026-12-18. One h1 for the
page, "My Projects". Demote the current Introduction and Notice h1s to h2 so
they stay as navigable sections. Apps, Games and the Misc headings stay at h2,
nested correctly beneath the one h1 so screen reader heading navigation is
linear. BUILT 2026-12-18: added h1 "My Projects", Introduction and Notice are
now h2, Miscellaneous Links raised from h3 to h2; outline verified linear
(h1, then h2 sections, Available Misc Pages an h3 under Miscellaneous Links).
Test passed (Tony, 2026-12-18). SECTION 1 COMPLETE.

Section 2, landmarks: SETTLED 2026-12-18, every page. Wrap each page's main
content in a main element and the link lists on index.html in a nav, giving
quick jump points. Applies to index.html, the project pages and the misc pages.
BUILT 2026-12-18: all 10 pages wrapped in a main (index.html's main has
id="main"); index.html's three link lists wrapped in nav aria-label Apps, Games
and Miscellaneous pages. The skip link target was repointed from #apps to #main
here (a piece of Section 3); verified one balanced main per page. Test passed
(Tony, 2026-12-18). SECTION 2 COMPLETE.

Section 3, skip link (index.html): keep the existing skip link but make it the
standard hidden-until-focused pattern with three lines of inline CSS, and point
it at the start of the main content rather than the Apps list. NOTE: the
target was already repointed from #apps to #main in Section 2, so Section 3 now
only adds the hidden-until-focused CSS. BUILT 2026-12-18: inline style in
index.html head, .skip positioned off-screen at left:-1000px, returned to
left:0 on :focus. Test passed (Tony, 2026-12-18). SECTION 3 COMPLETE.

Section 4, link consistency (index.html): make the Audio Game Info link use the
same trailing-slash style as the project links, or settle on one style for all.
BUILT 2026-12-18: Audio Game Info link changed from misc/audio_game_info/index.html
to misc/audio_game_info/; the two external misc links left as full URLs.
Test passed (Tony, 2026-12-18). SECTION 4 COMPLETE.

Section 5, indentation (index.html): normalize the irregular list-item
indentation. BUILT 2026-12-18: reindented to one scheme (body-level elements at
2 spaces, paragraph text and list items at 4, wrapper tags aligned); git diff -w
confirms content byte-identical, whitespace only. Test passed (Tony,
2026-12-18). SECTION 5 COMPLETE.

Section 6, spelling (misc/audio_game_info/index.html): correct the typos
(basicly, graffics, threw, ritch, atmospeeric, seens, diverce, lanscapes,
actualy, breefely, cattigories, there/their, Puzzel, lojic, and the rest).
BUILT 2026-12-18: 14 fixes across the two intro paragraphs and the Puzzle and
logic heading (which also lost a double space); grep confirms no target typo
remains. Left out of scope (spelling pass only), flagged to Tony for a possible
later pass: a double period in MMORPGs, a space-before-comma and an unclosed
parenthesis in Muds, and a capitalized "Didactic" in Educational games.
Test passed (Tony, 2026-12-18). SECTION 6 COMPLETE.

Section 7, optional polish: SETTLED 2026-12-18, all three included. A meta
description per page, a data-URI favicon, and a top anchor on index.html so
Back to top scrolls instead of reloading. BUILT 2026-12-18: all 10 pages got a
meta description (the 8 project pages reuse their on-page sentence; index.html
and Audio Game Info use Claude's authored lines) and the same data-URI favicon
(a dark rounded square with a white T monogram); index.html's Back to top now
points at #main. Also, at Tony's request, index.html's two BGT mentions were
changed to NVGT only (the projects are now NVGT, not BGT), an extra content fix
beyond the original seven sections. Test passed (Tony, 2026-12-18). SECTION 7 COMPLETE.

## Open questions

(all settled 2026-12-18)
## Q&A log

Q1 (Claude, 2026-12-18): reviewed the repo and raised 12 points.
A1 (Tony): agreed to points 1, 3, 5, 6 and 7 (heading hierarchy, landmarks,
link consistency, indentation, spelling). Confirmed version.txt, the New File
scratch pads and the archive passwords are intentional and not to be changed.
Asked whether CSS and JS can be embedded directly in the HTML without separate
files, which unblocks the skip link, meta descriptions, favicon and back-to-top
items.

Q2 (Claude, 2026-12-18): confirmed CSS and JS can be embedded inline (style and
script elements, inline style attributes, data-URI favicon), so the optional
items need no new files.

Q3 (Claude, 2026-12-18): for Section 1, single h1 "My Projects" with
Introduction and Notice kept as h2 sections, or fold them under the h1 with no
separate headings?
A3 (Tony): keep the h2 sections. SECTION 1 SETTLED.

Q4 (Claude, 2026-12-18): for Section 7, include all three optional items, only
some, or none?
A4 (Tony): all three. SECTION 7 SETTLED (meta descriptions, data-URI favicon,
back-to-top anchor).

Q5 (Claude, 2026-12-18): landmarks on every page or just index.html?
A5 (Tony): every page. SECTION 2 SETTLED (landmarks on index.html, the project
pages and the misc pages).

Q6 (Claude, 2026-12-18): for the Section 7 meta descriptions, reuse each page's
on-page sentence; for index.html and Audio Game Info, which have none, use
Claude's authored lines or the pages' intro text? And confirm the favicon design.
A6 (Tony): use Claude's authored lines for index.html and Audio Game Info; the
8 project pages reuse their on-page sentences; favicon is the T monogram. Tony
also asked to change index.html's BGT wording to NVGT, since the projects are
now NVGT. SECTION 7 SETTLED and the BGT->NVGT fix agreed.

PLAN COMPLETE 2026-12-18. All seven sections built and tested, plus the extra
BGT-to-NVGT wording fix on index.html. Built one section at a time
([[feedback_no_separate_asset_files]] applies throughout).
