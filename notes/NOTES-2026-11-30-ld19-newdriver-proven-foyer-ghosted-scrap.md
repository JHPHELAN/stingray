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
the dock plus some twisting back/forth, which CONFIRMED a localization lock — the dock origin was
confirmed. The subsequent DRIVE then FAILED TO CONTRIBUTE to the map — it only messed it up
(offset duplicated walls + a disconnected island). So this is NOT the drove-before-locking
failure: the lock was confirmed and the drive STILL ghosted. Root cause UNKNOWN (transcript lost).

Hypotheses to test NEXT TIME (not conclusions):
  a) No closures ALONG the drive — lock at the dock only pins the start; if the drive picks up
     zero closures en route (new space, one-way), it floats on odometry alone. Watch
     `ros2 topic echo /rtabmap/info --field loop_closure_id` DURING the drive, not just at the dock.
  b) Scans degraded IN MOTION — the new LD19 driver stood up fine for static/twisting scans, but
     scan timestamping/deskew under translation is exactly where a lidar driver smears. Compare a
     slow straight hallway pass vs standing scans in the new map before trusting a long drive.
  c) Odometry lied during the drive (standing right-wheel warning in context.txt).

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
