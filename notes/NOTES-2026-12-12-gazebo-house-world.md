# NOTES 2026-12-12 — Gazebo world of the house from the RTAB-Map keeper

Machine: AI session on HankRearden (Claude, local stingray-repo window), reaching the Pi and
LinuxBox over ssh. Incremental crash-guard note.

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
- stingray main up to date at 47dbcaa. Waiting for the MT7921AU WiFi dongle (arrives today).
- No ROS processes on the Pi (indicators launch from 12-11 no longer running).
- AI permissions (trial): stingray-repo/.claude/settings.local.json pre-allows ssh to LinuxBox and
  the Pi + git add/commit (git-ignored via .git/info/exclude). AI announces any state change first.

## Goal: Gazebo world of (part of) the house from the lidar map
- Existing sim path (inherited from Turtle/Seggy): stingray_sim.launch.py -> stingray.launch.py
  use_sim_time:=true -> stingray.drive.launch.py -> launch/drive_sim.launch.py (gz sim -s headless,
  spawn via ros_gz_sim create, gz_ros_bridge.yaml, diff_cont, EKF, Rviz + joystick). Stormy's URDF
  already has gpu_lidar (gz_scan), IMU, gz_ros2_control. World = launch arg robot_world
  (default test_robot_world; gz_args = world + ".sdf", so a FULL PATH without .sdf works).
  Spawn args initial_x/y/z/yaw (default yaw 0.333 rad -- use 0.0 for the dock).
- Gazebo Harmonic (Jazzy vendor packages) + ros_gz on LinuxBox AND the Pi. LinuxBox = Haswell iGPU.
- Old assets/worlds/phelan.sdf (2026-02-11) was a box/cone test world, pruned 10-18 -- not the house.
  LinuxBox install/ still has a dangling phelan.sdf symlink (harmless).
- LinuxBox articubot_one is 4 commits behind origin/exploration (no sim files differ); has an
  uncommitted config/main.rviz edit (left alone).

## Converter: map_to_gz_world.py (new)
- Windows: C:\Users\jhphe\claude-probe\map_to_gz_world.py; LinuxBox: ~/claude-probe/gazebo/.
  python3 map_to_gz_world.py MAP.yaml OUT.sdf [--height 1.0] [--min-blob 1] [--world-name ...]
  Occupied cells (map_server threshold) -> greedy run/rectangle merge -> boxes in ONE static model
  "house_walls"; world frame = map frame (+x East, dock (0,0) facing +x). Same physics/plugins as
  test_robot_world (Sensors ogre2, Imu, ...), shadows off for the iGPU.
- Keeper export rtabmap-20261211-study (389x156 @ 0.05 m, origin -3.74319 -2.61737; pixels only
  0/205/254): 3589 occupied cells, 122 blobs (55 single-cell speckle, kept) -> 716 boxes, 1.0 m
  tall, 355 KB. 0 occupied cells within 0.30 m of the dock.
- Validated: gz sdf -k "Valid."; boxes rasterized back = 3589 cells, 0 mismatched vs the map;
  headless gz sim (GZ_PARTITION isolated) loaded world stingray_house, 2500 iterations, exit 0.
- Sim runs on its own ROS_DOMAIN_ID (11) so it can't mix with Stormy's topics on domain 0.

## First sim launch (07:56, LinuxBox) -- WORKS
- export ROS_DOMAIN_ID=11; ros2 launch articubot_one stingray_sim.launch.py
  robot_world:=/home/ubuntu/claude-probe/gazebo/stingray_house initial_yaw:=0.0
  (full-path robot_world works with NO repo change). Localizer in sim = slam_toolbox + Nav2.
- User: Stormy appears, lidar congruent with the Study, map orthogonal, but Stormy drawn
  "slightly CW from due east".
- Cause = simulated GYRO BIAS, not the world/spawn: gz model pose yaw 0.000 (true), but EKF
  odom->base_link yaw -5.94 -> -6.19 -> -6.31 deg and still creeping while parked; sim /imu/data
  angular_velocity z = -0.00425 rad/s at rest. BNOxxx_imu.xacro (sim block) has gyro bias_mean
  0.00075 + bias_stddev 0.005 rad/s (random bias drawn per run); EKF fuses only IMU vyaw (yaw
  absolute off on purpose) + wheel vyaw 0 -> integrates the bias. slam_toolbox only corrects
  map->odom after travel, so a parked robot shows the drift.
- Performance: gz real_time_factor 0.35, LinuxBox load avg 18 on 4 cores (gz headless gpu_lidar on
  the Haswell iGPU + Nav2 + slam_toolbox + Rviz). Sim runs ~1/3 speed.

## Launch 2 (08:16) -- joystick dead: diff_cont spawner timed out
- "[diff_cont]: Can't accept new commands. subscriber is inactive" = diff_cont loaded but never
  ACTIVATED. launch.log: spawner diff_cont died exit 1 after 17 s (joint_broad spawner took 22 s)
  -- controller manager too slow under the overloaded startup. The launch then ended by Ctrl-C
  (log: "user interrupted with ctrl-c"), not a crash. KeepoutFilter "Filter mask was not
  received" = Nav2 keepout mask not published in sim (harmless).
- Launch 3 (08:20): both spawners finished in ~9-10 s, diff_cont active -> intermittent startup
  race, not a config fault. If it recurs: ros2 run controller_manager spawner diff_cont (domain 11).
  RTF 0.58, load 13.8; top CPU gz 89%, nav2 container 73%, rviz 43%, NoMachine ~50%.
