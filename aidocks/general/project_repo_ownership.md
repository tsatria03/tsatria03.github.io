---
name: project_repo_ownership
description: Full ownership/curation inventory of the 64 tsatria03 source repos, as Tony classified them 2026-12-19; which are truly his, which are ports/forks/mirrors, and which belong on the website
metadata:
  type: project
---

Tony classified all 64 repos that `gh repo list --source` shows under tsatria03
on 2026-12-19. gh's fork detection cannot be trusted alone: a fork whose
upstream was deleted loses its fork marker and then appears as source (see the
"not Tony's at all" group). Use this file, not `--source`, to judge ownership.

Legend: KEEP = his own, original, wanted on the site. REMOVE = currently on the
site but Tony does not want it. ADD? = his own original, not listed, a candidate.
NO-SITE = his own but he does not want it listed (unmaintained, incomplete, or
superseded). PORT = he owns the repo but the game/engine is someone else's work.
NOT-HIS = not his creation at all (deleted-upstream fork or a mirror). UNSURE =
Tony did not classify it (confirm before acting).

## On the site, keep (his own, original)
- StrideRush (4), CookieCraze (8), ToyMania (15), ClassicStand (16), SimpleFighter (19), CaveDefender (6), ClassicSimon (20) — games
- FlexRecorder (21), NeuroNest (35), WheelSpinner (37), ScenarioGenerator (33), MusicPlayer (34) — apps
- AccessibleIconGenerator (25), GuessTheNumber (26) — JS apps. Their standalone
  GitHub repos were DELETED 2026-12-19 after the apps were baked directly into
  the site under misc/AccessibleIconGenerator/ and misc/GuessTheNumber/ (trimmed
  copies, no original repo history retained). They now live only in the site
  repo; nothing standalone remains on GitHub. See [[project_misc_pages_plan]].

Protected (unmaintained but too important to Tony and players to remove,
2026-12-19): FlexRecorder, NeuroNest, ScenarioGenerator, WheelSpinner,
ClassicStand, ToyMania, SimpleFighter (re-added 2026-12-19 because players
enjoyed it), MusicPlayer (added 2026-12-19 as important), and ClassicSimon (added 2026-12-19,
important though unmaintained and a collaboration with a friend). These stay
regardless of maintenance status; see
[[feedback_site_project_criteria]]. ScenarioGenerator was briefly marked for
removal, then kept.

SimpleFighter (19) release detail: V15.00, one download asset
SimpleFighter_password_is_SpfBuilder.7z (portable 7z, password SpfBuilder),
plus a separate sounds.7z; no installer exe; the old Mac link was dropped
earlier. Its page was removed from the site before (commit 708af88) and rebuilt
2026-12-19 in the current page format.

CaveDefender (6) added to the site 2026-12-19: Tony had been undetermined, then
decided to list it because it now has an offline mode (it was previously online
only). Release V5.30, two Windows assets, CaveDefenderClient and
CaveDefenderServer (both portable 7z, password WallSmasher); no installer. It
has NO auto-updater, so it gets no version.txt and no sounds folder on the site.

