# NOTES 2026-12-05 — wr_event_bag installed + smoke-tested; camera_stills Jazzy bug fixed; foyer redo pending

Machine: AI session on the Stingray Pi (Claude). Robot stack DOWN all morning so far —
this was tooling setup before the planned foyer redo. Incremental crash-guard note per the
2026-11-30 process fix; will be extended as the session continues.

## SESSION ROUTINES — do these EVERY session (carry this block forward)
### OPEN — "Read, Recall, Pull"
1. READ: .github/copilot-instructions.md AND context.txt (both canonical in THIS repo root).
2. RECALL: read the NEWEST notes/NOTES-YYYY-MM-DD-*.md BY DATE, state back where we left off,
   wait for the user to confirm. Skills are Pi-local (/home/ubuntu/.copilot/skills).
3. PULL: git pull --ff-only on the repo(s) you'll touch (stingray main; articubot_one exploration).
   NO cross-machine AI memory — orientation travels ONLY through committed files + Pi skills.
### DURING — commit the day's note INCREMENTALLY as findings land (local commits as crash
   guards; push at shutdown). Adopted 2026-11-30 after a lost-transcript session.
### CLOSE — "Recap, Remember, Push"
1. RECAP what changed and what was learned.
2. REMEMBER: write/finish the day's notes/NOTES-*.md AND update context.txt (STABLE facts only).
3. PUSH (notes/context -> JHPHELAN/stingray main; robot code -> JHPHELAN/articubot_one exploration).

## Startup state
- Pulled stingray main 8199d81 -> 6f4e483 (brought in the 11-30 note + context.txt updates).
- articubot_one exploration: up to date with origin but AHEAD 1 unpushed local commit
  4965735 "stingray: switch LD19 lidar to slgrobotics/ldlidar_sl_ros2 driver". Push pending.
- Live ~/.ros/rtabmap.db still presumed POLLUTED by the scrapped 11-30 foyer run; keeper
  restore (cp ~/rtabmap-final-20261115-174307.db ~/.ros/rtabmap.db) NOT done yet.

## New this morning — Mike Wimble's wr_event_bag adopted for RTAB-Map debugging
Goal: get experience with Mike's event-bag recorder and capture evidence for the three open
foyer-ghost hypotheses (a: closures silent during the drive, b: new-LD19 scan quality in
motion, c: lying odometry) without recording 9+ GB/h of camera data.

1. CLONED https://github.com/wimblerobotics/wr_event_bag into
   /home/ubuntu/robot_ws/src/wr_event_bag and built it (colcon --packages-select; the rosdep
   "Cannot locate rosdep definition for [ament_python]" complaint is harmless).
   Design: a MAIN bag records small topics continuously; a memory RING (rosbag2
   --snapshot-mode) holds the heavy camera topics and writes ~15 s to disk (10 before / 5
   after) only when an event fires (topic /event_bag/trigger, service /event_bag/save, or
   /diagnostics edges). camera_stills republishes 1 frame/10 s to /stills/... for the main bag.