- User: responds VERY slowly to joy (joystick scales 0.1 m/s / 0.2 rad/s x RTF 0.58), and Stormy
  "looks large for the Study, wouldn't fit between desk and bookshelves".
- Robot is TO SCALE: URDF chassis 0.266 x 0.228, Stingray.stl bbox 266.5 x 228.6 x 87 mm (scale
  0.001 OK), Nav2 footprint 0.40 x 0.29 m.
- Real path vs map (keeper optimized poses via rtabmap-export --poses, 695 poses; footprint
  polygon test): 32 poses (5%) have map wall cells INSIDE the real footprint (max 4 cells; one
  wall cell 3.3 cm from base_link) = transient objects/door leaf, not systematically fat walls.
  Median clearance 0.38 m. Narrowest real-path corridors (left+right ray to first wall cell):
  0.41 m at (-1.82, 0.14) heading N (likely desk<->bookshelf; 6 cm spare per side), 0.50-0.59 m
  elsewhere in the Study; 0.21 m at (2.58, 0.48) = spurious cell 1 cm from the real path (moved
  door leaf?) -> would block the sim robot. Costmap inflation makes the 0.41 m gap look closed.
- Proposed: "path carving" in the converter = delete wall cells inside any real pose's footprint.

## Joystick lag = sim running at 1/6 speed (CPU starvation), not the controller
- Lag-test bag LinuxBox ~/claude-probe/gazebo/lagtest_083534 (114 s, user drove fwd/turn):
  RTF during the drive 0.17 (sim 19.9 s in 114 s wall). Command chain clean: /cmd_vel_joy ->
  /diff_cont/cmd_vel 406/406, median 52 ms; odom stamps fresh (3 ms behind sim clock).
  /diff_cont/odom only 4.8 Hz wall, /odometry/local 3.5 Hz. Fwd 0.10: 20% after 2.27 s wall
  (~0.39 s sim), stopped 3.64 s after release (~0.62 s sim) = exactly the diff_cont limits in SIM
  time (controllers.yaml: accel 0.4, decel -0.2 m/s^2, jerk 1.2; angular jerk 0.5 rad/s^3 ~7x
  more sluggish than the real RoboClaw, accel 1000 counts/s^2 ~ 0.12 m/s^2 per wheel).
- LinuxBox = i7-4500U, 2 cores / 4 threads, Haswell iGPU.
- Sim sensors (xacro sim_mode:=true): IMU 250 Hz; stereo_camera multicamera 1200x800 @30 (NOT
  bridged); oakd rgb 200x200 @15 + depth 200x200 @15; gpu_lidar 360 @10.
- Headless gz-only benchmark (~/claude-probe/gazebo/bench_gz.py; Windows C:\Users\jhphe\claude-probe):
  house+Stormy 1.00 RTF / 54% CPU; no stereo 1.00 / 54%; test_robot_world+Stormy 1.00 / 52%;
  house alone 1.00 / 51%. With the bridge's topics subscribed (forces rendering): 0.99 / 88%,
  no stereo 0.98 / 91%. => house world and stereo camera cost NOTHING; gz needs ~1 core; the
  rest of the stack (Nav2 73%, Rviz 43%, NoMachine ~50%, slam, EKF, bridge) starves it.
- stingray.launch.py has NO switch to skip Nav2 (loc at 18 s, nav at 35 s). Scratch launch
  without Nav2: ~/claude-probe/gazebo/stingray_house_drive.launch.py (rsp + stingray.drive +
  stingray.localizers slam_toolbox @18 s; defaults house world, dock pose, use_sim_time true).
- SIM GYRO BIAS ZEROED (user request, ~09:00) in LinuxBox articubot_one
  robots/stingray/description/BNOxxx_imu.xacro, <angular_velocity> x/y/z only (lines 43-44,
  54-55, 65-66): bias_mean 0.00075 -> 0, bias_stddev 0.005 -> 0. White noise 0.009 and
  dynamic_bias 0.00002 kept; accel untouched. Gazebo-only block (real BNO085 uses bno08x_driver).
  install/ is symlinked -> no rebuild. UNCOMMITTED in articubot_one (LinuxBox also has the user's
  uncommitted config/main.rviz edit). User closed NoMachine; relaunching at LinuxBox directly.

## No-Nav2 launch at LinuxBox console (08:57) -- heading square, joystick dead -> fixed
- Stormy square to the walls at the dock (gyro-bias fix works). Rviz opened with the view rotated;
  user zeroed the View yaw by hand (Fixed Frame = map).
- Joystick dead + "diff_cont: Velocity command timed out. Braking." Cause: a SECOND joystick
  pipeline -- user's separate `ros2 launch articubot_one joystick.launch.py` (pts/0, 08:56, domain
  0) and the sim's own (domain 11) both opened the gamepad (ShanWan wireless pad = "Microsoft X-Box
  360 pad", js0); the sim's joy_node got ALL ZEROS (1525 msgs, no button/axis ever changed) ->
  teleop published nothing. User Ctrl-C'd the separate joystick launch -> Stormy drives.
  RULE: the sim launch starts its own joystick; do NOT also run joystick.launch.py.
- Side facts: robot_state_publisher and teleop/joy run on WALL time (rsp.launch.py never sets
  use_sim_time; upstream teleop-launch.py ignores it) -- pre-existing, harmless for driving.
- joytest2_091107 bag (156 s): RTF 0.24 the whole time (also while parked). Fwd 0.10: moving
  after ~1.4 s, stopped ~2.7 s after release; turn 0.20: ~2.4 s / ~4.8 s (wall).
