# NOTES 2026-12-09 — Fresh RTAB-Map run with the LD19 NearFilter OFF

Machine: AI session on HankRearden (Claude), working on the Pi over ssh; user drives the run from
the Stingray (Remote-SSH) VSCode window. Incremental crash-guard note.

## SESSION ROUTINES — do these EVERY session (carry this block forward)
### OPEN — "Read, Recall, Pull"
1. READ: .github/copilot-instructions.md AND context.txt (both canonical in THIS repo root).
   On the Pi: PULL FIRST, then read. Pi path of this repo: /home/ubuntu/stingray.
2. RECALL: read the NEWEST notes/NOTES-YYYY-MM-DD-*.md BY DATE, state back where we left off,
   wait for the user to confirm. Skills are Pi-local (/home/ubuntu/.copilot/skills).
3. PULL: git pull --ff-only on the repo(s) you'll touch (stingray main; articubot_one exploration).
### DURING — commit the day's note INCREMENTALLY as findings land (local commits as crash guards).
### CLOSE — "Recap, Remember, Push"
1. RECAP. 2. REMEMBER: finish this note AND update context.txt (stable facts only).
3. PUSH (notes/context -> JHPHELAN/stingray main; robot code -> JHPHELAN/articubot_one exploration).

## Startup state
- stingray main up to date at d724070 (HankRearden and Pi). articubot_one exploration on the Pi
  = origin/exploration at aa8ae36, clean.

## Plan (user)
- Manual RTAB-Map run, FRESH map, LD19 filter off, launched from the Stingray window via the
  StormyUp VSCode task (opens the cluster of terminals).
- Filter: no launch arg needed. do_filtering False is hard-set in articubot_one
  robots/stingray/launch/stingray.sensors.launch.py line 54 (since 12-08, df86836, pushed).
- Keeper safe before a fresh map: live ~/.ros/rtabmap.db is byte-identical (cmp) to
  /home/ubuntu/rtabmap-final-20261206-1335.db (1.31 GB). Disk: 152 GB free.

## StormyUp task missing from the task list (fixed)
- StormyUp lives in /home/ubuntu/.vscode/tasks.json (user-level folder for the Remote-SSH window;
  11 tasks: JOY FOX LAUNCH KEEPOUT EXPLORE BAG TRIGGER WORKSPACE RTAB-MAP INDICATORS StormyUp).
- Cause: JSON syntax error, line 158 in StormyUp's dependsOn: `"JOY"` had no trailing comma
  (file last saved 12-06 08:55). One parse error makes VSCode drop EVERY task in the file.
- Fix: line 158 `"JOY"` -> `"JOY",`. Backup tasks.json.bak-20261209. python json.load: valid,
  11 tasks. User: "StormyUp works".

## Hardware up (stingray.hardware.launch.py, ~18:15 local)
- RTAB-Map runs start with `ros2 launch articubot_one stingray.hardware.launch.py` (rsp + drive +
  sensors, NO slam_toolbox), NOT stingray.launch.py (which starts slam_toolbox). User correction;
  promote to context.txt at close-out.
- Preflight: no stale processes; /dev/ttyAMA0, /dev/ldlidar -> ttyUSB0, /dev/i2c-1 present; OAK-D
  pre-boot 03e7:2485 (normal before the node loads firmware); 0 WiFi "tx report" errors today.
- After launch: /diff_cont/odom 30.07, /scan 9.90, /imu/data 50.05, /odometry/local 20.00,
  /oak/rgb/image_rect 5.01, /oak/stereo/image_raw 3.58 Hz. OAK-D booted as 03e7:f63b on bus 5
  (5000M, USB3). No LD19 beam-count WARNs in today's logs (old ones in ~/.ros/log are ~11-30).

## RTAB-Map launch: delete_db_on_start
- Fresh map => delete_db_on_start:=true (launch maps it to rtabmap's -d flag, which deletes
  ~/.ros/rtabmap.db at start). false = continue/expand the existing db (multi-session).
- rtabmap.launch.py always appends --Reg/Force3DoF true --Optimizer/Slam2D true after the user's
  rtabmap_args (2026-10-18 permanent 2D lock).

## Run started
- rtabmap up ~18:25 with -d (fresh ~/.ros/rtabmap.db, 13 MB at start), /rtabmap/info ~0.8 Hz.
  Same args as the 12-06 runs except delete_db_on_start:=true.
- Bags: main_20261209-182701 + events_20261209-182701 (main growing ~160 KB/s). User will fire
  the event trigger at the end.

