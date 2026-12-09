# NOTES 2026-12-08 — Sergei's updates: ldlidar_sl_ros2 issue #3 response (+ a second repo update)

Machine: AI session on HankRearden (Claude), working on the Pi over ssh. Incremental crash-guard
note; extended as the session continues. No mapping runs today (user decision).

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
- stingray main pulled 6f4e483 -> 57671bc (12-05/12-06/12-07 notes + context.txt).

## Sergei answered ldlidar_sl_ros2 issue #3 (2026-12-08 19:41Z)
https://github.com/slgrobotics/ldlidar_sl_ros2/issues/3 (still open). His changes on master 1cd09d2
(5 commits after our base 684c07d):
- beam_count_tolerance: new STARTUP parameter, default 5, range 1..30, exclusive cutoff. 30 = our
  local workaround. Baseline is STILL locked after the ~2 s warm-up (no rolling average). Startup
  log now prints "Average beam count: N (min, max, n_samples)"; drop WARN shows the cutoff.
  Sergei still thinks the drift is a hardware issue (head RPM not stabilizing).
- Scan timing: header.stamp = estimated acquisition time of the FIRST published range bin (not the
  publish time). time_increment derived from the captured revolution; NEGATIVE when the array runs
  backward in acquisition time (Seggy: median scan_time 100.56 ms, time_increment -201.3 us).
- range_min / range_max are parameters again (defaults 0.1 / 12.0 m; 0.01 m margin inside each).
- New range semantics (REP-117 style): no echo (distance 0) -> +Inf; nonzero return below range_min
  -> -Inf; empty bins, cropped angles, filter-rejected samples -> NaN.
- do_filtering default changed true -> false (README + his launch files). NearFilter rejections are
  now flagged (rejected_by_filter) and published as NaN.
- Still NO LDLiDAR_LD19 product_name upstream. His ld14p.launch.py says "LDLiDAR_LD14P setting also
  works for LD-19P LIDAR"; our local alias maps LD19 to exactly that type (LD_14P_4000HZ).

## Pi state of ldlidar_sl_ros2 before the update
- Branch local/stingray 7e3bc84 = master 684c07d + LD19 alias commit; plus UNCOMMITTED demo.cpp
  tolerance edit (<5 -> <30). Remote: origin = slgrobotics only (no JHPHELAN fork remote).
- articubot_one robots/stingray/launch/stingray.sensors.launch.py passes product_name LDLiDAR_LD19,
  do_filtering True, limit_scan_rate 0.0; its comment says range_min/max are hard-coded (now stale).

## Decision + switch to Sergei's master (no local driver changes)
- User decision: use Sergei's own product_name LDLiDAR_LD14P (comment that it is for our LD19),
  adopt his Seggy launch block STRUCTURE (articubot_one lyrical robots/seggy/launch/
  seggy.sensors.launch.py, ldlidar_node_ld19), with Stormy's VALUES. Also adopt his respawn=True,
  respawn_delay=10; KEEP our node name ldlidar_publisher (preflight + notes use it).
- ldlidar_sl_ros2 on the Pi: stash@{0} "12-08 beam tolerance <30 (now upstream param
  beam_count_tolerance)"; checkout master, ff 684c07d -> 1cd09d2 (= origin/master). local/stingray
  7e3bc84 (LD19 alias) kept as the backup only.
- articubot_one robots/stingray/launch/stingray.sensors.launch.py lines 25-52 replaced: Sergei's
  parameter order; product_name LDLiDAR_LD14P; added range_min 0.1, range_max 12.0,
  beam_count_tolerance 30; respawn True / delay 10; ours kept: name ldlidar_publisher,
  frame base_laser, port /dev/ldlidar, crop off, min_intensity 0, do_filtering True,
  do_triplets False, limit_scan_rate 0.0. Stale "hard-coded range" + "LD19 alias" comments removed.
- colcon build --packages-select ldlidar_sl_ros2 articubot_one: clean (13.6 s).