- CPU snapshot 09:15 (95% busy): gz 135%, gnome-shell 94%, rviz2 75%, Xwayland 10%, bridge 13%,
  EKF 11%, slam 6%.
- RTF logger A/B (rtf_091518.log, rtf2_091905.log): Rviz on screen ~0.31 -> Rviz MINIMIZED ~0.68
  (peaks 1.00). Trimmed Rviz (10 fps, Image/TF/costmaps/plan/RTAB-Map off, RobotModel collision
  box) -> no clear gain (~0.40 parked, ~0.25 driving). => cost is the VISIBLE window composited
  by gnome-shell (Wayland + Xwayland), not Rviz content. LinuxBox (i7-4500U 2C/4T) is the limit.
- AI process lessons: (1) recordings needing user action: start before handover, ~10 min cap,
  stop on "done" (90 s window missed the user); (2) twice killed own ssh shell with pgrep -f
  patterns that matched the command line -- kill by PID only.

## LinuxBox desktop switched Wayland -> Xorg (~09:38) -- sim ~50% faster
- Login screen gear -> "Ubuntu on Xorg". The first Xorg login FAILED (could not log in); user
  rebooted LinuxBox (now kernel 7.0.0-38), then got in. Session now Type=x11. If login trouble
  recurs: same gear -> "Ubuntu" (Wayland).
- LinuxBox also has an NVIDIA GeForce GT 750M (GK107M, Optimus) with NO driver bound (only
  nouveau/nvidiafb listed, neither loaded); the legacy 470 driver doesn't support kernel 7.0 ->
  not usable. All rendering is on the Haswell iGPU.
- RTF log rtf4_094554.log (no-Nav2 launch, Rviz VISIBLE, full Rviz config): mean 0.47 over 43
  samples (0.07..0.87), parked 1 min + fwd 3 s + left 3 s. Wayland was ~0.31 parked / ~0.25
  driving. User: "more responsive than before".
- Upgrade advice given: mini PC with Ryzen 7 8845HS/7840HS (Radeon 780M), 32 GB, 1 TB (Beelink
  SER8, Minisforum UM890 Pro, GMKtec K8; ~$450-700, check prices); laptop alt Framework 13 AMD;
  NVIDIA RTX 4060+ only if Isaac Sim / ML later.

