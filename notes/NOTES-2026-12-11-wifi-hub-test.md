# NOTES 2026-12-11 — Testing the "USB hub causes the WiFi drops" theory

Machine: AI session on HankRearden (Claude, local stingray-repo window), reading the Pi over ssh.
Incremental crash-guard note.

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
- stingray main up to date at ab2864d. Pi up 49 min at 09:25 (booted ~08:36 today).
- User goal: test the theory that the USB hub causes the WiFi drop (~every 50 min).
  Dongle currently on the direct USB extension into the Pi (bypass since 12-06 15:06).
- Current lsusb -t: dongle rtw_8822bu DIRECT on bus 4 port 2 (480M); OAK-D pre-boot on bus 4
  port 1; the Genesys 05e3:0610 hub is now on bus 2 port 2 (the LD19 cp210x controller) with the
  Unitek USB audio adapter on it.

## Kernel log audit (all boots; NOTE: journalctl -k implies the CURRENT boot only -- use
## journalctl _TRANSPORT=kernel --since ... to count across boots)
- "failed to get tx report" per day: 12-05 12, 12-06 95, 12-07..12-11 ZERO.
- By dongle USB path: 4-2.1 (on hub) 12, 4-2.2 (on hub) 35, 4-2 (DIRECT, after the move) 60.
- 12-06 errors per hour: 10h 8, 11h 14, 12h 2, 13h 11, [move to direct cable 15:06],
  16h 54, 17h 5, 19h 1.
- wifi-watchdog after the move (12-06): recoveries at 16:15, 16:20, 16:26, 16:31, 16:47, 16:53,
  17:35, 17:41 (about every 5 min in the 16h burst), all on the direct cable (no re-enumeration
  of 4-2 after 15:06).
- At 16:28 the Genesys hub was plugged into bus 2 (2-2) with the USB audio, a Logitech receiver
  and a Dell keyboard -- AFTER the 16:14 burst had started, and on the other controller.
- A reboot is likely around 19:37 on 12-06 (boot boundary + keyboard re-enumerating). Since then:
  zero errors through 12-07..12-11, including the loaded 43-min mapping run 12-09.
- CORRECTION to context.txt / 12-07 + 12-09 notes: "0 freezes since the move" is WRONG. The dongle
  froze 8 times on the DIRECT cable in the ~2.5 h after the move. The quiet period starts with
  the 12-06 evening reboot, not with the move. Evidence for "the hub was the cause" is weak.
  (Root cause of the bad conclusion: counting with journalctl -k = current boot only.)

## HUB TEST STARTED 09:43 CST 12-11 (dongle back behind the hub)
- User swap ~09:42: Genesys hub plugged into Pi bus 4 port 2 (where the direct extension was);
  dongle stays zip-tied to the rear caster support on its extension cable, now into hub port 4.
- lsusb -t 09:47: hub 4-2 (bus-powered); USB audio 4-2.3; dongle rtw_8822bu 4-2.4 (480M).
  Same bus as the 12-06 failures (then 4-2.1 / 4-2.2).
- No reboot for the swap (Pi up since ~08:36). rtw_8822bu deregistered/re-registered 09:42:50-52
  (driver reload while the dongle was unplugged), dongle enumerated 09:43:20, associated 09:43:35.
- Pass/fail: count "failed to get tx report" + wifi-watchdog recoveries on path 4-2.4 from 09:43,
  across boots (journalctl _TRANSPORT=kernel --since "2026-12-11 09:43"). Need several hours incl.
  a loaded run; the old drop rate was ~1 per 50 min.

## Continue-run attempt 1 (expand the 12-09 keeper) -- ABORTED: rtabmap sync wedged by AI probes
- Preflight 09:55: live db cmp-identical to rtabmap-final-20261209-1909.db; no stale procs.
- House lights + Stormy headlights on (12-09 map was made in the evening).
- T1 hardware, T2 rtabmap (12-06 continue command, delete_db_on_start:=false), T3 bags
  (main/events_20261211-100237). Locked at the dock: "local map=574" (keeper WM 573) ~10:04:43.