## Bench test (isolated driver, preflight command updated: LD14P, tolerance 30, range 0.1/12)
- Startup: "<beam_count_tolerance>: 30 (exclusive cutoff)", "Average beam count: 504 (min: 504,
  max: 506, n_samples: 20)", no drop WARNs. /scan 9.90 Hz, std dev 1.4 ms. New timing fields live:
  scan_time 0.101 s, time_increment -0.000201 s (= Seggy's).

## FINDING: do_filtering=true (SDK NearFilter) erases most real returns on Stormy's LD19
- Why we had True: copied from Sergei's README/launch defaults at the 11-30 switch; never tested.
  Sergei flipped his default to False today (5e109ae); commit gives no reason.
- A/B on the bench, Stormy stationary, 100 scans each (script /tmp/scanstats.py on the Pi):
    filter ON : finite 120/504 (24%), NaN 370, +Inf 14; 254 bins NaN in EVERY scan; max kept 1.86 m
    filter OFF: finite 463/504 (92%), NaN 27,  +Inf 14; 1 bin always NaN
  Filter erased 264 bins that are solid returns with it off: 43% of 0-0.5 m, 78% of 0.5-2 m,
  100% of 2-3 m; across sectors ~70..310 deg. NearFilter's distance/confidence thresholds do not
  suit our unit's intensities.
- OLD CODE did it too: 12-06 mapping bags (old driver build, filter on), every 20th scan over the
  whole run: main_20261206-104151 finite 53% / NaN 47%, only 2% of beams > 2 m, 0% > 3 m, max
  4.22 m; main_20261206-131350 finite 50%, 4% > 2 m, 1% > 3 m, max 6.03 m -- in a house with a
  ~10 m hallway. So all mapping so far ran on a near-only, half-blanked scan. Possibly related to
  scan-match failures / thick walls; NOT yet tested.

## Decision: do_filtering FALSE (user, 12-08)
- stingray.sensors.launch.py line 54: {'do_filtering': True} -> {'do_filtering': False} with comment
  "SDK NearFilter OFF: blanked ~70% of our real returns (bench A/B 12-08)". Rebuilt articubot_one.
- articubot_one exploration local commit df86836 (whole LD19 launch change; NOT pushed yet).
- context.txt: LD19 block rewritten (Sergei master, LD14P, tolerance 30, filter OFF + why, new
  timing/Inf/NaN semantics); preflight LD19 command updated to match the launch.
- Rviz tip (no TF/map while only the lidar runs): type base_laser as the Fixed Frame.
- Rviz screenshots (HankRearden ...\Stingray\ScreenShots\): filter ON = "Screenshot from 2026-12-08
  19-43-05.png" (only ~5 short fragments, even with LaserScan Decay Time 20 s = ~200 scans stacked);
  filter OFF = "Screenshot from 2026-12-08 19-39-21.png" (single scan, Decay 0: whole desk area,
  walls both sides + far wall + objects). User: "The difference is DRAMATIC!" Lidar left OFF.
- Reply POSTED to issue #3 by the user (with both screenshots); text = notes/UPSTREAM-2026-12-08-drafts.md.

## Sergei's second request (email 2026-12-07 18:26, "Frontier Exploration – Standalone ROS 2 Package")
- His Codex turned our explorer into a self-contained package: https://github.com/slgrobotics/frontier_exploration_jp
  He claims no rights and won't maintain it. He asks Jim to: create a clean PUBLIC repo under
  JHPHELAN with a license (he uses Apache 2.0), copy his repo's contents in (Meld), edit as we
  like, push; he'll clone/fork it and delete his copy. He says ours works well in his tests, even
  vs https://github.com/mertgulerx/frontier_exploration_ros2
- User goal: compare OUR frontier_explorer with mertgulerx's (technique + likely end result), then
  decide how to accommodate Sergei's request.

## Frontier comparison (read 12-08; nothing built or run)
- (Two background research agents had their reads blocked -- background agents can't show
  permission prompts; the reads were then done in the foreground.)
- OURS = articubot_one scripts/frontier_explorer.py (738 lines, Python, current 10-19; the
  standalone /home/ubuntu/robot_ws/src/frontier_explorer package is the older 9-27 copy, not git).
  No license header, no outside attribution; dated tuning comments show it was built here with
  Copilot from 2026-04-24. Technique: whole-map scan every ~3 s; frontier = FREE cell 4-adjacent
  to unknown; 4-connected clustering, min 6 cells; goal = cluster centroid; filters: radius
  blacklist (2 failures, 0.8 m), recent goals, min distance 0.6 m, clearance to walls >= 0.40 m,
  global-costmap goal-cell check (unknown or >= 90 rejected), unknown-pocket size >= 25 cells
  ("get your nose out"); score = min(size, 30) - 2.5*dist + 4*clearance (greedy, nearest-first);
  then in score order ask Nav2 for a path and reject detour ratio > 3.0 or a path through cost
  >= 90; send ONE goal with approach yaw (face travel direction); 120 s timeout; costmap clear
  after 6 no-path cycles; cancel goal on Ctrl-C. No completion/return-to-start logic.
- MERTGULERX (frontier_exploration_ros2, Apache-2.0, C++, ~22.5k lines incl. ~5k tests, CI,
  RViz panel, 134 stars, v1.6.x, Jazzy+Humble, validated only in Gazebo/TurtleBot3/slam_toolbox).
  Technique: WFD two-level BFS from the robot (only REACHABLE frontiers); frontier = UNKNOWN cell
  next to free, not next to costmap-blocked; optional map "decision-map" optimization (bilateral
  filter + free-space dilation) to kill sparse-sensing false frontiers; goal = reachable free
  cell nearest the centroid (both costmaps checked); ordering = MRTSP cost (distance minus sensor
  range, divided by frontier size, plus a travel/turn-time term) solved greedy or by bounded DP
  (15 candidates, 10 deep), dispatch only the first; visible-reveal-gain PREEMPTION (abandon a
  goal once its view is already revealed); no-progress watchdog; growing square suppression
  regions with TTL; post-goal settle; explicit "exploration complete" + optional return to start;
  runtime control service/CLI. Its own sim benchmark: DP 264 m / 7:22 vs m-explore 339 m / 9:47.
- SERGEI's frontier_exploration_jp (3 commits 12-07, all Sergei; Apache-2.0 LICENSE; ament_python;
  Lyrical): OUR algorithm and every default kept (DEFAULTS dict); comments/tuning history
  stripped. Changes: configurable map/costmap topics + frames + namespace, TRANSIENT_LOCAL map
  QoS, ~/set_exploration_enabled SetBool service (pause/resume), autostart param, launch with
  params_file/dry_run overrides, waits for Nav2 servers + costmap, handles rotated grid origins,
  goal = frontier cell NEAREST the centroid (ours: raw centroid, can fall off the cluster),
  cleaner cancel/shutdown, tests (flake8/pep257/mypy/copyright + test_frontier_selection.py),
  seggy_sim.yaml. Files say "Copyright 2026 Sergei Grichine", maintainer Sergei; README credits
  JHPHELAN.