## Pushed (user request ~09:55)
- stingray main 47dbcaa..f5f69a9 (today's notes).
- articubot_one exploration aa8ae36..e1e03b9 = "stingray sim IMU: zero the simulated gyro bias"
  (BNOxxx_imu.xacro only), committed on LinuxBox and rebased (--autostash) onto the 4 newer
  origin commits. LinuxBox config/main.rviz stays UNCOMMITTED (it changed again during the Rviz
  trimming -- Rviz may have saved the trimmed displays into it; user to review). Pi checkout is
  1 commit behind (pull at next session start).

## Path carving + speck cleanup (09:56)
- map_to_gz_world.py new options: --carve-poses (rtabmap-export --poses file; poses time-sorted
  and interpolated at 5 cm / 5 deg between neighbours < 1 m and < 5 s apart; delete occupied
  cells inside Stormy's Nav2 footprint at any pose), --preview PNG, and --min-blob now applied
  AFTER carving.
- Keeper path (keeper_poses.txt, 695 poses -> 1958 interpolated): carved 23 cells in 13 spots
  (incl. the 0.21 m pinch at (2.58, 0.48)); --min-blob 2 dropped 55 single-cell specks; kept
  3511 of 3589 -> 649 boxes (was 716). Dock still clear.
- LinuxBox ~/claude-probe/gazebo/stingray_house.sdf = CLEANED world (default of the no-Nav2
  launch); stingray_house_raw.sdf = the original for undo. Preview house_clean_preview_4x.png
  (Windows C:\Users\jhphe\claude-probe\maps\).
- East half was seen only from afar: patchy walls, long ray streaks to x ~ +15 m -> sim robot
  could drive out through gaps there. West half (Study, hallway, foyer, nook) well closed.

## First look in Gazebo 3D (gz sim -g) + hand-picked erase (~10:15)
- 3D view: second terminal, `export GZ_SIM_RESOURCE_PATH=$HOME/robot_ws/install/articubot_one/share;
  gz sim -g` attaches the GUI to the running headless server (mesh found via that path).
  User: "Nice! looks a bit ragged as if built from MineCraft, but still great." Joystick "slow
  but acceptable, better with turbo".
- User spotted a bogus 3-point cluster near (-2.14, 0.49) in both Gazebo and Rviz = isolated
  3-cell blob (boxes c371 (-2.193, 0.458) 2 cells + c365 (-2.218, 0.508)), in open floor just
  west of the real path.
- map_to_gz_world.py new --erase=X,Y[,R] (repeatable): deletes SMALL blobs (<= 20 cells; bigger
  ones are skipped and reported) with a cell within R (0.15 m) of the point; magenta in preview.
  Current build command (LinuxBox ~/claude-probe/gazebo):
    python3 map_to_gz_world.py rtabmap-20261211-study.yaml stingray_house.sdf
      --carve-poses keeper_poses.txt --min-blob 2 --erase=-2.14,0.49 --preview house_clean_preview_4x.png
  -> removed 1 blob / 3 cells; 647 boxes; Valid. Zoom erase_zoom.png (Windows maps\).

## Whole cleaned map in Rviz without driving (map_server_tf)
- User: 1 m grid too coarse; Rviz (slam_toolbox) only shows what the sim lidar has seen, so they
  had to drive to a spot to Publish Point it. 2D Goal Pose does nothing without Nav2.
- Fix: map_to_gz_world.py --out-map BASE writes the CLEANED grid (BASE.pgm/.yaml, same origin;
  removed cells -> free). stingray_house_map.{pgm,yaml}: 3508 wall cells = the world's 3508
  (0 mismatch). Launch with localizer_type:=map_server_tf map:=<that yaml> -> nav2 map_server +
  static IDENTITY map->odom (launch/tf_map_odom.launch.py) instead of slam_toolbox; whole house
  in Rviz at once (gyro drift fixed, so no SLAM correction needed).
- First relaunch lacked the args (slam_toolbox again) -> scratch launch DEFAULTS changed:
  localizer_type map_server_tf, map ~/claude-probe/gazebo/stingray_house_map.yaml (slam_toolbox
  still available via localizer_type:=slam_toolbox). User: full house map shows in Rviz.
- Gazebo GUI layout (Image /gz_camera + Visualize Lidar on /gz_scan, hit rays only) saved via
  menu -> "Save client configuration as" to ~/claude-probe/gazebo/house_gui.config; reopen with
  `gz sim -g --gui-config ~/claude-probe/gazebo/house_gui.config` (GZ_SIM_RESOURCE_PATH set).
- User picked 3 transient clusters = the DESK CHAIR (Publish Point): #1 (-2.11, -0.838) 3 cells,
  #2 (-2.01, -0.586) 3 cells, #3 (-2.37, -0.45) 7 cells (3 + 4 touching diagonally). Two touch
  path-carved cells (robot drove where the chair had been). Erased; main wall blob (2976 cells)
  0.22-0.30 m away untouched. World now 640 boxes, Valid. Build command:
    python3 map_to_gz_world.py rtabmap-20261211-study.yaml stingray_house.sdf
      --carve-poses keeper_poses.txt --min-blob 2 --erase=-2.14,0.49 --erase=-2.11,-0.838
      --erase=-2.01,-0.586 --erase=-2.37,-0.45 --preview house_clean_preview_4x.png
      --out-map stingray_house_map
- User confirmed the erase spots ("you've got them pegged"). (Red in the preview = carved =
  REMOVED, not added.)
- Console messages explained (all pre-existing, harmless): "Failed to load system plugin
  libgazebo_ros_multicamera.so" = oakd.xacro stereo_camera names a Gazebo CLASSIC plugin (never
  renders in Harmonic); Utils.cc:132 "frame_id ... not defined in SDF" = extra <frame_id>/
  <gz_frame_id> tags in the lidar/IMU sensor blocks; "Velocity command timed out. Braking." =
  normal ~1 s after releasing the stick (only one joy_node running this time).
- "gz sim -g --gui-config house_gui.config" loaded the file but panels looked empty: the saved
  ImageDisplay topic was "camera" (ROS name; gz topic is /gz_camera) and VisualizeLidar saved
  NO topic and state docked_collapsed. Edited the file (backup house_gui.config.bak): topic
  /gz_camera; VisualizeLidar <topic>/gz_scan</topic> (may be ignored by the plugin) + docked.
- Result: camera panel opens itself (topic box looks empty but image shows); VisualizeLidar
  does NOT persist its settings -- /gz_scan must be re-picked each time. A re-save crashed the
  GUI ("Only one GzSceneManager is supported at a time"); files intact. Side effect: the
  DEFAULT ~/.gz/sim/8/gui.config (35 KB, Mar 7) was overwritten with the house layout (plain
  "Save client configuration") -- user keeps it; factory default at
  /opt/ros/jazzy/opt/gz_sim_vendor/share/gz/gz-sim8/gui/gui.config if ever needed.

## Making it permanent in articubot_one (user's order: 1 permanent, 2 smoother walls, 3 pictures)
- New files on LinuxBox (exploration): scripts/map_to_gz_world.py (dev tool, not installed,
  like fetch_small_house_world.py); scripts/build_stingray_house_world.sh (rebuild with today's
  carve/speck/erase options); assets/maps/stingray_house_src/ (rtabmap-20261211-study.pgm/yaml,
  keeper_20261211-1034_poses.txt, preview PNG); assets/worlds/stingray_house.sdf;
  assets/maps/stingray_house_map.pgm/.yaml; config/gz_house_gui.config;
  robots/stingray/launch/stingray_house_sim.launch.py (map_server_tf default, nav:=false,
  gui:=false -> TimerAction 10 s `gz sim -g --gui-config ...` with GZ_SIM_RESOURCE_PATH).
- Build script output byte-identical to the tested scratch world/map. colcon build
  --symlink-install --packages-select articubot_one OK (2.4 s); --show-args OK.
- User test 1 (`stingray_house_sim.launch.py gui:=true`): Rviz, Gazebo, joystick OK; gui:=true
  OK (lidar panel still needs /gz_scan picked). nav:=true: planned around the desk, started,
  then "CRITICAL FAILURE: SERVER planner_server IS DOWN after not receiving a heartbeat for 4000
  ms" -> Nav2 shut down; container then aborted (exit -6). Cause = overload (sim + gz GUI + Nav2
  on LinuxBox) -> missed 4 s bond heartbeat. Gazebo opened looking SE; user wants north-up.
