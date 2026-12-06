# NOTES 2026-12-06 — first continue-run on the 12-05 keeper (expand: hallway, then foyer)

Machine: AI session on the Stingray Pi (Claude). Incremental crash-guard note; extended as the
session continues.

## SESSION ROUTINES — do these EVERY session (carry this block forward)
### OPEN — "Read, Recall, Pull"
1. READ: .github/copilot-instructions.md AND context.txt (both canonical in THIS repo root).
   On the Pi: PULL FIRST, then read (notes are usually pushed from HankRearden, so the Pi copy
   is stale until pulled). Pi path of this repo: /home/ubuntu/stingray.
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
- stingray main aeb8ac2 and articubot_one exploration: both up to date with origin, clean.
  The old unpushed LD19 commit 4965735 is now on origin.
- Live ~/.ros/rtabmap.db is byte-identical (cmp) to keeper
  /home/ubuntu/rtabmap-final-20261205-1358.db (203 MB) = clean undo available.

## Continue-run 1 (hallway out-and-back planned)
T1: stingray.hardware.launch.py. T2 (09:21):
  ros2 launch articubot_one rtabmap.launch.py rgb_topic:=/oak/rgb/image_rect
  depth_topic:=/oak/stereo/image_raw camera_info_topic:=/oak/rgb/camera_info
  odom_topic:=/odometry/local frame_id:=base_link approx_sync:=true qos:=2 localization:=false
  delete_db_on_start:=false publish_tf_map:=true subscribe_scan:=true scan_topic:=/scan
  rtabmap_args:="--RGBD/NeighborLinkRefining true --RGBD/ProximityBySpace true --Reg/Strategy 0
  --Grid/FromDepth false --Grid/3D false --Grid/RayTracing true --Optimizer/Strategy 1"
  (DEFAULT RGBD/OptimizeMaxError 3.0 — no veto workaround.)
Startup at the dock, standing:
- Benign WARNs: parameter migration Grid/FromDepth -> Grid/Sensor and Optimizer/Slam2D ->
  Reg/Force3DoF; one startup TF/IMU interpolation WARN.
- New session starts at node 791 (old map WM=201). "local map=1" = new session NOT yet joined to
  the old map. LIVE LOCK SIGNAL right in the T2 console: local map jumps from 1 to ~200.
- Closures DETECTED every ~1 s onto old nodes 365, 366 and 1 (node 1 = the 12-05 dock start), but
  rejected "Not enough inliers N/20" (visual registration, Vis/MinInliers 20; best 19/20).
  This is NOT the 12-05 OptimizeMaxError veto storm — recognition works, match strength is short.
  Possible factor: morning light at 09:21 vs the map's ~13:00 afternoon light.
- T3 bags started (stingray_bags.launch.py).
- LOCKED at the dock, standing still (~09:24, by node ~925): T2 settled to "local map=202,
  WM=202" (was local map=1) = the new session is joined to the old map. WM stays 202 while
  standing because RTAB-Map adds no new nodes until the robot moves.