- 10:05:11 the AI ran 7 PARALLEL `timeout 8 ros2 topic hz` probes over ssh (incl. raw
  /oak/rgb/image_rect + /oak/stereo/image_raw). They HUNG -- `timeout` did not kill them.
  Last /rtabmap/info 10:05:34; T2 then "Did not receive data since 5 seconds" forever.
  T1 10:06:39-10:07:34: bno08x bundle timeouts, RoboClaw read TIMEOUTs, EKF "failed to meet
  update rate". Probes kill -9'd ~10:07:30; T1 went quiet, rtabmap never recovered.
- Bag check after shutdown: ALL rtabmap inputs flowed the whole time (odom/scan/imu/odometry_local
  10:02:40-10:18:03, max gap 0.4 s; OAK rgb+depth 5 Hz through 10:17:45 in the event ring).
  So the inputs never died -- rtabmap's approx-sync stopped firing. It still saved on Ctrl-C
  (10:18:14, 713 MB). Event fired 10:17:47.
- LESSON: NO live `ros2 topic hz/echo` probes from the AI during a run (esp. raw image topics,
  never several in parallel). Check rates afterwards from the main bag instead.
- WiFi at 10:19 (36 min on the hub): 0 tx report errors, 0 BEACON-LOSS.

## Continue-run 2 (Study loop around the desk) -- CLEAN, fused
- Keeper restored before relaunch (db now: session 0 = 12-09, 2498 Node rows; session 1 = today
  10:24:55-10:34:32, 550 rows). No AI probes during the run; no WiFi alarm (user choice).
- Lock at the dock (waited ~108 s, cmd_vel gap), drove 10:25:42-10:31:39 around the desk and back
  to the dock. A few rejected closures early (normal pre-lock). Event fired at the end.
  At the dock: id 3036, local map/WM 695 (keeper 573). Clean Ctrl-C save 780 MB.
- Bag main_20261211-102507: odom 30.00, imu 50.01, odometry/local 20.00, scan 9.90,
  rtabmap/info 0.96 Hz; max gaps <= 0.1 s (rtabmap 2.2 s). No starvation.
- db_links.py: neighbor 693, global 67 (38 keeper + 29 today), local-space 38 (24 + 14).
  Cross-session closures today->keeper: 29 global + 14 local-space. 0 today-only closures.
  0 degenerate neighbor links; 7 weak (y_info < 10, min 0.316; keeper had 4).
  (db_links.py labels type 9 "9" = 3019 links -- rtabmap's gravity links, one per node; its
  TYPES table is off by one for 7-9: 7 pose-prior, 8 landmark, 9 gravity.)
- KEEPER CANDIDATE: /home/ubuntu/rtabmap-final-20261211-1034.db (integrity ok, cmp-identical).
  PNG rtabmap-20261211-study{.pgm,.yaml,.png,_4x.png}: 389x156, SAME extent as 12-09; 1866 cells
  differ (rtabmap-20261211-diff_4x.png) -- mostly 1-cell edge shifts along walls/ray ends from the
  re-optimization; lower-left room interior outline (desk?) now solid. No ghost walls seen.
  Windows copies: C:\Users\jhphe\claude-probe\maps\.
- User: the solid lower-left interior outline IS THE DESK (lower-left room = the Study).
- NEW KEEPER (user, ~10:50) = /home/ubuntu/rtabmap-final-20261211-1034.db; live ~/.ros/rtabmap.db
  cmp-identical. 12-09 1909 keeper becomes an archive (still the undo for this session).