## His own, original, deliberately NOT listed
- StoryBuilder (24) — mini scripting engine for interactive stories; fully his,
  but based on another project not public anywhere, and a user once accused him
  of copying them (he never had that project's source). CLOSED 2026-12-19: keep
  it OFF the site permanently. It is private "for a reason"; Tony had meant to
  set it private and forgot, so on 2026-12-19, at his explicit request, Claude
  set it private via gh (it had been public until then). Now PRIVATE.

## His own, but NO-SITE (unmaintained, incomplete, or superseded)
- ClassicSimon (20) — MOVED onto the site (Games) 2026-12-19; see the keep list above.
- WeldrynWars (23, private) — his, unmaintained, very incomplete.
- HeartbeatSimulator (27), InstrumentSimulator (28),
  YoutubeDownloader (41), DiceRoler (42), WeaponSimulator (43),
  TileSimulator (44), EasyCcalculator (46), DtmfTonesPlayer (48),
  ToneGenerator (49) — his, unmaintained; not wanted on the site. (MusicPlayer
  (34) moved OUT of this group onto the site 2026-12-19.)
- batteryUtils (32) — his NVDA add-on; does NOT qualify for the site (Tony,
  2026-12-19: an NVDA add-on is not an app or a game). Stays public, off-site.
- BKReloaded (31, private) — his, unmaintained, incomplete.
- AnonymousChatClient (47, private) — his, unmaintained.
- NVGT-Pack-Tools (29, private) — his modules, but an extension of the Legacy
  NVGT engine, which is not his (that engine is Sam Tupy's).

## PORT — he owns the repo, but the game/engine is not his
- Legacy-NVGT (2, private) — a separate repo of a much older engine; engine not his.
- GalacticColonies (3, private) — Windows/Android port; game still on mobile, not his.
- CraftingKingdom (5, private) — Mac/Windows port; game still on mobile, not his.
- RhythmRage-NVGT (7) — NVGT port of oriolgomez's BGT game; game not his.
- SixthSenseReborn (9), Mindsight-Windows (10), Heathcote-Windows (11),
  CodenameCygnus-Windows (12), VirtualBalloon-Windows (13, private),
  AudioArchery-Windows (14, private), SixthSenseOriginal (17),
  InsideTheCave-Windows (18), SixthSence-NVGT (45, private) — Windows/Mac ports
  of games recovered from iOS/binary; the games are not his.
- Daily-life (53, private) — an old BGT game someone else open-sourced, then
  deleted while Tony had it forked; game not his.

## NOT-HIS at all (deleted-upstream forks, or mirrors)
- eternalrecorder (22), infinite_battle (30), BeSTspeak (36),
  blackjack-NGT (51), OldSideScrollerEngine (61), MarchMassacre (62),
  DragonPong (63), BlackSquare (64) — were forks; upstream deleted, so gh now
  shows them as source. Not his.
- rbstudios (38), guessnum_js (39) — mirrors of his friend Adel Spence's work.
- Test (40), ngt-includes (50), Stardew-Valley-access-automatic (52),
  tonysatria168 (54), GameMaker-Feature-Requests (55), apple_haptic_creator (56),
  WXHTMLWidgets (57), agk-ui (58), agk-utils (59), agk-input (60) — Tony
  confirmed 2026-12-19 these ten are also deleted-upstream forks, not his.

All 64 repos are now classified; none are unclassified.

Visibility cleanup (2026-12-19): all deleted-upstream forks that were still
public were set PRIVATE (17 repos: eternalrecorder, infinite_battle, BeSTspeak,
Test, ngt-includes, blackjack-NGT, Stardew-Valley-access-automatic,
GameMaker-Feature-Requests, apple_haptic_creator, WXHTMLWidgets, agk-ui,
agk-utils, agk-input, OldSideScrollerEngine, MarchMassacre, DragonPong,
BlackSquare). After this, 34 public / 30 private. Still public and pending
Tony's decision: the ports, the two Adel Spence mirrors (rbstudios, guessnum_js),
and his own off-site apps/utilities. Must stay public or the live site breaks:
tsatria03.github.io and the repos behind every listed project.

Then (also 2026-12-19) Tony set 10 more private: the two mirrors (rbstudios,
guessnum_js) and 8 off-site utilities (HeartbeatSimulator, InstrumentSimulator,
DiceRoler, WeaponSimulator, TileSimulator, EasyCcalculator, DtmfTonesPlayer,
ToneGenerator). Now 24 public / 40 private. Of his own off-site work, still
public: batteryUtils (undecided) and YoutubeDownloader (to be added to the site
later, see note below). The 7
public ports must STAY public (Tony, 2026-12-19): players download and play
them from their GitHub releases, so privatizing would break that even though the
games are not Tony's. Those ports are RhythmRage-NVGT, SixthSenseReborn,
Mindsight-Windows, Heathcote-Windows, CodenameCygnus-Windows, SixthSenseOriginal,
InsideTheCave-Windows. MusicPlayer was kept public and put on the site.
batteryUtils is now decided (2026-12-19): it does NOT qualify for the site
because an NVDA add-on is neither an app nor a game; it stays public and
off-site. ClassicSimon moved onto the site 2026-12-19, and YoutubeDownloader is
planned for the site later (see note below). No own off-site repos remain
undecided.

YoutubeDownloader (41): Tony plans to add it to the site later, but first wants
to finish its 1.1 changelog and cut a new release; he will do that himself (his
convention is 10 entries per minor version, 2 done as of 2026-12-19, 8 to go).
This session reworked that repo: ffmpeg kept external in lib/ (not bundled), a
windowed onedir PyInstaller build (ytdl.spec), and a yt-dlp fix, it now needs a
JavaScript runtime (Node.js or Deno) plus the EJS remote component to fetch from
YouTube. That work is committed and pushed to tsatria03/YoutubeDownloader.

See [[feedback_site_project_criteria]] for the rule on what qualifies, and
[[project_git_tools]].