## Drive (manual joystick, ~18:27-19:05)
- Route: Study -> Hallway -> Foyer -> Guest nook -> piano area -> Hallway -> Stairway -> back to
  Study and dock. User: "Map is a bit ragged but square and consistent with reality."
- At the dock: rtabmap id 2108, WM 573, RTAB-Map 0.099 s/update, delay 0.34 s. db 619 MB at
  19:06; main bag 276 MB. WiFi: 0 "failed to get tx report" today (~40 min loaded run).
- Event trigger fired at the end (user).

## Shutdown (all clean)
- rtabmap Ctrl-C: "Saving database...done! (637 MB)", finished cleanly. Bags Ctrl-C: both closed
  (main 303.5 MiB, 43.2 min, 477k msgs; events ~800 MB around 19:05, events.jsonl = 1 event).
- Hardware Ctrl-C: all clean EXCEPT ldlidar_sl_ros2_node ignored SIGINT for 5 s -> launch escalated
  to SIGTERM, then "this node of ldlidar_published is end", finished cleanly. Minor; possibly
  worth mentioning to Sergei (SIGINT not handled promptly on master 1cd09d2).
- KEEPER CANDIDATE: /home/ubuntu/rtabmap-final-20261209-1909.db (cmp-identical to the live db;
  integrity ok). PNG /home/ubuntu/rtabmap-20261209-fresh{.pgm,.yaml,.png,_4x.png}: 389x156 cells
  = 19.45 x 7.8 m (12-06 keeper ~10 x 7.45 m; the long hallway east + long rays now in view).

## Analysis (scripts now kept in /home/ubuntu/claude-probe/, not /tmp: db_links.py,
## info_keys.py, bag_stats.py, refine_where.py; Windows copies C:\Users\jhphe\claude-probe\)
- DB: 1 session, 573 graph nodes (Node table 2498 rows), 572 neighbor links, 38 global +
  24 local-space closures. 0 degenerate neighbor links (vy fix holds); 4 weak (y_info < 10, min
  0.316); median y_info 2.26e3 (12-05 fresh map: 7.28e3, 30 global + 14 local-space, 199 links).
- Map vs 12-06 keeper (side by side): walls visibly THINNER (mostly 1-2 cells vs 3-4), square,
  same rooms; the far hallway walls are speckled (seen at shallow angles) = the user's "ragged".
- Scan quality (every 20th scan, bag_stats.py):
    12-05 113701 / 12-05 134604 / 12-06 131350 (filter ON): finite 51-52%, >2 m 1-4%, max 3.5-6.1 m
    12-09 182701 (filter OFF): finite 97%, NaN 3%, >2 m 20%, >3 m 14%, >5 m 1%, max 11.91 m