- SIGNED DIFF (user likes it -- "like subtraction images in radiology"; wants RED = deleted,
  GREEN = added): new script /home/ubuntu/claude-probe/map_diff.py (Windows copy
  C:\Users\jhphe\claude-probe\map_diff.py): python3 map_diff.py OLD.pgm NEW.pgm OUT.png [scale]
  (faded OLD underneath; occupied = pgm < 50; maps must share size + .yaml origin).
  12-09 -> 12-11: occupied 3378 -> 3589; deleted 406, added 617, unchanged 2972.
  rtabmap-20261211-signed-diff_4x.png: desk outline GREEN; Study walls show thin red/green pairs
  (~1-cell shifts); a red "T" near the Study's bottom wall = something gone since 12-09 (moved
  chair?); elsewhere scattered speckle only. Origins identical [-3.74319, -2.61737].

## Venture-out attempts (11:44 and 11:54) -- no driving; "map vanished from Rviz" = Rviz QoS
- 11:44 launch locked (local map 696), then backed out to hot-swap the battery (batteries
  HOT-SWAP; kidnap the robot only with the stack DOWN). Keeper restored, relaunch 11:53:57.
- User stepped away; on return RELAUNCHED Rviz (LinuxBox) -> no map -> suspected a failed keeper
  copy and stopped (rtabmap SIGINT 12:13:40, saved 1.09 GB incl. the idle session).
- Keeper DID load: log "Using database ... (780 MB)", "Working Memory = 695, Local map = 695",
  "2D occupancy grid map loaded (388x155)". WM stayed 696 for 20 min (no motion: bag
  main_20261211-115420 odom path 0.00 m, NO /diff_cont/cmd_vel topic at all -- nobody drove).
- Cause: rtabmap publishes /map latched and ONLY when the map changes; a parked robot never
  changes it. LinuxBox ~/.rviz2/default.rviz Map = Transient Local (would get it), but
  articubot_one config/map.rviz Map /map = VOLATILE (gets nothing after a mid-run Rviz restart).
  Fix in the moment: Rviz Map display -> Topic -> Durability Policy = Transient Local (or nudge
  the robot). Reliable keeper check = T2 startup line "Working Memory = 695".
- WiFi at 12:15: 0 tx report errors, 0 BEACON-LOSS since 09:43 (~2.5 h on the hub, no reboot).

## Venture-out run (12:22-12:34): hall / foyer / guest nook / stairway / back to Study
- Keeper was NOT re-copied first, so the idle 11:54 session (map 2, 1 graph node) is in the db.
  Harmless. Lock at the dock: local map 697. Map back in Rviz after switching Map to Transient Local.
- User: foyer "wants to tilt before it corrects"; bumped the Study door edge on return, seemed to
  recover; map "a bit messier", unsure about keeping. Event fired, clean shutdown (db 1.29 GB 12:34:51).
- Bag main_20261211-122215: drive 12:22:18-12:34:37, odom path 20.3 m.
  BUMP = 12:30:35: horizontal IMU accel 3.57 m/s^2 (next largest 1.96) and wheels said -0.25 rad/s
  while the gyro said +0.40 (|diff| 0.65; every other moment <= 0.18) = wheels slipped while the
  robot pivoted off the door edge. Brief.
- db (sessions 0 keeper-base 2498 rows, 1 Study 550, 2 idle 1127, 3 venture 710; integrity ok):
  session 3 closures -> session 0: 35 global + 31 local-space; -> session 1: 4 + 1; -> session 2: 1
  global; within session 3: 1 global + 6 local-space (loop closed). 0 degenerate, weak 7 -> 11.
  NeighborLinkRefining by session: 0 86%, 1 92%, 3 90% (253/281).
- CANDIDATE (not keeper): /home/ubuntu/rtabmap-final-20261211-1234.db. Export
  rtabmap-20261211-venture{.pgm,.yaml,_4x.png}: 389x151, origin y moved +0.30 m (bottom edge 6
  cells up, top 1 cell up) -- map_diff.py now ALIGNS BY .yaml ORIGIN (union canvas); re-check of
  12-09 -> study reproduced 406/617 exactly.