- Rviz (LinuxBox): live lidar scan congruent with the map walls = lock confirmed visually too.
- DROVE dock -> hallway far end -> back to dock (slow, wall-side). Live /rtabmap/info at the
  dock afterwards (read via ssh-to-self probe /tmp/claude-probe/rtab_stats.py):
  Local_graph_size 399 >= Working_memory_size 389 = whole session still CONNECTED (no split);
  WM 202 -> 389 (~187 new nodes); Distance_travelled 21.8 m; MapToBase x -0.0006 m, y 0.027 m,
  yaw 1.04 deg = map vs odom agree within ~3 cm / 1 deg after the loop; NeighborLinkRefining
  variance 9.3e-7 (scan refinement working). Closure counts to come from the db after finalize.
  Probe gotcha: run it WITHOUT python3 -I (-I ignores PYTHONPATH, so rclpy isn't found).
- Event bag save fired at the dock before stopping.
- User's Rviz read: "still pretty good", BUT the far hall/foyer wall is THICKER on the right than
  on the left (out vs back passes slightly misaligned = small angle), and the left side of the
  map is bent down from orthogonal and/or the whole map is twisted a bit CCW.
- FINALIZED: Ctrl-C T2 -> "Saving database...done! (587 MB)", finished cleanly (no SIGTERM
  escalation). sqlite3 integrity_check = ok.
- Link counts (halved; old = nodes <791, new = today's 791+):
  CROSS today<->old: 33 global (type 1) + 13 proximity (type 2) = well fused to the 12-05 map.
  WITHIN today: 0 global + 4 proximity = return pass barely tied to the outbound pass.
- Where (script /tmp/claude-probe/db_closures.py, odom poses, distance from dock):
  0-1 m: CROSS1 19, CROSS2 10, new2 1 | 1-2 m: CROSS1 14, CROSS2 3, new2 1 | 2-3 m: new2 2 only.
  Today's farthest node 2.89 m from dock (yesterday's 2.20 m) though 21.8 m driven.
  [First read as a "hinge" in the hallway -- WRONG, corrected below.]
- CORRECTION (bag cross-check, after T3 Ctrl-C closed main_20261206-092557 cleanly):
  /odometry/local path 10.9 m, farthest 2.89 m (x -1.63, y 2.38) at +431 s; RTAB-Map refined
  links sum 11.2 m. Two independent sensors agree => the robot drove dock -> STUDY DOORWAY
  (~3 m) -> dock, NOT down the hall (geometry per user: dock->doorway ~3 m, doorway->1/3 foyer
  ~3 m, then ~6 m to the front door). Odometry truthful (no slip). RTAB-Map linked nodes in
  every 30 s window of the drive (+210..+580 s) = no node dropout. Memory/Distance_travelled
  21.8 m does NOT match either measurement (unexplained; don't trust that stat).
  => Everything past the doorway in the map is LONG-RANGE lidar seen only from the doorway at
  shallow angles = the thick far wall and the bent/twisted left side. Not a hinge; the hall and
  foyer simply haven't been driven yet.
- CORRECTION 2 (camera stills prove it): the "doorway only" read above is WRONG. The 40 stills
  from the drive window (+209..+599 s, extracted to /tmp/claude-probe/stills/contact.jpg) show
  the robot DID drive dock -> French door (+239) -> foyer piano/vase/rug (+259..+309) -> right up
  to the dark wooden FRONT DOOR (+339..+369) -> turn along wall -> back past piano/rug -> study
  storage bins (+529..+569) -> dock (+579). The user was right.
  The bag shows the only driving was +210..+590 s (09:29:27-09:35:47); zero cmd_vel / wheel /
  gyro activity after that.
  Raw wheel odom /diff_cont/odom 10.92 m path, front door 2.59 m from dock; EKF /odometry/local
  10.93 m, 2.81 m => EKF and the 12-05 vy edit are NOT the problem; wheels, EKF and lidar-refined
  links (11.2 m) all agree. Open question: is the house smaller than the user's estimate
  (dock->doorway 3 m, ->1/3 foyer 3 m, ->front door 6 m), or are wheels+lidar under-reporting?
  Stills at the dock show the French door ~1 m away and odom reads 1.0 m passing it.
  PENDING: tape-measure dock -> French door threshold (odom says ~1 m).
  If ~1 m: the map is to scale; today's PNG top-left rectangle + top room = foyer/front door.
- PNG: /home/ubuntu/rtabmap-20261206-doorway.pgm/.yaml/_4x.png (139x146 cells = 7.0 x 7.3 m;
  the 12-05 keeper was 5.5 x 5.7 m). Name says "doorway" from the wrong read; rename if kept.
- RESOLVED: tape measure dock center -> French door threshold = 120 cm (4 ft); odom read ~1.0 m
  passing it (stills only every 10 s, so within timing slop). => Wheels/EKF/lidar are to SCALE;
  the house distances are shorter than the 3+3+6 m estimate. The foyer + front door ARE in
  today's map (top-left rectangle + top room). User: the PNG "looks just like the Rviz2 picture".
  So the original closure-location read stands after all: the foyer (out past ~2 m) has CROSS
  closures only near the study (0-2 m) and just 2-4 in-session proximity closures tying the
  outbound and return foyer passes = a HINGE -> thick front-door wall + bend/CCW twist.
  Remedy per 11-15 (proven): a corrective close-a-loop drive through the foyer.
- CHECKPOINT KEEPER saved: /home/ubuntu/rtabmap-final-20261206-0947.db (616 MB, cmp-identical to
  the live db; study + foyer to the front door, with the foyer hinge). Undo point for the
  corrective run. The 12-05 keeper /home/ubuntu/rtabmap-final-20261205-1358.db stays untouched.

## Continue-run 2 — corrective foyer drive
- VSCode lost its connection to the Pi; all terminals died. pgrep showed NO leftover stack processes;
  the live db was untouched (last written 09:53:50, before the checkpoint copy). Relaunched T1
  (clean, "oak driver ready"); rates via ssh: scan 9.9, diff_cont/odom 30, imu/data 50,
  odometry/local 20, OAK rgb 4.7, OAK depth 5.0 Hz.
- T2 same command as run 1 -> locked at the dock (local map=399 = WM=399). T3 bags. Rviz good.
- Drive (user): across the hall toward the piano, into the entry to the front bedrooms + bath
  (their doors closed on purpose to keep the map simple), toward the front door along the north
  wall, then left, left again toward the study and into the dock. Event save fired.
- User's Rviz read: map looks the same; the north wall next to the front door is thicker at its
  EAST end and sharp at the WEST (door) end; the whole map is skewed slightly CCW; the piano is now
  delineated. "Recognizable if not perfect."
- Finalize: "done! (827 MB)", finished cleanly, local map=605=WM. integrity ok.
  Sessions: 0 = 12-05 (1-790), 1 = run 1 (791-2543), 2 = run 2 (2544-3621).
  Closures (global/proximity): 2<->1 39/18, 2<->0 3/31, within 2 1/5. (1<->1 was only 0/4.)
  By distance from dock (run-2 node): 0-1 m 22/30 + 1/1 within; 1-2 m 13/13; 2-3 m (foyer by the
  front door) 7/6 + 0/4 within -- this band had ZERO cross closures after run 1. 3-5 m (bedroom/bath
  entry, NEW, 106 nodes, driven one way) = 0 closures = the new hinge.
  0 of 206 run-2 neighbor links degenerate (min y_info 3.39). Run 2 farthest 4.34 m from dock.
- PNG /home/ubuntu/rtabmap-20261206-foyer2_4x.png (+ .pgm/.yaml; 143x147 = 7.15 x 7.35 m): the
  study, French door and foyer are nearly unchanged from run 1 (the new closures CONFIRMED the
  foyer rather than moving it); the bedroom/bath entry is added on the right. Thick east end of
  the north foyer wall persists after a corrective pass => maybe not a hinge. HYPOTHESIS to test
  later: small lidar mount yaw error in the URDF (the same wall lands differently from different
  robot positions). Unproven.
- User: the PNG matches Rviz2. NEW KEEPER = /home/ubuntu/rtabmap-final-20261206-1100.db
  (867 MB, cmp-identical to the live db; image /home/ubuntu/rtabmap-20261206-foyer2_4x.png).
  Supersedes the 0947 checkpoint and the 12-05 keeper (both kept as archives).
  Live ~/.ros/rtabmap.db = this map, ready for continue-runs.

## Run 3 attempt (bedroom/bath entry loop) — ABORTED by a WiFi dongle drop; rtabmap HUNG
- T2 locked (local map=606=WM), T3 bags (main_/events_20261206-111651), Rviz OK. Before driving,
  VSCode lost the Pi AGAIN (2nd time today).
- ROOT CAUSE of the drop (kernel log, CORRECTED after reading the full log): NOT a roam. The
  rtw_8822bu dongle FIRMWARE stops transmitting FIRST ("timed out to flush queue 1" 11:18:30, then
  "failed to get tx report from firmware" every ~2 s); only AFTER the link is dead does it try
  another Deco (34:60:f9:5d:7b:c7, auth timed out). 11:19:24 rtw_8822bu driver deregistered +
  USB reset (something on the Pi unloads/reloads the driver -- identify what); 11:19:40
  re-associated to 34:60:f9:5d:7c:17, same IP 192.168.68.66, signal -47 dBm. ~70 s down.
  The ~10:30 (1st) VSCode drop had the SAME signature: tx-report failures 10:30:44-10:30:58,
  driver deregistered 10:31:01, failed auth to 34:60:f9:5d:7c:b3, USB reset 10:31:10,
  re-associated to 7c:17 at 10:31:25. It hit right as T2 was being relaunched, so T2 never
  started (nothing was running when checked). Two firmware TX hangs ~48 min apart, robot docked
  both times, strong signal => dongle/driver problem, not coverage or roaming.
- Effects: Cyclone DDS sends even Pi-LOCAL traffic via 192.168.68.66 (unicast peers), so T1 logged
  "ddsi_udp_conn_write to udp/192.168.68.66:7429 failed with retcode -1" during the outage.
  Afterwards the drivers recovered (scan 9.89 Hz on the Pi AND on LinuxBox; joystick -> indicators
  worked), but RTAB-Map was HUNG: no map/TF to Rviz (even a restarted Rviz sat "waiting"), the db
  never written after 11:19:07, and it IGNORED SIGINT for 180 s.
  The processes SURVIVED the VSCode disconnect (orphaned, terminals blank); after the 1st
  disconnect (~10:35) everything had died instead.
- Clean stop by signal (terminals gone): the bags launcher ignored SIGINT, so SIGINT went directly
  to the ros2 bag record children (bag closed, metadata.yaml written), then SIGTERM to the stuck
  launcher. rtabmap: SIGTERM worked (wrote db 11:41:56). T1 + indicators_node: SIGINT worked.
  Clean slate verified.
- Live db: junk session moved aside to ~/.ros/rtabmap-scrap-20261206-1141.db; keeper 1100 copied
  back to ~/.ros/rtabmap.db (cmp identical).
- LESSONS: (1) After any WiFi drop mid-run, assume rtabmap is hung: check the db mtime + Rviz map,
  and restart the stack rather than drive. (2) The rtw88 dongle firmware hangs on TX (~every
  48 min today); locking to one AP would NOT help. Options for later: find what reloads the
  driver; try the out-of-tree 88x2bu driver or a different dongle; make Pi-local DDS traffic
  not depend on the WiFi IP so rtabmap survives a drop.

## Run 3 (retry) — bedroom/bath entry loop — SUCCESS, NEW KEEPER
- Relaunched T1 ("Driver ready!", indicators restarted), T2 locked (local map=606=WM), T3 bags
  ("Topics discovery stopped" = all topics found; normal), Rviz good. No WiFi drop this run.
- Drive: dock -> across the open hall (no wall to follow there) -> into the bedroom/bath entry ->
  turned at the far end -> out the other side -> foyer -> dock. Event save fired.
- User's Rviz read: thick at the EAST end of the north foyer wall, otherwise reasonable.
- Finalize: "done! (1000 MB)", finished cleanly, local map=905=WM. integrity ok.
  Session 3 = nodes 3622-4352. Closures (global/proximity): 3<->0 24/29, 3<->1 36/27,
  3<->2 19/31, within 3 0/4 => 166 cross closures.
  By distance from dock: 0-1 m 14/36; 1-2 m 32/28; 2-3 m (foyer) 29/22 (+3 within) -- was 13
  after run 2; 3-4 m (inside the entry) 4/1 -- was 0; 4-5 m (far end by the closed doors,
  28 nodes) still 0 (a short dead end of closed doors gives little to recognize).
  0 of 299 neighbor links degenerate (min y_info 1.75).
- PNG /home/ubuntu/rtabmap-20261206-entry3_4x.png (+ .pgm/.yaml; 144x149 = 7.2 x 7.45 m); user:
  matches Rviz2. Entry more filled in and connected, BUT several walls are THICKER than after
  run 2 (north foyer wall, the top room, a smudge near the French door).
- KEY INSIGHT: 166 MORE closures did NOT sharpen the thick walls; each pass adds its own slightly
  offset copy. => the thick walls are SYSTEMATIC scan-placement error, not missing closures.
  Suspects: (a) lidar extrinsic error in the URDF (yaw or x/y offset of base_laser), (b) the
  known turning smear (scan stamped at the end of the revolution). More mapping won't fix it;
  test next session.
- User: "Keep the map, it's good enough." NEW KEEPER = /home/ubuntu/rtabmap-final-20261206-1213.db
  (1.05 GB, cmp-identical to the live db; actually saved by rtabmap at 12:05, the name is just a
  label). Supersedes 1100 (kept as an archive along with 0947 and the 12-05 keeper).
  Live ~/.ros/rtabmap.db = this map.

## Test B — is the lidar mount / odom / turning smear causing the thick walls? (NO)
- Setup: T1 only + T3 bags (main_20261206-121639; it "listens" forever for /rtabmap/info when T2
  is off -- normal). Rviz Fixed Frame odom, Map off, LaserScan Decay Time 30 s. Drove between the
  desk and bookshelves: a full slow spin, then forward runs with turnarounds (not reverse).
  User: walls stayed straight and single. Wheels checked solid. User tipped the WiFi dongle
  horizontal (wobble theory; but the 10:30 freeze happened while docked).
- 3RD WiFi firmware freeze at 12:22:32-12:22:50 (~20 s, same rtw_8822bu tx-report signature) =
  the brief joystick dropout while lining up; the bag shows a 20 s gap; the test came after it.
- Measured from the bag (/tmp/claude-probe/scan_consistency.py: every lidar point <3 m put in the
  odom frame via /tf + the URDF mount, nearest-neighbor distance to another set of scans):
  URDF base_link->base_laser: x 0.047, y 0, yaw -90 deg.
  SPIN (-381.6 deg, 32.8 s): wheels -379.0, IMU gyro -381.7, EKF -381.8 deg (within 0.7%);
  scans during the spin land a median 0.5 cm from the pre-spin walls (77% < 2 cm; the ~21% "far"
  points are the same while still after the spin = newly seen / self-occluded areas, not smear).
  STRAIGHT runs vs each other (same valley, opposite directions): run3 vs run1 85% matched,
  median 1.4 cm; run4 vs run1 86%, 0.2 cm; run2 vs run1 82%, 1.0 cm (90th pct 4-5 cm).
- VERDICT: at mapping speed the lidar extrinsic, wheel odom and IMU agree to ~1-2 cm / <1 deg =
  lidar noise. Lidar mount error and turning smear are RULED OUT as the cause of the thick walls.
- NEW LEADING HYPOTHESIS: RANGE. The thick walls (e.g. the north foyer wall) are mostly seen from
  FAR away; a 1 deg pose difference moves a wall seen from 6 m by ~10 cm, and every pass adds its
  own copy. Candidate fix: build the grid from near returns only (Grid/RangeMax ~4 m). Try it
  OFFLINE on the keeper next session (check first whether rtabmap-export / databaseViewer can
  regenerate local grids with new Grid params).

## Test C — offline: does a 4 m grid range sharpen the walls? (NO)
- rtabmap-export IGNORES grid parameter overrides for --map: it reuses the per-node local grids
  saved at mapping time. `rtabmap-export --map --Grid/RangeMax 4.0 ... keeper-1213.db` was
  pixel-identical (compare -metric AE = 0) to the normal export.
- rtabmap-reprocess DOES rebuild them (it replays the saved data through RTAB-Map with overrides):
  rtabmap-reprocess -g2 --Grid/RangeMax 4.0 /home/ubuntu/rtabmap-final-20261206-1213.db
  /home/ubuntu/rtabmap-reprocess-range4.db  -> 7 min 21 s on the Pi 5; 260 closures
  (Loop 161, Prox 99), all 4 sessions linked, graph 905; grid
  /home/ubuntu/rtabmap-reprocess-range4_map.pgm (+ _4x.png). NOTE: reprocess's -g2 image is
  flipped VERTICALLY vs rtabmap-export's and uses darker grays.
- Side by side (/home/ubuntu/rtabmap-20261206-compare-range4.png): the thick walls (north foyer
  wall, the top room) are about AS THICK at 4 m; the 4 m limit only costs coverage (ragged
  study edges). Range hypothesis NOT supported; don't add Grid/RangeMax to the T2 command.
- Status: thick-wall cause UNCONFIRMED. Ruled out: lidar extrinsic + turn smear (test B), grid
  range (test C). Remaining explanation: ordinary small session-to-session pose residuals (cm /
  fraction of a degree) that the occupancy grid accumulates as multiple copies. Walls ~10-20 cm
  (2-4 cells at 5 cm); the map is usable for Nav2.
  /home/ubuntu/rtabmap-reprocess-range4.db (1.05 GB) is an experiment, NOT a keeper; delete later.

## Run 4 — hallway out and back (session 4) — survived a WiFi freeze; LiPo alarm at the end
- T1 relaunched, T2 locked (local map=906=WM), T3 bags main_/events_20261206-131350, Rviz good.
- 4TH WiFi firmware freeze mid-drive 13:15:07-13:16:19 (~70 s; flush-queue timeouts + tx-report
  failures; failed auth to 7c:b3 and 7c:17; driver reload 13:16:03; back on 7c:17 at -46 dBm).
  Freezes today: 10:30, 11:18, 12:22, 13:15 (~every 50 min). VSCode dropped again.
  THIS time everything survived AND recovered: T1 drivers, rtabmap (db still being written), bags.
  Checked via ssh rates: OAK rgb 5.0, depth 5.0, scan 9.9, odometry/local 20, /rtabmap/info 0.98
  Hz => rtabmap processing normally; Rviz robot + scan on target. Continued the drive.
  Rule: after a freeze, CHECK (rates incl. /rtabmap/info, Rviz) before writing the run off.
  Rviz "waiting for slam_toolbox node configuration" = the SLAM Toolbox PANEL in the Rviz layout
  (no slam_toolbox running; we use rtabmap) -- harmless.
- User's Rviz read: reasonable. The walls at the stairway entry stick out too much (expected to
  self-correct on later passes). The corner LEFT of the piano never gets delineated -- a glossy
  porcelain vase there may be bouncing the lidar away (no return = unknown cells). Check the db.
- LiPo alarm at the dock -> had to stop everything before lifting the robot. The terminals were
  detached and the user did NOT press Ctrl-C, yet the rtabmap launch log shows 13:35:35 SIGINT
  ("user interrupted with ctrl-c"), 13:35:38 a 2nd SIGINT ("again, ignoring") and rtabmap
  "process has died ... exit code -2" (killed mid-shutdown). My kill came later ("No such
  process"). SENDER UNKNOWN -- suspect VSCode's terminal host tearing down the orphaned terminal
  after the reconnect. Live db last written 13:35:37, 1.31 GB, integrity ok. Session 4 = nodes
  4353-5457: 254 linked nodes / 253 neighbor links (one unbroken chain, last linked 5382; the rest
  = standing at the dock), closures to sessions 0/1/2/3 (global/proximity) 0/23, 10/18, 15/24,
  5/23 = 118 cross + 6 within => run looks fully saved. Lesson: a 2nd SIGINT a few seconds after
  the 1st kills rtabmap mid-save; after a VSCode drop, stop rtabmap deliberately (one SIGINT by
  PID, then wait) before reconnecting/closing old terminals.
- All 3 LiPos used up; Stormy on bench power.
- Stopping T1/T3 detached: `pkill -f "$PAT"` with the pattern inside the same bash command line
  KILLED ITS OWN SHELL (pkill -f matches the shell's own command line) -- use explicit PIDs or the
  [x]yz bracket trick. Drivers + bag recorders exited on SIGINT; the 2 launchers hung again
  (defunct children) -> SIGTERM by PID. Clean slate; bag main_20261206-131350 has metadata.yaml.
- PNG /home/ubuntu/rtabmap-20261206-hall4_4x.png (+ .pgm/.yaml; 200x149 = 10.0 x 7.45 m, was
  7.2 x 7.45): the hallway is added to the right (~4.5 m of corridor, fairly straight single
  walls) plus a room-like area below its near end (the stairway entry; ragged, sticks out);
  study/foyer/entry unchanged.
- User: keep it. NEW KEEPER = /home/ubuntu/rtabmap-final-20261206-1335.db (1.31 GB, cmp-identical
  to the live db; 1335 = rtabmap's last write). Supersedes 1213 (kept as an archive with 1100,
  0947 and the 12-05 keeper). Live ~/.ros/rtabmap.db = this map.

## WiFi freeze investigation (end of session)
- 5TH freeze found in the logs: ~13:31:55 (tx-report failure), watchdog reload 13:32:01, back on
  7c:17 13:32:17 -- just before rtabmap's mystery SIGINTs at 13:35. Today: 10:30, 11:18, 12:22,
  13:15, 13:32 (48, 64, 53, 17 min apart) => NOT a schedule.
- Ruled out: the Deco (no CSA / deauth / BSS-transition / beacon-loss lines in the 3 min before
  any freeze); power save (iw power_save off) and USB autosuspend (control=on); VSCode keep-alive
  / idleness (the chip stops confirming TX; the Pi was streaming); a kernel/firmware update
  (running 6.8.0-1062, installed Jul/Aug; no apt kernel/firmware changes).
- History: "failed to get tx report" = 0 on every logged day 11-01..12-05 (incl. big mapping days
  11-01/05/15), 35 today => the chip-freeze is NEW TODAY. The earlier wifi-watchdog reloads
  (11-30 19:43, 12-05 09:43 + 10:21) had NO dongle errors in the 90 s before = different cause.
- Recovery is /usr/local/bin/wifi-watchdog.sh (wifi-watchdog.timer, every 60 s: ping the gateway
  over wlxUSB -> modprobe -r/modprobe rtw88_8822bu -> wlan0 fallback), installed 11-30.
- Clock gotcha: the Pi has no RTC battery; each boot starts at the last saved time until NTP, so
  `who -b`/journal said "boot 12-05 10:49" while uptime showed the real boot ~08:30 today.
- USB (lsusb -t): dongle 0bda:b812 on a Genesys 05e3:0610 USB2 hub (bus 4) with a Unitek USB
  audio adapter; OAK-D (03e7:2485 idle at USB2 / bus 5 at USB3) on the same controller; LD19
  cp210x on the other controller (bus 2) = LD19 ruled out. User: the OAK-D has its own power
  take-off from the 52Pi PD board (my "shared USB power" assumption was WRONG).
- Hypotheses left: the physical path (dongle, hub, cable, heat) since no software changed;
  next test: dongle straight into a Pi USB port + a full power-off before the session.
  Software fallbacks: out-of-tree 88x2bu driver, newer kernel, a different dongle.
- BYPASS TEST STARTED 15:06: user moved the dongle to a direct extension cable into a Pi USB2
  port (now bus 4 port 2, no hub); re-associated to 7c:17 at -37 dBm, 780 Mb/s (was -46..-48,
  390-527). The Genesys hub + Unitek USB audio adapter are no longer in the USB tree (indicator
  sounds, if any, will be silent until the adapter is reconnected). Watch for freezes next session:
  journalctl -k | grep 'failed to get tx report' and journalctl -t wifi-watchdog.

## Close-out
- Pushed stingray main aeb8ac2..101f352 (notes + context.txt).
- Mirror step SKIPPED on purpose: articubot_one robots/stingray/context.txt is a deliberate 5-line
  POINTER (retired 2026-10-17), not a mirror. Fixed the stale "cc this file / synced mirror"
  instructions in context.txt (top note, articubot_one entry, orientation item 1, HankRearden
  workspaces) and .github/copilot-instructions.md to say "pointer only, do not copy; on the Pi
  read /home/ubuntu/stingray after a pull". articubot_one untouched (no robot-code changes today).
- 12-05 EKF vy fix HOLDS: 1 of 197 today neighbor links weak sideways (y_info 0.876 ~1 m),
  median y_info 4.6e3 (vs 92 degenerate in the 11-15 keeper).