- Fixes (user approved): launch wraps Nav2 in GroupAction(scoped) + SetParameter(bond_timeout
  30.0) -- sim only, real nav2_params.yaml untouched; gz_house_gui.config camera_pose
  "4.15 3.5 2.0 0 0.3 -2.4" -> "4.5 -3.8 13.0 0 1.2 1.5708" (13 m up, 69 deg down, facing N).
- User test 2 (nav:=true gui:=true): "Perfect. Navigated to spot around the desk." Verified
  /lifecycle_manager_navigation bond_timeout 30.0, /lifecycle_manager_map_server 4.0 (scoped).
  User: watching in Gazebo "I glanced down expecting to see Stormy coming around the desk by
  my feet!"
- PUSHED articubot_one exploration e1e03b9..5c0b3bd "stingray: Gazebo world of the real house
  from the RTAB-Map keeper map" (11 files, +9570). Commit MESSAGE TRUNCATED after 2 lines (an
  apostrophe broke the ssh quoting); content correct. main.rviz + .bak files not committed.
  Pi checkout now 2 commits behind (pull + colcon build there at next session start).
- MESSAGE FIXED (user chose option 2): amended message only (file tree b9c5637 unchanged) and
  force-pushed with lease: exploration 5c0b3bd -> 45a6397. Nobody had pulled 5c0b3bd (Pi still
  at aa8ae36). Current exploration head = 45a6397.

## Step 2: smoother walls (scratch, LinuxBox ~/claude-probe/gazebo)
- LinuxBox Python has only cv2 (no shapely/trimesh/earcut). Approach: 3x3 closing (never
  re-growing carved/erased cells), trace outlines at 4x on cell edges (cv2 RETR_CCOMP),
  Douglas-Peucker eps 0.035 m, validity check (no self/hole crossings; retry eps/2, eps/4;
  else region stays boxes).
- Attempt 1 = SDF <polyline> (Gazebo extrudes): FAILED for the big wall network ("Failed to
  create polyline for collision [p29]" + "Unable to find the polyline mesh"); lidar saw 82/360
  beams. Isolated: p29 outer alone (340 vertices, valid/simple) fails; its holes alone OK ->
  gz-common's triangulation can't handle large intricate outlines.
- Attempt 2 = own mesh: map_to_gz_world.py --walls smooth writes OUT_walls.obj (sides with
  outward normals + top caps by even-odd horizontal-slab trapezoids) referenced by relative uri
  from the SDF (collision + visual). Result: 30 regions, 576 vertices, 6 holes; closing added
  566 gap cells; 13 cells left as 5 boxes; 3278 triangles; cap area 9.4978 = outline area.
  Valid; no errors. scan_compare.py (one /gz_scan at the dock, boxes vs smooth): 359/360 finite
  in both, median |diff| 1.3 cm, 90% 3.7 cm, 2 beams > 10 cm. Boxes mode still byte-identical.
- User drove the smooth world: "New smooth house MUCH better." Collision works (left wheel hit
  the desk edge -> twisted left).
- PUSHED articubot_one exploration 45a6397..7c40c4d "stingray house sim: smooth walls"
  (build script now --walls smooth; adds assets/worlds/stingray_house_walls.obj). Repo rebuild
  byte-identical to the tested scratch mesh; installed world (relative mesh uri) verified with
  scan_compare (1.0 cm median, 0 beams > 10 cm).

## After the desk bump (user report) -- open items
- Lidar trace shifted ~15 cm west vs the map after the bump = wheel slip into odometry; with
  map_server_tf (static map->odom) nothing corrects it. AMCL (amcl_params.yaml has
  set_initial_pose: true) would re-localize against the house map.
- "Very slow to back up, slow to turn": sim-only diff_cont limits in robots/stingray/config/
  controllers.yaml: linear min_velocity -0.01 m/s (!), min_acceleration -0.2, angular
  max_velocity 0.5, max_jerk 0.5 rad/s^3. Real RoboClaw: +-0.5 m/s, 0.7 rad/s. Nav2 smoother
  allows -0.2 m/s reverse, 1.5 rad/s.
- Pi ~/.bash_aliases line 7: alias dock='ros2 action send_goal /navigate_to_pose
  nav2_msgs/action/NavigateToPose "{pose: {header: {frame_id: map}, pose: {position: {x: 0.0,
  y: 0.0, z: 0.0}, orientation: {w: 1.0}}}}"'. LinuxBox has no dock alias.

## Three sim fixes applied (user: "Trust, yet verify. Test.") -- NOT committed yet
- controllers.yaml (sim-only for Stormy; real uses stingray.drive + RoboClaw): linear
  min_velocity -0.01 -> -0.5, min_acceleration -0.2 -> -0.4, angular max_velocity 0.5 -> 0.7,
  angular max_jerk 0.5 removed. stingray_house_sim.launch.py localizer_type default -> amcl
  (amcl_params initial pose = dock 0,0,0; brings its own map_server). LinuxBox ~/.bash_aliases
  += Pi dock alias (backup ~/.bash_aliases.bak).
- Test 14:07-14:27 (bag verify_140744 + gz ground-truth log verify_140744_truth.log, every 2 s):
  user: turned + backed OK, turbo normal, Rviz Nav2 goal OK. `dock` first hung "Waiting for an
  action server" = typo (DOS_DOMAIN_ID) -> domain 0. Then dock drove off with the lidar trace
  "dragging" SE, overshot the dock into the wall at (0.59, -0.16); repeat dock aborted with
  code 208 (pressed against the wall). User drove back by hand; scan lines up again.