- Signed diff study(keeper) -> venture (rtabmap-20261211-venture-signed-diff_4x.png): occupied
  3589 -> 3935 (+10%), deleted 909, added 1255. Systematic red/green PAIRS = ~1-cell (5 cm) wall
  shifts, strongest in the foyer (upper-left room: top wall red above/green below = shifted south,
  bottom wall thick green band) and the room south of the hallway (bottom wall up one cell); walls
  in the west half visibly THICKER. Final map shows an OFFSET, not a residual tilt. The Study desk
  outline added this morning is now partly RED (lost). No doubled/ghost walls. No new territory
  (all areas were already in the 12-09 map).

## Dining-room run (12:46:55) -- WIFI DONGLE WEDGED ON THE HUB at 12:52:04
- Keeper restored first (db: sessions 0 + 1 + new session 2 from 12:46:55, 398 rows).
- User: lost contact at the START OF THE DINING ROOM; no joystick, no trigger; StormyUp terminals
  dead; VSCode window reloaded -> trigger worked; bag "wouldn't close"; stopped rtabmap + launch.
- Pi log (no reboot; up since 08:35:47):
  12:52:04-12:52:17 "failed to get tx report from firmware" every ~2 s + BEACON-LOSS (14 kernel
  errors), 12:52:17 DISCONNECTED from 7c:17 (reason 4, local), auth to 7c:b3 failed,
  12:52:46 wifi-watchdog "cannot reach 192.168.68.1; reloading rtw88_8822bu",
  12:53:02 associated to 7b:c7, 12:53:16 "driver reload recovered wlxUSB", 12:57:42 back on 7c:17.
  NOTHING in the 3 min before 12:52:04 (no roam/scan). Signal afterwards at the dining-room
  entrance: -48 dBm, rx 702 / tx 351 Mbit/s (strong) -> not coverage.
- Bags main/events_20261211-124707 DID close (metadata.yaml 12:54:08). db saved 12:54:29.
  Partial one-way session into the dining room -- NOT kept; restore the 1034 keeper before the next run.
- HUB TEST RESULT: wedge on the hub after 3 h 09 min (first since the 09:43 swap). Same rtw88
  firmware TX-hang signature as 12-06. With 8 wedges on the DIRECT cable on 12-06, the USB path
  (hub vs direct) is NOT the cause -- it's the RTL8812BU dongle / rtw88 driver. The 12-07..12-11
  quiet stretch was not a fix. Watchdog recovery works (~70 s outage).
- Next options (from 12-06): different dongle -- recommend a MediaTek chipset (MT7612U / MT7921AU,
  in-kernel mt76 drivers); or out-of-tree 88x2bu driver; or newer kernel.

## Afternoon: hardware shuffle (user), power check, replacement dongle
- User hardware swap 13:23-13:43 (ALL events in this window are the user handling hardware):
  13:23:01-13:24:25 66 BEACON-LOSS (no tx-report errors; antenna/dongle being handled);
  13:25:55 dongle off the extension; 13:26:17 dongle DIRECT into hub port 2 (4-2.2), audio moved
  to hub port 4 (4-2.4); 13:35:06 hub unplugged; 13:35:17-36 LD19 re-plugged (same blue port,
  bus 2 port 1); 13:43:18 hub back on bus 4 port 2. NO extension cable any more.
- wifi-watchdog FALLBACK VERIFIED live: 13:36:05 reload failed (dongle absent) -> 13:36:47
  "fallback wlan0 up (192.168.68.96)"; 13:43:43 "wlxUSB healthy again; lowering fallback wlan0".
- USB map (Pi 5 = 2 controllers, each 1 blue + 1 black port): OAK-D blue (bus 5, 5000M);
  LD19 cp210x blue (bus 2 port 1, runs at 12M -- doesn't need the USB3 port); hub black (bus 4
  port 2, 480M; Genesys 05e3:0610 is USB2-only so anything on it runs <= 480M); black bus 2 port 2 FREE.