2. BUG FOUND + FIXED in Mike's camera_stills (crashed at startup on Jazzy):
   /home/ubuntu/robot_ws/src/wr_event_bag/wr_event_bag/camera_stills.py line ~50 declared
   the 'topics' parameter with default [] + a STRING_ARRAY descriptor. rclpy IGNORES the
   descriptor type and infers the type from the default value; an empty list infers as
   BYTE_ARRAY, so supplying a real string list from launch throws
   InvalidParameterTypeException and the node dies. FIX: declare with
   Parameter.Type.STRING_ARRAY instead of a default value (and import rclpy.parameter);
   .value is then None when unset, handled by the existing `or []`.
   STATUS: fix is LOCAL-ONLY in the clone (uncommitted). TODO: fork + PR upstream to
   wimblerobotics/wr_event_bag (same flow as roboclaw_driver PR #4) after a real-data run.

3. NEW LAUNCH FILE (articubot_one, committed this session):
   /home/ubuntu/robot_ws/src/articubot_one/robots/stingray/launch/stingray_bags.launch.py
   One command starts both recordings with a shared timestamp under /home/ubuntu/bag_files:
     MAIN bag  main_<stamp>: /tf /tf_static /scan /imu /diff_cont/odom /odometry/local
       /diff_cont/cmd_vel /rtabmap/info /rosout /stills/oak_rgb_image_rect_compressed
       (small; tens of MB/h; /rtabmap/info makes closure silence provable after the fact)
     EVENT ring events_<stamp>: /oak/rgb/image_rect/compressed /oak/stereo/image_raw
       /oak/rgb/camera_info /tf /tf_static (tf repeated so event bags stand alone; raw depth
       kept because the OAK publishes no compressedDepth)
   Run:    ros2 launch articubot_one stingray_bags.launch.py   (alongside the robot stack)
   Save:   ros2 service call /event_bag/save std_srvs/srv/Trigger   (when something looks wrong)

4. SMOKE TEST PASSED (stack down, machinery only): all 4 processes up (main recorder, ring
   recorder, event_snapshot, fixed camera_stills), manual save -> "snapshot in 5.0 s" ->
   event bag + events.jsonl {"ok": true} appeared, clean SIGINT shutdown, no leftovers.
   Smoke-test bag folders deleted; /home/ubuntu/bag_files is empty and ready.

## MID-SESSION FINDINGS (added as they landed, per the 11-30 process fix)

### Finding A — new LD19 driver silently DROPS whole revolutions on beam-count drift (FIXED locally)
On launch, Sergei's ldlidar_sl_ros2 "constant beam count" feature averages points/rev over the
first 20 revolutions (~2 s, locked 501 here, never re-measured), then DROPS any revolution whose
raw count differs by >=5 (only a WARN "LIDAR beam count: N (it should be around average M)").
Today the motor settled at 506 raw points/rev = |506-501| = 5 = EVERY revolution dropped =
/scan publisher existed but published NOTHING (total starvation, rtabmap would starve too).
FIX (local, uncommitted): /home/ubuntu/robot_ws/src/ldlidar_sl_ros2/src/demo.cpp line 207
tolerance widened `< 5` -> `< 30` (~6%; still rejects genuinely corrupt revs; accepted revs are
resized to exactly 501 anyway, worst case trims a few-degree sliver). After fix: /scan 9.9 Hz,
std dev 1.3 ms. TODO: report upstream to Sergei (slgrobotics/ldlidar_sl_ros2) + suggest periodic
re-measure of the average. NOTE: scan starvation in motion = still a live suspect for 11-30 (b).

### Finding B — AI-shell DDS gotcha + the fix (SSH to self)
The AI session's command shells could NOT see live topics even with RMW_IMPLEMENTATION +
CYCLONEDDS_URI set (daemon-backed `ros2 topic info`/`node list` work; live `hz/echo` hear
nothing; cause in the harness process tree, not DDS config). WORKAROUND THAT WORKS: run live-
topic commands via `ssh ubuntu@192.168.68.66 '...'` (Pi to itself; key already authorized; the
9-line ~/.bashrc has no interactive guard so remote commands get the full ROS+Cyclone env).
Verified: /scan 9.895 Hz via ssh.

### Finding C — THE BIG ONE: RGBD/OptimizeMaxError veto storm = closures detected but ALL rejected
Continue-run (keeper restored first; T1 healthy; robot at dock): rtabmap DETECTED cross-session
closures every ~1 s (new nodes 43xx onto old dock-area nodes 805/918/1061/1662/2074 — recognition
fine) but REJECTED every one: trial graph optimization strains OLD edge 1323->1326 (the 11-15
"spur outside the house", a plain neighbor/odom link with claimed stddev 0.001 m = 1 mm!) by a
CONSTANT 4.277 m = error ratio 17.5 vs RGBD/OptimizeMaxError default 3.0. Constant ratio across
different closures = pre-existing stress in the old graph exposed by any fresh optimization,
normalized by one pathologically overconfident edge. NO closure can ever pass; the rejection is
only a WARN in a scrolling console (easy to miss).
=> RETROACTIVE 11-30 EXPLANATION (new hypothesis d, now leading): same veto likely ran the whole
foyer drive — closures detected, none ACCEPTED, new session floated on odom = offset duplicated
walls, while the operator "confirmed lock" visually. Matches "the drive failed to contribute".
MITIGATION chosen: relaunch with --RGBD/OptimizeMaxError 20.0 (just above the observed 17.5) for
this session; risk accepted because of the keeper + export-PNG inspect-before-keep workflow.
First rejection of the day was ratio 3.24 / 0.79 m on the same edge; it grew to a stable 17.5.
Raw rejection log preserved from the T2 console (T3 bags were NOT yet running at the time).

### Finding D — bag launch topic correction + UNRESOLVED second-attempt state (pre-reboot)
- /imu does NOT exist in the full stack: the BNO085 publishes /imu/data (~50 Hz; bare /imu in
  context.txt preflight applies only to the isolated-driver test). Fixed stingray_bags.launch.py
  main-bag list /imu -> /imu/data, rebuilt. Verified rates: /scan 9.9 Hz, /diff_cont/odom 30 Hz,
  /imu/data 50 Hz, /odometry/local 20 Hz.
- Driver acquitted of the Rviz "askew scan": ToLaserscanMessagePublish bins each point by its
  OWN measured angle (no uniform-spread assumption), so revolution trimming cannot rotate scans.
- SECOND continue-attempt (keeper restored, T2 relaunched with --RGBD/OptimizeMaxError 20.0):
  NO rejection storm, "local map=1256" (connected), BUT loop_closure_id stayed 0 (27/27 zeros)
  AND no detections were even attempted (no WARNs at all) — opposite failure of the morning run
  (detections every ~1 s, all vetoed). Scan visibly NOT matching the map in Rviz at the dock.
  UNRESOLVED: was checking OAK stream rates when the robot battery died.
- Session interrupted by battery swap + Pi reboot at the dock. Restart from scratch; live db to
  be keeper-restored AGAIN (it holds the aborted session and a mid-write power cut).

## NEXT — the foyer redo (unchanged plan from the 11-30 note, now with recording)
0) Restore keeper over polluted live db:
   cp ~/rtabmap-final-20261115-174307.db ~/.ros/rtabmap.db   (expect ~1.13 GB)
