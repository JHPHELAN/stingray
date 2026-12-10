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