- POWER: get_throttled 0x0 (no undervoltage/throttle since boot 08:35, incl. all runs + the 12:52
  wedge); EXT5V 5.04 V idle; usb_max_current_enable=1 (config.txt line 65, 1.6 A total USB);
  no over-current in the kernel log. => the wedge is NOT a power event. Check get_throttled
  (sticky) after each run. If it ever trips: power the hub from a buck converter (watch for hub
  VBUS backfeed into the Pi).
- REPLACEMENT DONGLE: Pi already has mt7921u (kernel 6.8.0-1062-raspi) + MT7961 firmware.
  Candidates (both MT7921AU, 2x 5 dBi, 2.4/5/6 GHz): EDUP AX3000M B0CZ82RM5L $26.99 (ships a
  Windows-driver "U disk" -> may need usb_modeswitch); ALFA AWUS036AXM B0C7VLCK7V $41.83 (user
  returned one earlier as "not true USB 3.0" -- irrelevant on Stormy: everything here runs <= 480M,
  plenty for ROS). AI leans ALFA (stronger Linux track record, no fake-disk). On arrival: move the
  wlxUSB name + wifi-watchdog to the new adapter (both key on the rtw88 dongle today).

## Second dining-room run (16:12) -- WEDGE AT THE SAME SPOT
- context.txt updated + pushed (2bf609a) before this run. Keeper restored, re-docked.
- 16:07:44 "usb 4-2.2: USB disconnect" of the DONGLE itself (before the run; user handling /
  re-docking?) -> back 16:08:03. Dongle now plugs straight into the hub with its antennas = can be
  knocked loose.
- Run bags main/events_20261211-161227 (closed OK, metadata present). User: lost WiFi "at the same
  place, just at the entrance to the dining room"; could kill everything but the bag (bag
  procs had exited by 16:22).
- Log: 16:18:21 "timed out to flush queue 1" x9 over 12 s -> 16:18:33 "failed to get tx report"
  + BEACON-LOSS -> 16:18:34 DISCONNECTED from 7c:17 -> tried 7b:c7 -> 16:18:43 watchdog reload
  -> 16:19:00 reconnected 7c:17, 16:19:14 "driver reload recovered". ~40 s outage.
- get_throttled still 0x0, EXT5V 5.04 V -> not a power dip.
- SAME SPOT (odom /odometry/local, both runs start at the dock (0,0); +x East):
    12:52:04 hang at (+5.29, +1.09), stopped and turning in place (yaw +5 -> -73 -> -44 deg)
    16:18:21 hang at (+5.05, +0.75), driving east at 0.10 m/s
  No bump: max vertical IMU jolt in the 30 s before each = 0.2-0.6 m/s^2.
  NEVER been there before: max x on 12-09 = +3.34, Study loop +0.12, venture +3.33. Both runs that
  reached x ~5 hung within 35 s / 6 s of arriving (2 for 2). The spot is ~5 m east of the dock at
  the dining-room entrance. Not the only trigger (12-06 wedges happened parked) but a reliable one.
- All 4 Decos share 5 GHz channel 48 (7c:17, 7b:c7, 7c:b3, 7a:22:51:ee:92:7f) + hidden mesh BSSIDs.
  HYPOTHESIS (unproven): mesh handoff boundary / strong co-channel Decos at that spot trips the
  rtw88 firmware. (12-06 found no BTM/steering before freezes.) Tests offered: (1) PARKED at the
  spot, stack down, iperf3 to LinuxBox 10 min; (2) PINNED to 7c:17 (NM bssid lock) and drive through.
- Indicators launch orphaned after the frozen terminal closed -> SIGINT to launcher PID 76479 at
  ~16:30, exited cleanly with indicators_node.