1) T1: ros2 launch articubot_one stingray.hardware.launch.py
2) T2: rtabmap.launch.py with the continue-run args (see the 11-30 note, step 2).
3) NEW T3: ros2 launch articubot_one stingray_bags.launch.py
4) T4: ros2 topic echo /rtabmap/info --field loop_closure_id — wait NONZERO at the dock
   BEFORE moving, and watch it DURING the whole drive.
5) Drive the foyer slow, wall-hugging, CLOSED LOOP (out and back to the dock). Fire
   /event_bag/save the moment anything looks wrong. Consider one straight known-hallway
   pass first to check new-driver scan quality in motion (hypothesis b).
6) Finalize: Ctrl-C rtabmap, verify (sqlite3 integrity_check + rtabmap-info), snapshot a new
   keeper ONLY if good; else re-restore the 11-15 keeper.
## OUTCOME (post-reboot third attempt) — NO FUSION IN MOTION; session SCRAPPED; full bag captured
Third attempt after battery swap/reboot: keeper restored, T1 verified healthy end to end
(scan 9.9 / odom 30 / imu 50 / EKF 20 / OAK rgb 5 / OAK depth 5 Hz), T2 with
--RGBD/OptimizeMaxError 20.0, T3 bags + T4 watch running, drive = study circuit + hall peek.
- AT THE DOCK (standing/twisting "honeybee dance"): closures DO fire — 2 rejections seen,
  at least one ACCEPTED (the skewed live scan SNAPPED onto the map walls and stayed).
- IN MOTION: ZERO closures the entire drive — global AND proximity (background logger on
  /rtabmap/info caught nothing; logger itself verified alive and correct). On 11-15 the SAME
  territory produced ~96 closures while driving with the OLD lidar driver.
- Occupancy grid came out RAGGED with phantom areas outside the building (grid is scan-built:
  Grid/FromDepth false). Not offset-ghosted — just low quality, unfused.
- VERDICT: hypothesis (b) PROMOTED TO PRIME SUSPECT — the new LD19 driver's scans degrade in
  motion (timestamping/deskew), killing scan proximity closures and dirtying the grid, with the
  OptimizeMaxError veto (d) as the compounding factor that also ran on 11-30. Camera unchanged
  since 11-15, so motion-degraded scans are the main delta. NOT yet proven — see offline plan.
- Session map SCRAPPED; live db keeper-restored (integrity ok, 1.13 GB).

## KEEPER EVIDENCE — /home/ubuntu/bag_files/main_20261205-113701 (118 MB, 14.5 min)
Complete record of the failed drive: /scan 8607 msgs (9.9 Hz, no starvation), /imu/data 43k,
/diff_cont/odom 26k, /odometry/local 17k, /diff_cont/cmd_vel, /tf(+static), /rtabmap/info 784
(the zero-closure evidence), /rosout 1025 (incl. the 2 dock rejections), 86 camera stills
(1/10 s — motion-blur check). events_20261205-113701 is EMPTY — nobody fired /event_bag/save
(ritual fix: ALWAYS fire a save before stopping; it costs ~nothing). closure_watch.log (empty
= the finding) kept alongside.