- NeighborLinkRefining acceptance (motion from /diff_cont/odom 1 s window; turning = |wz|>=0.1):
    12-05 113701 (fast turns 0.36): straight 93%, turning 62%, total 83%
    12-05 134604 (slow 0.20):       straight 93%, turning 97%, total 95%
    12-06 131350 (slow 0.19):       straight 95%, turning 90%, total 93%
    12-09 182701 (slow 0.19):       straight 87%, turning 83%, total 86% (487/569)
  (12-05 note's 94%/47% used a different turning cut; same story.)
- SURPRISE: acceptance went DOWN with the full scan. Accepted inlier ratio median 0.38 -> 0.16
  (Pts ~240 -> ~490, inlier COUNT about the same ~80-90) = the added long-range points rarely
  find ICP correspondences, diluting the ratio toward the Icp/CorrespondenceRatio cutoff (default
  0.1). Rejections are real failures (median ratio 0.03), clustered: e.g. 14 in a row at odom
  x 1.21 y 4.18 (t+1759..1783 s, in-place turn) and 6 at x -1.29 y 2.74 (t+1869..1878 s).
  User: (+1.2, +4.2) = the GUEST SUITE NOOK (only place at y +4.2): 3 similar doors around a
  squarish nook north (+y) of the hallway, few landmarks -> ICP failures there are expected.
  CORRECTION (user): dock faces +x = EAST = right on the map; +y = NORTH = up. context.txt said
  "+x = West" -- WRONG, fixed (Map coordinate system block). So the nook cluster is 1.2 m east /
  4.2 m north of the dock; the other cluster (x -1.29, y 2.74) is 1.3 m west / 2.7 m north.
  User: (-1.3, +2.7) = NORTHWEST CORNER OF THE FOYER, another fairly featureless corner where the
  wall gets fuzzy. Both failure clusters = low-feature corners. Possible link to the old
  "thick north foyer wall" (12-06): weak scan matching there may be what smears that wall.
- Idea to test OFFLINE: rtabmap-reprocess with --Icp/RangeMax ~5 (ICP uses near points only, the
  grid keeps full range) -> does acceptance recover with walls still thin?

## Keeper decision
- User: the PNG "looks just like Rviz. Keep." NEW KEEPER = /home/ubuntu/rtabmap-final-20261209-1909.db
  (live ~/.ros/rtabmap.db identical). 12-06 1335 and older = archives (all filter-ON scans).
- User: the map-direction mix-up is an OLD issue that should have been settled long ago;
  context.txt now marks it SETTLED (+x East/right, +y North/up), do not re-derive.

## Recap (close-out)
- Fixed the StormyUp VSCode task (missing comma in /home/ubuntu/.vscode/tasks.json line 158).
- First mapping run with the LD19 NearFilter OFF: fresh map, 43 min, study -> hallway -> foyer ->
  guest nook -> piano -> hallway -> stairway -> study -> dock. Clean shutdown, bags complete.
- Scan 97% valid (was ~51%), 20% of beams > 2 m (was 1-4%), max 11.9 m (was 3.5-6 m).
- Map square and matches Rviz; walls thinner than the filter-ON maps; 38 global + 24 proximity
  closures; 0 degenerate links (vy fix holds). New keeper.
- Scan-match acceptance 86% (was 93-95%); failures clustered in the guest suite nook and the NW
  foyer corner (low-feature spots). Offline Icp/RangeMax test proposed, not run.
- WiFi: 0 dongle errors in the loaded run -> the bypassed USB hub was likely the cause.
- context.txt: map directions SETTLED (+x = East); new keeper block; hardware.launch for RTAB-Map
  runs; scan-match finding; WiFi status; analysis scripts in /home/ubuntu/claude-probe/.
- Minor: ldlidar_sl_ros2 needed SIGTERM at shutdown (ignored SIGINT 5 s).

## Open / next
- Offline test: rtabmap-reprocess today's keeper with --Icp/RangeMax 5 (compare acceptance +
  wall thickness); only add it to the T2 command if it helps.
- Mention the slow-SIGINT shutdown to Sergei if it recurs.
- Drive frontier_exploration_jp on Stormy with Nav2 (needs a Stingray params profile).
- Delete /home/ubuntu/scratch_sergei_fe once Sergei removes his repo.

## Evening: offline Icp/RangeMax test (after the 20:0x push of db603f4)
- Method: rtabmap-reprocess -g2 <keeper> <out> (input read-only; outputs in /home/ubuntu/claude-probe/).
  Acceptance counted from the db Statistics table (zlib "key:value;" per node) with new script
  /home/ubuntu/claude-probe/db_refine.py -- reproduces the bag exactly on the keeper (487/569).
- CONTROL (no overrides): 3 min 9 s. Refining 484/569 (85.1%) vs live 487/569; inlier ratio
  median accepted 0.16 / rejected 0.02; closures 39 global + 24 local-space; 0 degenerate links.
  => replay is a faithful baseline. Grid: reprocess-control_map.pgm.
- RANGE5 (--Icp/RangeMax 5; log confirms "Icp/RangeMax = 5"): 3 min 9 s. Refining 484/569
  (85.1%) = IDENTICAL to control; per-node Pts identical (median 484, 466-495) and same inlier
  ratios. Closures DID change: 33 global + 27 local-space (control 39 + 24); 0 degenerate links.
  VERDICT: Icp/RangeMax does NOT reach NeighborLinkRefining in this build (rtabmap 0.23.13); it
  only affects proximity/loop ICP. Not the lever for the 86%. Do NOT add it to the T2 command.
- Interpretation: the ~15% failures are genuine (rejected inlier ratio ~0.02-0.03, far below
  the 0.1 cutoff, so lowering Icp/CorrespondenceRatio would flip few and risk bad matches).
  They sit in low-feature spots (guest nook, NW foyer corner) and fall back to bounded EKF odom
  (0 degenerate links). The map is good; accept 86% for now.
- Experiment outputs reprocess-control.* / reprocess-range5.* (~670 MB each) DELETED (user OK,
  ~20:45). /home/ubuntu/claude-probe/ now holds only the scripts. Keeper untouched.
- End of session: everything pushed to JHPHELAN/stingray main; Pi /home/ubuntu/stingray pulled.
