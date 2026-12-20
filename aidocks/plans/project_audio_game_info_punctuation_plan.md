---
name: project_audio_game_info_punctuation_plan
description: COMPLETE (2026-12-19) — follow-up pass fixing punctuation and capitalization quirks on the Audio Game Info page that the spelling-only Section 6 left alone (double period, space-before-comma, unclosed paren folded into an NPCs reword, capital Didactic); built and tested; Q&A log
metadata:
  type: project
---

# Audio Game Info punctuation plan

A small follow-up to the accessibility cleanup. Section 6 of
[[project_accessibility_cleanup_plan]] was spelling only, so it deliberately
left some punctuation and capitalization quirks in place. This plan fixes them.
It touches only misc/audio_game_info/index.html, content only.

## Fixes (mechanical, no wording change)

- MMORPGs paragraph: remove the stray extra period. "interact with each other.
  . They consist" becomes "interact with each other. They consist".
- Muds paragraph: remove the space before the comma. "intelligence , charisma"
  becomes "intelligence, charisma".
- Muds paragraph: close the unclosed parenthesis. The sentence opens a
  parenthesis at "(Non Playing Characters or mobs" and never closes it; add the
  closing ")" at the end so it reads "...not controlled by the player)."
- Educational games paragraph: lowercase the stray capital. "very Didactic"
  becomes "very didactic".

## Open question

- The Muds paragraph read "NPCs or NPCs (Non Playing Characters or mobs...".
  SETTLED 2026-12-18: Tony took Claude's recommendation to reword to
  "and NPCs (Non Playing Characters) or mobs", which removes the duplication and
  also closes the previously unclosed parenthesis in one change.

## Q&A log

Q1 (Claude, 2026-12-18): flagged these four quirks while doing the Section 6
spelling pass; Tony asked for a plan to fix them in a later pass.
Q2 (Claude, 2026-12-18): how to handle the "NPCs or NPCs" duplication?
A2 (Tony): do what Claude recommends. Reworded to "and NPCs (Non Playing
Characters) or mobs".

PLAN SETTLED and BUILT 2026-12-18: all four fixes applied to
misc/audio_game_info/index.html (very didactic; "each other. They consist"; no
space before the comma in the statistics list; NPCs reword that also closes the
parenthesis); grep confirms none of the quirks remain. Test passed (Tony,
2026-12-19). PLAN COMPLETE.