- Ground truth vs estimates: AMCL 2-7 cm during manual driving; recovered to 4 cm at the end.
  Dock run 14:20:35-14:21:21: EKF error 0.13 -> 0.63 m, AMCL 0.08 -> 0.29 m over ~1 m.
  Raw wheel odom OVER-counts all session: straight +4%, turning segments +7..+20% (heading) and
  +12..+19% (distance); turn in place: wheels 0.22 m vs truth 0.13 m, 96 vs 90 deg.
- CAUSE: robot_core.xacro caster_wheel_joint is FIXED (sphere r 0.028) with NO <gazebo> friction
  -> default mu ~1 -> caster drags, wheels slip in turns. Proposed: <gazebo
  reference="caster_wheel_link"><mu1>0.001</mu1><mu2>0.001</mu2></gazebo> (sim-only).
- APPLIED (uncommitted, LinuxBox): robot_core.xacro new commented <gazebo reference=
  "caster_wheel_link"> mu1 0.0 / mu2 0.0 (user: "the caster friction was supposed to be zero").
  Verified: xacro OK; gz sdf -p shows the fixed-joint-lumped collision
  base_link_fixed_joint_lump__caster_wheel_link_collision with <mu>0</mu><mu2>0</mu2>.
  (My first history note "Stormy copied from Turtle" was only b8a5e3e's commit message -- the
  repo folder was created from Turtle files 2026-01-02; the ROBOT predates Turtle -- user.)
- Caster friction history (git): Josh Newans' original articubot_one (adb0820, 2022-03-02)
  description/robot_core.xacro had <gazebo reference="caster_wheel"> mu1/mu2 0.001. Sergei's
  July 2024 work in description/ (1623f60..0e58652) kept casters at mu 0. When robot-specific
  descriptions moved to robots/<robot>/description, Stingray's never got a caster friction
  block, and today NO robot in the repo has <mu1>. User: it "was supposed to go back to the
  original articubot_one. But maybe it never happened" -- confirmed it never reached Stingray.
- Caster test recorders started 14:32:35 (stamp 143231: bag PID 25447, truth PID 25448); they
  self-stop at 14:57:35. User went to lunch before the test -> restart recorders on return.
  Pending test: relaunch (nav:=true gui:=true), 360 turns L/R, short drive with turns, `dock`.
  Then commit the 4 fixes (controllers.yaml, AMCL default, caster mu 0; alias is LinuxBox-only).

## Caster test after lunch (15:40-15:53, recorders stamp 154024) -- PASS
- User: 360 L, 360 R; Nav2 around desk OK; Nav2 under desk aborted (desk = solid in 2D map);
  Nav2 to the near side of the desk OK; dock: lidar trace dragged a little east then snapped
  back, "aborted (although at dock?!)"; second dock "succeeded (was already there)".
- Ground truth: turn in place 716 deg with base_link moving 0.00 m (was 13 cm); wheel-odom
  distance -2..+1% (was +4..+19%); wheel-odom TURNS now UNDER-count 3-9% (EKF heading uses the
  IMU, AMCL heading within 2.6 deg -- left as is). AMCL median 4.4 cm, max 15 cm (was 29 cm);
  EKF max 0.30 m (was 0.63). Final truth (-0.006, 0.119, -0.9 deg) = 12 cm N of the dock.
- PUSHED articubot_one exploration 7c40c4d..3e8592e "stingray sim: frictionless caster,
  real-robot drive limits, AMCL in the house sim" (robot_core.xacro, controllers.yaml,
  stingray_house_sim.launch.py). dock alias stays LinuxBox-only (~/.bash_aliases).
- User next: "How about we put some color on those walls with the pix?" -> step 3.

## Step 3: pictures on the walls
- RTAB-Map textured mesh (Pi, on a COPY ~/claude-probe/textured/keeper_copy.db): rtabmap-export
  --mesh --texture --texture_size 4096 --max_range 3 --decimation 4 --voxel 0.02
  --max_polygons 150000 -> 3:24, exit 0, 2.4 GB peak; cloud 1.32 M points; 96,609 polygons but
  only ~12.5k textured, cleanup leaves 8,165 textured faces (obj 4.3 MB + 4096 jpg 5.4 MB).
  Copied to LinuxBox ~/claude-probe/gazebo/textured/. Top-down render textured_topdown.png:
  sparse patches, west half only (x <= 5.9); z -1.00..1.44 (5% below -0.6 m) -> OAK-D depth
  geometry poor / misaligned. NOT usable as a Gazebo overlay.
- Keeper db: 3048 Data rows, all with 640x400 RGB + depth + calibration (444-byte blob). Sample
  node 301 (sample_rgb_301.jpg): sharp -- study French door, baseboard, wall paint, floor tile.
  Camera ~9 cm up, level -> sees the lower ~0.6 m of walls at 1 m.
- Proposed instead: paint OUR smooth wall mesh from the photos (no depth needed): per wall
  sample point pick the best keeper frame (close, facing, inside the image, not occluded by
  another wall via the 2D grid), sample its pixel; texture atlas + UVs in a separate visual
  OBJ/MTL (collision stays the plain mesh; drop the SDF <material> override on that visual);
  unseen upper wall = colour extended up from the highest observed pixel. Inputs from
  rtabmap-export --images_id + --poses_camera (+ calibration).
- User: "topdown.png is, indeed, a mess. I like painting the wall with the best photo
  available. Give it a go."