- User: Stormy has driven well past that spot BEFORE without incident (pre-12-06, before the
  dongle fault existed; AI's "never been there" covered only bags from 12-09 on). Only an
  oriental rug there, like the one outside the Study.

## Monitored drive (16:41) dock -> dining room -> dock -- no wedge on the drive; WEDGE AT THE DOCK
- Monitors (no ROS; local files, survive outages), started 16:37:15:
  ~/claude-probe/wifimon.sh (NEW: 1 Hz iw link/station dump + EXT5V + get_throttled + temp),
  ping -D -O -i 0.2 -I wlxUSB 192.168.68.1, filtered journalctl -f.
  Output dir /home/ubuntu/claude-probe/wifimon-20261211-163715/ (link.log, ping.log, journal.log).
  Stopped ~17:01. CAVEAT: after a driver reload, `ping -I wlxUSB` keeps reporting losses (iface
  recreated) -- discount ping loss after a reload.
- Baseline at the dock: 7c:17 -47 dBm, tx 527 / rx 702 Mbit/s, 5.07 V, 51.6 C, ping ~2 ms.
- Run (bags main/events_20261211-164144, closed OK; rtabmap session 2 from 16:39:44): user drove
  "well into the dining room and back without incident". Dining room = WEAK: wpa_supplicant
  SIGNAL-CHANGE -68 dBm 16:44:55 (txrate 40.5), link.log min -70 dBm 16:47:10 (tx 27 Mbit/s);
  ~115 s roamed to 7b:c7; ping trouble clusters 16:39:42 (8 s slow), 16:44:55-16:45:12 (19 loss),
  16:46:55-16:47:14 (23 loss, 23 > 100 ms); max rtt 238 ms. No firmware errors on the drive.
- Back at the dock ~8 min: 16:52:22 "timed out to flush queue" x6 -> 16:52:29 "failed to get tx
  report" + BEACON-LOSS -> 16:52:32 disconnected 7c:17 -> 16:52:48 watchdog reload (usb 4-2.2
  reset) -> 16:53:06 reconnected at -46 dBm -> 16:53:20 recovered. VSCode dropped; bag "wouldn't
  close" from the frozen terminal (the recorders had exited and wrote metadata).
- Power during the monitored hour: 5 V 4.99-5.07 V, throttled 0x0 every second, temp max 60.4 C.
- => The spot is NOT required: wedges at the spot (12:52, 16:18) AND parked at the dock at strong
  signal (16:52). The dining room is the weakest area on 5 GHz (-68..-70 dBm, roams) but the
  monitored drive through it did not wedge.

## RECAP (close-out)
- HUB TEST answered: the RTL8812BU / rtw88 dongle wedges on the hub too (and did 8x on the direct
  cable 12-06). The 12-07/12-09 "fixed by bypassing the hub" conclusion was a journalctl -k
  (current-boot-only) artifact. Power ruled out (throttled 0x0 all day, 5 V 4.99-5.07).
- Wedges today: 12:52 (dining-room entrance), 16:18 (same spot), 16:52 (parked at the dock).
  Watchdog reloads today 6 = those 3 + 3 from unplugging the dongle (09:42 hub move, 13:36 + 13:41
  hardware shuffle). Each wedge ~40-70 s of radio outage; VSCode needs a window reload.
  28 "failed to get tx report" since 09:43. Watchdog wlan0 fallback verified (13:36).
- FIX: replace with an MT7921AU dongle (ALFA AWUS036AXM preferred, EDUP AX3000M alt.); driver +
  firmware already on the Pi. On arrival: move wlxUSB naming + wifi-watchdog over.
- Mapping: run 1 aborted (AI topic-hz probes wedged rtabmap's sync); Study loop fused -> NEW KEEPER
  rtabmap-final-20261211-1034.db; venture re-drive (candidate 1234) not kept (foyer offset,
  thicker walls). New signed red/green diff tool map_diff.py (aligns by .yaml origin).
- Rviz "map vanished" = Map display Volatile after an Rviz restart (fix: Transient Local).
- Live ~/.ros/rtabmap.db holds sessions 0 + 1 + the monitored-drive session 2 (786 rows, 16:39:44)
  -> RESTORE the 1034 keeper before the next run.
- Indicators launch (StormyUp, ~16:38) left running at close-out.
- WiFi at 10:36 (53 min on the hub, incl. both runs): 0 tx report errors, 0 BEACON-LOSS.