## >>> NEXT SESSION <<< — offline driver trial, NO robot needed at first
1. Replay the main bag and judge scan quality in motion: play /scan + /tf + odom into rviz
   (or plot scan point clouds in odom frame during straight segments) — smeared/rotated walls
   while translating = driver deskew/timestamp bug CONFIRMED. Compare standing vs moving spans.
2. Check the 86 stills for motion blur (rules the camera in/out of the no-visual-closures part).
3. Read the 2 rejection WARNs out of /rosout in the bag (what type were they?).
4. If driver convicted: diff Sergei's new driver's scan timestamping vs the old driver; fix or
   revert to old driver (code still present? it was to be moved to Obsolete — NOT yet moved),
   then re-drive the study test with the SAME instrumentation to confirm closures return.
5. ALSO pending decisions: the OptimizeMaxError question for this db (edge 1323->1326 claims
   stddev 0.001 and blocks everything at default 3.0 — consider sqlite surgery to inflate that
   edge's covariance, or keep 20.0); upstream the camera_stills fix to Mike (fork+PR, like
   roboclaw PR #4); report the LD19 beam-drop + (if confirmed) deskew findings to Sergei.
6. Uncommitted local fixes to carry: ldlidar_sl_ros2 demo.cpp tolerance 5->30 (in Sergei's
   repo clone); wr_event_bag camera_stills.py STRING_ARRAY declare (in Mike's repo clone).

## AFTERNOON (Opus 5.5) — ROOT CAUSE FOUND AND FIXED: EKF lateral variance blowup
CORRECTION of Finding C: edge 1323->1326 is NOT overconfident (the "stddev=0.001" in the WARN
is its z/roll/pitch 1e6 clamp). Decoded from the keeper db Link table: x_info 16.7 (0.24 m),
y_info 4.39e-08 (~5 km = UNCONSTRAINED sideways), yaw 2.1e3. The veto ratio 17.5 = 4.277 m /
0.2445 m (x stddev) exactly. The optimizer parks residual error by sliding such links sideways
for free (= the spur outside the house), and the max-error check then vetoes every closure.
SYSTEMIC: 92 of 2500 neighbor links in the keeper have the same signature (x_info ~15-22,
y_info 1e-8..1e-10), across ALL sessions, y_info shrinking monotonically within each session.
ROOT CAUSE, proven from the bag (/odometry/local over 14 min): EKF twist var vy 1.0e9 -> 2.7e9
and climbing (pose var y ~1e15). RTAB-Map takes neighbor-link info from the odom TWIST
covariance (x_info ~22 = 1/vx_var 0.044; y_info ~1e-9 = 1/vy_var 1e9) whenever
NeighborLinkRefining's scan match fails -> degenerate links. Why vy blew up: ekf_odom_params.yaml
odom0_config did not fuse vy (process noise 1.0 accumulates forever), AND roboclaw_driver never
set twist.covariance[7] (vy) so it published 0 = "perfectly certain".
FIX (2 edits, rebuilt):
  1. /home/ubuntu/robot_ws/src/articubot_one/robots/stingray/config/ekf_odom_params.yaml line 101
     odom0_config velocity row `true, false, false,` -> `true,  true, false,` (fuse vy=0).
  2. /home/ubuntu/robot_ws/src/roboclaw_driver/src/roboclaw_driver_node.cpp after line 492: added
     `odom_msg.twist.covariance[7] = velocity_cov;   // vy` (same 0.1 as vx). LOCAL, uncommitted,
     Mike's repo — send to Mike (alongside PR #4).
VERIFIED (standstill, 2 min): twist var vy = vx = 0.0458, FLAT (was 1e9 climbing). Pose x/y var
~1.0-1.5 slow growth (normal, no absolute position input); yaw var +0.05/s = its process noise
(absolute IMU yaw deliberately not fused) — neither affects RTAB-Map links.
DECISION (user): fix the core, then START A FRESH MAP FROM ZERO (keeper had 92 degenerate links
baked in). Keeper /home/ubuntu/rtabmap-final-20261115-174307.db kept untouched as fallback.
REMAINING before the fresh map: LD19-in-motion check from the bag (hypothesis b).

### Bag verdict on hypothesis (b) + turning fix
Bag /rtabmap/info NeighborLinkRefining stats binned by motion (from /diff_cont/odom, 1 s window):
  standing 19 tries/15 accepted; STRAIGHT 105/99 (94%), 110 proximity closures added;
  TURNING (mean 0.45 rad/s) 32/15 (47%), 12 proximity.
=> new LD19 driver is FINE in straight motion; scan matching fails ~half the time while TURNING.
Both the OLD (ldlidar_ros2 demo.cpp:221) and NEW (ldlidar_sl_ros2 demo.cpp:322) drivers stamp
each scan with node->now() at PUBLISH (end of the 0.1 s revolution, not its start) — so the
timestamp lag is NOT a regression; turn-speed smear + late stamp ~ rate x 0.1 s (2.6 deg at
0.45 rad/s). CORRECTION: "zero closures in motion" was WRONG — ~150 proximity closures were added
during the drive; what was truly zero was GLOBAL closures to the old map. The closure_watch.log
watcher (proximity_detection_id) did not capture them — don't trust that field/approach.
FIX = turn slowly when mapping: joystick (config/joystick.yaml, runs on LinuxBox) scale_angular
yaw 0.5 -> 0.2 rad/s (full stick = slow turn), scale_angular_turbo yaw 1.0 (default) -> 1.5 (RB).
Pushed (articubot_one f0f55da), pulled + rebuilt on LinuxBox (was 8 commits behind; its local
config/main.rviz edit + .bak files left untouched). VERIFIED full-stick turn: commanded 0.200,
wheels ~0.203, gyro ~0.206 rad/s (90 deg ~ 8 s); wheel odom agrees with gyro within ~2% = odom
truthful in rotation. Mapping turn technique: slow (<=0.2 rad/s); if incremental, pause ~2 s.
NEXT: fresh map from zero with default RGBD/OptimizeMaxError (3.0) — the test that the root fix
holds.

### FRESH MAP FROM ZERO — SUCCESS, NEW KEEPER
T1 with EKF fix + slow joystick; T2 delete_db_on_start:=true, DEFAULT OptimizeMaxError (no
--RGBD/OptimizeMaxError 20 workaround); T3 bags (main_ + events_ under /home/ubuntu/bag_files,
event bookmark fired at the dock before stopping). Drive: full slow circle at the dock, around the
desk, back toward the dock, into the hall along the left French door, across to the right door,
back to the dock. T2 and T3 both shut down cleanly (no SIGTERM escalation on the 203 MB db).
DB check: integrity ok; 0 of 199 neighbor links degenerate (keeper had 92); median x and y info
7.28e3 (~1.2 cm, scan-refined); weakest y_info 10.1 (~0.3 m, a bounded EKF fallback); 30 global +
14 local-space closures accepted at the default threshold; no veto storm.
Map (5.5 x 5.7 m): crisp single walls, no ghosting, desk visible, hallway peek = fan of free
space. User: "pretty clean and like my Rviz2 map and like the actual Study. Keep it."
NEW KEEPER = /home/ubuntu/rtabmap-final-20261205-1358.db (+ .png, _4x.png, .pgm, .yaml).
Supersedes the 11-15 keeper (archive only). Live ~/.ros/rtabmap.db = this map.

## >>> NEXT SESSION <<<
1. EXPAND the new keeper with continue-runs (delete_db_on_start:=false, default OptimizeMaxError):
   hallway out-and-back to the far end (close the loop at the dock), then the foyer as a closed
   loop. Slow turns (full stick = 0.2 rad/s); if turning in steps, pause ~2 s after each.
   After each run, count closures from the db (Link types 1/2), export a PNG, keep or restore.
2. Upstream / housekeeping — DONE 2026-12-05 (see notes/UPSTREAM-2026-12-05-drafts.md):
   - roboclaw_driver vy covariance -> PR https://github.com/wimblerobotics/roboclaw_driver/pull/5
   - wr_event_bag camera_stills -> https://github.com/wimblerobotics/wr_event_bag/issues/1
   - ldlidar_sl_ros2 beam-count + timestamp -> https://github.com/slgrobotics/ldlidar_sl_ros2/issues/3
   - Old ldlidar_ros2 driver moved to articubot_one robots/stingray/OBSOLETE (gitignored,
     COLCON_IGNORE, build/install leftovers deleted); context.txt preflight/recovery fixed.
   Local fixes stay on the Pi (uncommitted in those clones) until upstream merges or answers;
   watch the three links for replies.
3. Optional: scan timestamp at revolution start in the driver (both drivers stamp at the end);
   would further improve turning scan matches.

## Commits this session (stingray main)
Incremental crash-guard commits throughout (new ritual, first full use — it already paid off
across a VSCode-crash + battery-swap reboot mid-session). Robot code: stingray_bags.launch.py
committed on articubot_one exploration (+ /imu/data fix); LD19 driver-switch commit 4965735
still pending push from a prior session.