- Inputs (Pi, from keeper_copy.db, 3 s): rtabmap-export --images_id --poses_camera --output cam
  -> ~/claude-probe/textured/cam/{cam_rgb/<id>.jpg, cam_calib/<id>.yaml, cam_camera_poses.txt}
  for the 695 graph nodes. Intrinsics identical in all 695: 640x400, fx 489.77 fy 489.15
  cx 321.27 cy 203.19, no distortion (rectified); local_transform base->optical (0.123, 0, 0.03).
  Camera z in the map frame = 0.03: map z=0 is base_link (axle, 0.0615 above the floor) ->
  add 0.0615 for Gazebo (lens 9.15 cm up). Copied to LinuxBox ~/claude-probe/gazebo/paint/.
- map_to_gz_world.py --paint-cams DIR [--texel M] (with --walls smooth): visual-only
  OUT_walls_photo.obj/.mtl + _atlas.png (wall tops plain 'wall_top'), SDF visual without a
  <material> override, collision = plain mesh. Calib yaml is ROS camera_info style (read the
  data list; FileStorage .mat() fails). Frame eligible per texel: room side, <= 3.5 m, view
  <= 75 deg off-normal, inside the image, Z > 0.15, 2D sight line clear of wall cells (ignoring
  the last 8 cm). render_check.py = ray-cast the painted walls from a keeper camera pose beside
  the real photo (alignment proof).
- v1 (1 cm, per-texel best frame, fill = smear the top colour up): 28 s, 29% texels seen ->
  dark barcode streaks. v2 fill: fade to plain wall colour over 5 cm above the highest seen
  texel; bridge <= 5 column gaps. render_check.png (frames 1280, 1779, 2055): GEOMETRY ALIGNS
  (French door + baseboard, hallway door + picture frames, storage bins) but per-texel mosaic.
- v3: one frame per wall COLUMN (score = median dist/cos over the column / sqrt(coverage)),
  keep the previous column's frame unless another is > 25% better or covers > 25% more;
  uncovered texels from their best other frame; texel 5 mm. 58 s, 884 MB peak, 647/695 frames
  used, 1.31 M / 4.53 M texels photographed (29%), atlas 4096x1428. render_check2.png: coherent
  panels, detail (door stop, box labels); remaining: exposure/white-balance seams between
  panels, 1 m walls (black above in long views).
- User in Gazebo at Stormy's level: "the house DOES look like mine in a strange Cubist art kind
  of way. But it's much better than gray MineCraft blocks!" Showing it to HBRC friends.
  Painted world is SCRATCH only (LinuxBox ~/claude-probe/gazebo/stingray_house_photo*), launch
  with robot_world:=/home/ubuntu/claude-probe/gazebo/stingray_house_photo. Not in articubot_one.
- Open ideas: taller walls (real ~2.4 m), exposure/white-balance normalisation between panels.

## Shareable repo decided
- User: name "rtab-map_to_gazebo" (Python package rtabmap_to_gazebo), INCLUDE the partial-house
  demo data (floor plan + photo atlas; "nothing particularly secret"). Plan: standalone repo
  (numpy/scipy/OpenCV/Pillow/PyYAML, no ROS build), footprint / camera-z offset / world template
  as options, README with before/after pictures + limits, synthetic test map, Apache-2.0,
  "James Phelan" <jhphelan@hal-pc.org>. Build locally first; public GitHub repo only on the
  user's explicit OK. (Prior art: ROS 1 map2gazebo = plain extrusion.)

## RECAP (crash-proof point, ~16:40)
- House sim: ros2 launch articubot_one stingray_house_sim.launch.py [gui:=true] [nav:=true]
  (export ROS_DOMAIN_ID=11 first; it starts its own joystick). World = smooth mesh walls from
  the 12-11 keeper map, path-carved, specks + 4 hand-picked transient clusters (desk chair)
  erased; AMCL against the cleaned map; Nav2 bond_timeout 30 s in the sim only.
- Sim realism fixes pushed to articubot_one exploration: gyro bias 0 (e1e03b9), house world +
  converter + launch (45a6397), smooth walls (7c40c4d), frictionless caster + RoboClaw-like
  diff_cont limits + AMCL default (3e8592e). Verified against Gazebo ground truth.
- LinuxBox: Xorg session (sim ~0.47 RTF with Rviz visible vs ~0.3 on Wayland); still CPU-bound
  (i7-4500U 2C/4T); GT 750M unusable (no driver for kernel 7.0). Upgrade advice: Ryzen 7
  8845HS/7840HS mini PC, 32 GB.
- Pi checkout of articubot_one is behind (aa8ae36): pull + colcon build at next session start.
- Wall painting from keeper photos works (scratch); becomes the core of rtab-map_to_gazebo.
- WiFi dongle (MT7921AU) still pending arrival; keeper unchanged (rtabmap-final-20261211-1034.db).

## rtab-map_to_gazebo repo (built after the recap)
- Local repo HankRearden C:\Users\jhphe\OneDrive\Documents\My Downloads\Robotics\rtab-map_to_gazebo
  (git main, first commit b42ab09, 725 files ~26 MB incl. 695 demo frames). NOT on GitHub yet.
- Layout: rtabmap_to_gazebo/converter.py (command rtabmap-to-gazebo; python3 -m
  rtabmap_to_gazebo), tools/export_from_rtabmap.sh (map + path + camera frames from a db COPY),
  tools/render_check.py, tools/scan_compare.py, examples/stingray_house/{input,output,build.sh,
  README.md}, tests/test_synthetic.py, docs/ images, README.md, Apache-2.0 LICENSE (copied from
  frontier_exploration_jp), pyproject.toml, .gitattributes (eol=lf; png/jpg/pgm binary).