- JAZZY INCOMPATIBLE as-is: it imports RunningTask and calls isTaskComplete(task)/getTaskError();
  Stingray's Jazzy nav2_simple_commander 1.3.12 has none of these (verified on the Pi) =>
  ImportError at start on Stormy. A small compatibility shim would fix it.

## Taking ownership: JHPHELAN/frontier_exploration_jp
- User decisions: repo name frontier_exploration_jp (keeps Sergei's package name/launch working),
  Apache 2.0, plan = copy Sergei's files, copyright/maintainer -> Jim (credit Sergei's packaging),
  add Jazzy compatibility shim, restore a short tuning-history section in the README.
- gh (GitHub CLI) 2.106.1 installed on HankRearden via winget; user logged in as JHPHELAN (web
  flow, https, keyring). GOTCHA for the AI's Git Bash: APPDATA is EMPTY there, so gh can't see
  the login -- run with export APPDATA='C:\Users\jhphe\AppData\Roaming' and the full path
  "/c/Program Files/GitHub CLI/gh.exe".
- Created https://github.com/JHPHELAN/frontier_exploration_jp (PUBLIC, Apache-2.0 LICENSE, branch
  main) with gh repo create.
- Pi: cloned to /home/ubuntu/robot_ws/src/frontier_exploration_jp (origin git@github.com, ssh).
  Sergei's copy cloned OUTSIDE the workspace at /home/ubuntu/scratch_sergei_fe (so colcon doesn't
  see two packages with the same name). Local commits (NOT pushed yet):
    2731a42 Import Sergei's package unchanged (bce9352; LICENSE byte-identical; trees identical)
    c9c8161 Jazzy compatibility: as imported it built but failed with ImportError RunningTask; ALSO
            rclpy.init() is not a context manager on Jazzy (TypeError). Fix: optional RunningTask
            import, _task_complete() wrapper, goToPose bool -> handle, plain init/shutdown.
  Verified on Jazzy: colcon build OK; pytest 5 passed 1 skipped (ament_mypy not installed on the
  Pi -- colcon test fails collection on test_mypy.py for that reason only); dry-run AND live mode
  start and exit 0 on SIGINT (no stack up, nothing could move). NOT yet tested driving with Nav2.
    8365882 Ownership: copyright "James Phelan" (user's preferred form) in explorer.py, launch,
            test_frontier_selection.py; maintainer James Phelan <jhphelan@hal-pc.org> in
            package.xml + setup.py; descriptions "Jazzy and Lyrical"; README rewritten (origin/
            credit to Sergei's packaging, Jazzy note, Tuning history table from the original
            dated comments; Sergei's wiki back-links removed; seggy_sim.yaml kept). Tests still pass.
- User reviewed the README ("looks good"); PUSHED frontier_exploration_jp main 9722dbc..8365882
  from the Pi. Email reply to Sergei drafted in notes/UPSTREAM-2026-12-08-drafts.md (user sends it).

## Close-out (Recap)
- LD19: Stormy now runs Sergei's UNMODIFIED ldlidar_sl_ros2 master (1cd09d2) with
  product_name LDLiDAR_LD14P, beam_count_tolerance 30, range 0.1..12, respawn, and do_filtering
  FALSE. Bench: /scan 9.90 Hz, no drops, new first-beam timestamps live.
- BIG FINDING: the SDK NearFilter (do_filtering true, ON since 11-30) blanked ~70% of real returns
  (24% vs 92% finite; nothing past ~1.9 m). Old mapping bags show the same. Every map so far was
  built from a short, half-blanked scan. Rviz screenshots confirm. Reported to Sergei on issue #3.
- Frontier explorers compared (ours vs mertgulerx vs Sergei's packaging). Sergei's request done:
  JHPHELAN/frontier_exploration_jp created (public, Apache-2.0), his package imported, Jazzy
  shim added and verified (build, tests, start/stop), ownership -> James Phelan, README tuning
  history restored; pushed.
- gh installed on HankRearden (the AI can now post to GitHub itself; see context.txt gotcha).
- Pushes: articubot_one exploration b5d1ef8..df86836 (LD19 launch); frontier_exploration_jp
  9722dbc..8365882; stingray main (this note, UPSTREAM-2026-12-08-drafts.md, context.txt).
- context.txt updated: LD19 block + preflight, frontier_exploration_jp repo, gh on HankRearden.

## Open / next
- Send Sergei the email (draft in UPSTREAM-2026-12-08-drafts.md); watch issue #3 for his reply
  on why he turned NearFilter off.
- Next mapping run (filter OFF + first-beam timestamps): compare scan-match success while turning
  vs the 12-05 bag (94% straight / ~47% turning), wall thickness, and closures. Consider a FRESH
  map, since every existing keeper was built with the filter on. Also counts as the WiFi
  loaded-run proof (>= 1 h, full stack).
- Drive frontier_exploration_jp on Stormy with Nav2 (needs a Stingray params profile; it would
  replace articubot_one scripts/frontier_explorer.py + explore.launch.py if it works).
- Pi housekeeping: ldlidar_sl_ros2 stash@{0} (old <30 edit) can be dropped; local/stingray branch
  is backup only. roboclaw_driver stash@{0} likewise (from 12-07). The old non-git
  /home/ubuntu/robot_ws/src/frontier_explorer package (9-27) is superseded twice; candidate to
  archive. /home/ubuntu/scratch_sergei_fe can be deleted once Sergei removes his repo.
- Pi lacks ament_mypy (colcon test of frontier_exploration_jp fails collection on test_mypy.py
  only); apt install ros-jazzy-ament-mypy if we want the full test suite.

## After close-out (same evening)
- User SENT the email to Sergei.
- Pi housekeeping done (inspected each item first):
  - ldlidar_sl_ros2 stash@{0} (<30 edit) and roboclaw_driver stash@{0} (vy line, = upstream line
    522) DROPPED; both repos now have no stashes. Backup branches local/stingray KEPT in both.
  - Old non-git /home/ubuntu/robot_ws/src/frontier_explorer (9-27) MOVED to articubot_one
    robots/stingray/OBSOLETE/frontier_explorer (gitignored) + COLCON_IGNORE; build/ + install/
    leftovers deleted. Fresh shell: ros2 pkg list shows frontier_exploration_jp, not the old one.
  - articubot_one aa8ae36 (pushed): stale comments in launch/explore.launch.py (lines 5, 9) and
    robots/stingray/config/explore.yaml (lines 4-8) now point at articubot_one, not the old package.
  - PENDING Sergei removing his repo: delete /home/ubuntu/scratch_sergei_fe.
- User looks forward to: mapping run with filter OFF; testing ours vs mertgulerx's explorer;
  maybe exploration + RTAB-Map again. The one try (10-19) ended delocalized + erratic drive; the
  loose-setscrew explanation was later DISPROVEN, and two problems found since may have
  contributed: the EKF vy-variance bug (fixed 12-05) and the half-blanked lidar scan (fixed 12-08).
  Untested -- worth a careful, supervised retry after a good manual mapping run.
- HBRC ROS meeting (evening 12-08): Jim presented today's work. Sergei demo'd mertgulerx's
  frontier explorer LIVE in his workshop ("pretty impressive"). Sergei has now run BOTH packages
  (ours = frontier_exploration_jp, and mertgulerx's); per Jim, they differ as described in the
  comparison above (mertgulerx: lookahead ordering, early goal abandonment, completion/return to
  start; ours: nearest-first greedy with conservative real-house safety filters).
