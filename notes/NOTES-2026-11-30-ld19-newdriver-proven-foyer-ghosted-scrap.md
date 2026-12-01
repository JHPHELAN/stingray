# 2026-11-30 — Sergei's new LD19 driver PROVEN; foyer continue-run GHOSTED -> SCRAP it, restore 11-15 keeper

CAVEAT: the working session's transcript was LOST to an unintended window close partway through,
so this note is reconstructed after the fact from the user's recap + the artifacts on disk.
(Process fix adopted below so this doesn't bite again.)

## Finding 1 — Sergei's updated LD19 lidar driver WORKS (keeper decision)
Proven working this session. Decision: the old LD19 driver code can be dumped into Obsolete
(pending action — do the actual move/archive next session and note where it landed).

## Finding 2 — foyer continue-run with the new driver GHOSTED -> SCRAP
The foyer was scanned with the NEW driver and the map "didn't take": the exported grid shows
ragged walls with OFFSET DUPLICATION (parallel wall copies ~0.3–0.7 m apart) and long un-reconciled
free-space streaks; the candidate export also has a wholly DISCONNECTED island fragment.
Artifacts (Windows, maps/): foyer-candidate-20261130.png (20:55), foyer-v2-20261130.png (21:31).

What actually happened (CORRECTED record, from the user): the run began with STANDING scans at
the dock plus some twisting back/forth, and that was interpreted IN-SESSION as the run having
closed its loop. The subsequent DRIVE contributed NOTHING to the map — it only messed it up
(offset duplicated walls + a disconnected island). LESSON: standing at the dock and twisting in
place is NOT a closed loop and is NOT sufficient evidence the session has fused — a loop means
DRIVING out through known space and back. The ghosting signature is the same floating/offset one
seen 2026-11-15, but the root cause of why the drive landed offset was NOT nailed down (transcript
lost); do not assume driver fault, and do not assume the dock-twist "lock" was real.

DECISION (user): SCRAP this map/session. No offline rescue attempt — nothing to fix offline when
the defect is missing closures.

## Next session — start over from the LAST GOOD MAP
- Last good map = the 2026-11-15 keeper: ~/rtabmap-final-20261115-174307.db (1.13 GB, hallway
  cross-braced, integrity ok). It SUPERSEDES everything after it.
- Before the next continue-run: restore the keeper over the live db on the Pi
  (stop rtabmap; cp ~/rtabmap-final-20261115-174307.db ~/.ros/rtabmap.db) — the live db is
  presumed polluted by the scrapped 11-30 foyer session.
- Then redo the foyer per the proven recipe: start AT THE DOCK, WAIT for nonzero
  `ros2 topic echo /rtabmap/info --field loop_closure_id` BEFORE moving, drive the foyer as a
  CLOSED LOOP (out and back), slow and wall-hugging.

## Process fix (user directive) — commit notes MORE FREQUENTLY, mid-session
We got caught out: the window closed with nothing written down. From now on, write/commit the
session note INCREMENTALLY as findings land (local commits are fine as crash guards; push at
session end), instead of one big write-up at the end.

## Standing context
- No urgent navigation needs; current goal is IMPROVING the house map using RTAB-Map.

## Commits this session
- stingray main: this note + context.txt (LD19 new-driver keeper decision + live-db-polluted /
  restore-keeper-first warning). No robot-code changes. Pushed per user ("Recap, Remember, Push").