- Generalized vs map_to_gz_world.py: --footprint / --robot-radius (was Stormy's hard-coded
  footprint), --cam-z-offset (default 0; Stormy 0.0615), --paint-max-dist/--paint-max-angle,
  --world-template (<!-- HOUSE_WALLS --> marker), world name from the output file, texel 5 mm.
- Tested on LinuxBox (~/rtab-map_to_gazebo-test): synthetic test OK; example build reproduces
  the verified results byte for byte (collision mesh, cleaned map, photo atlas + obj; world
  differs from articubot_one's only by the painted visual); gz sdf -k Valid; scan_compare
  articubot world vs example world 1.0 cm median, 0 beams > 10 cm. Build took 6 min because
  the user's painted sim + gz GUI were running (scratch run alone: 58 s).
- User review: README "reads too much like an Ubuntu help file" -> rewrote for a non-expert:
  the whole trip with Stormy's real files + FULL PATHS (Pi /home/ubuntu/rtabmap-final-20261211-
  1034.db -> export /home/ubuntu/stormy_export -> LinuxBox /home/ubuntu/stormy_export ->
  /home/ubuntu/stormy_world/stormy_house.sdf), what each file looks like inside, glossary,
  plain settings table. Hero image = user's screenshot docs/gazebo_study.png (Stormy in the
  study, desk/bookshelf alley, foyer). User asked: "--cam-z-offset = map frame height?
  shouldn't it be lens height above base_link?" -> neither name was right: RTAB-Map knows the
  lens is 0.03 above base_link; what it lacks is base_link above the FLOOR (0.0615 = wheel
  radius). Renamed --base-height. Local commit 5d53bd9.
- README verified VERBATIM on the machines: tools/export_from_rtabmap.sh on the Pi 6 s (temp
  copy deleted); LinuxBox -> Pi scp fails without a password (no key that way) -> README also
  shows pushing from the robot (`scp -r /home/ubuntu/stormy_export linuxbox:/home/ubuntu/`);
  step 5 + step-6 erases reproduce the example byte for byte. Left in place: Pi + LinuxBox
  /home/ubuntu/stormy_export, LinuxBox /home/ubuntu/stormy_world (the README's example paths).
- NOT published yet: waiting for the user's OK to create public JHPHELAN/rtab-map_to_gazebo.
- User: "README.md is very clear. Good job. Will have to see if it's Idiot Proof in the wild.
  Publish" -> PUBLISHED https://github.com/JHPHELAN/rtab-map_to_gazebo (public, Apache-2.0
  detected, main = 5d53bd9, b42ab09). Fresh clone on LinuxBox: 695 photos present, synthetic
  test OK, example world Valid, all scripts LF (git ls-files --eol i/lf w/lf).

## CLOSE-OUT (Recap, Remember, Push) ~18:45
- Pi brought up to date (user: "Don't put off until tomorrow what you can delegate today"):
  ~/robot_ws/src/articubot_one fast-forward aa8ae36 -> 3e8592e (4 commits: e1e03b9, 45a6397,
  7c40c4d, 3e8592e; clean tree, nothing running), colcon build --symlink-install
  --packages-select articubot_one 2.5 s, house world linked, stingray_house_sim.launch.py
  default amcl. Today's articubot_one changes are SIM-ONLY (Gazebo blocks, controllers.yaml,
  new sim files) -- the real robot stack is unaffected. Pi /home/ubuntu/stingray at f95a867.
- User decisions: WALL HEIGHT stays 1 m ("almost too tall for Stormy but about right for
  bigger robots"); panel brightness/white-balance evening-out DEFERRED (only if complaints).
- WiFi: MT7921AU dongle arrives MONDAY 2026-12-14 (not today). Until then the RTL8812BU still
  wedges ~3x per 4 h; wifi-watchdog recovers it.

### RECAP of the day
1. Gazebo world of the house from the 12-11 keeper: converter (path carving, specks,
   hand-picked erase, smooth traced mesh walls), cleaned map + AMCL, north-up Gazebo GUI layout.
2. Sim realism fixed and verified against Gazebo ground truth: gyro bias 0, frictionless caster
   (was dragging -> wheel odom +4..20%), RoboClaw-like diff_cont limits, Nav2 bond_timeout 30 s
   in the sim; joystick gotcha (two joystick launches -> all-zero /joy).
3. LinuxBox: Xorg instead of Wayland (sim ~0.47 vs ~0.3 RTF with Rviz visible); CPU-bound,
   upgrade advice recorded in context.txt.
4. Walls painted from the keeper's own photos (one frame per wall column, 5 mm texels),
   alignment proven with render_check (photo vs render from the same pose).
5. Published https://github.com/JHPHELAN/rtab-map_to_gazebo (public, Apache-2.0): plain-language
   README with Stormy's real paths, demo = the partial house; README walked verbatim on the Pi
   + LinuxBox. Shared with HBRC friends.
6. Lessons: user-timed recordings must start before handover and stop on "done"; never
   pgrep -f with a pattern that matches the command line (killed my own ssh twice); SDF
   <polyline> can't triangulate big outlines -- write your own mesh; verify a pushed commit
   message (an apostrophe in ssh quoting truncated one -> fixed by amend + force-with-lease).

### NEXT SESSION
- Monday: install the MT7921AU dongle (move wlxUSB naming + wifi-watchdog to it).
- Optional: frontier explorer / Nav2 tests in the house sim (nav:=true); a "common problems"
  section in rtab-map_to_gazebo if HBRC feedback comes in.
