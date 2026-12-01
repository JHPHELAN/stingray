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

## NEXT SESSION START (self-contained)
0) Pi — confirm nothing stale, then restore the last good keeper over the polluted live db:
   pgrep -af 'roboclaw_driver_node|ldlidar_ros2_node|bno08x_driver|ekf_node|stingray.launch.py|component_container_mt|rtabmap' || true
   cp ~/rtabmap-final-20261115-174307.db ~/.ros/rtabmap.db
   ls -l ~/.ros/rtabmap.db     # expect ~1.13 GB
1) T1 (Pi): ros2 launch articubot_one stingray.hardware.launch.py   (uses Sergei's NEW LD19 driver)
2) T2 (Pi): ros2 launch articubot_one rtabmap.launch.py \
     rgb_topic:=/oak/rgb/image_rect depth_topic:=/oak/stereo/image_raw \
     camera_info_topic:=/oak/rgb/camera_info odom_topic:=/odometry/local \
     frame_id:=base_link approx_sync:=true qos:=2 localization:=false \
     delete_db_on_start:=false publish_tf_map:=true subscribe_scan:=true scan_topic:=/scan \
     rtabmap_args:="--RGBD/NeighborLinkRefining true --RGBD/ProximityBySpace true \
     --Reg/Strategy 0 --Grid/FromDepth false --Grid/3D false --Grid/RayTracing true \
     --Optimizer/Strategy 1"
3) T3 (Pi): ros2 topic echo /rtabmap/info --field loop_closure_id
   Wait at the dock for NONZERO. Then keep this terminal visible and watch it DURING the whole
   drive — if closures go silent for a long stretch while moving, that is hypothesis (a) playing out.
4) Drive the foyer SLOW, wall-hugging, as a CLOSED LOOP (out AND back to the dock). Before
   committing to the foyer, consider one slow straight known-hallway pass to check hypothesis (b)
   (new driver scan quality in motion).
5) Finalize: Ctrl-C rtabmap (ignore the SIGTERM escalation on a big db), verify
   (sqlite3 integrity_check + rtabmap-info), then snapshot ~/.ros/rtabmap.db to a new
   ~/rtabmap-final-YYYYMMDD-HHMMSS.db keeper ONLY if it looks good; otherwise re-restore the
   11-15 keeper.
Also pending: move the old LD19 driver code into Obsolete and note where it landed.

## Standing context
- No urgent navigation needs; current goal is IMPROVING the house map using RTAB-Map.

## Commits this session
- stingray main: this note + context.txt (LD19 new-driver keeper decision + live-db-polluted /
  restore-keeper-first warning). No robot-code changes. Pushed per user ("Recap, Remember, Push").
