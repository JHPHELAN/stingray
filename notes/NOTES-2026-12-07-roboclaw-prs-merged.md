# NOTES 2026-12-07 — Mike merged the RoboClaw driver PRs; move Stormy onto upstream main (Jazzy)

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
- stingray main: already up to date. articubot_one exploration: fast-forwarded f0f55da -> 2069270
  (README.md only).
- Stormy on bench power (LiPos used up 12-06); can be high-centered for bench tests.

## Mike Wimble merged the RoboClaw driver PRs (wimblerobotics/roboclaw_driver main = 1364c10)
All squash-merged 2026-12-07, in this order:
  da194cb  #5  Set vy twist covariance in published odometry
  4376beb  #3  Subscribe to cmd_vel as TwistStamped (Jazzy interop)
  bfe0402  #4  Add main_battery_scale/offset calibration parameters
  e26407b  #6  (Mike's own) Build on ROS 2 Lyrical; README says Lyrical is the only supported distro
  1364c10  #2  Fix spurious Logic Battery High error on RoboClaw 2x7A (from our fork branch
               fix-logic-battery-error; NOT on the Pi before today)
- #6 on Jazzy: CMake ament_target_dependencies -> target_link_libraries (fine on Jazzy) and tf2
  headers .h -> .hpp. Checked: /opt/ros/jazzy has tf2/LinearMath/Quaternion.hpp and
  tf2_ros/transform_broadcaster.hpp, so it SHOULD build on Jazzy (to be proven by colcon build).
  User decision: stay on Jazzy (no Lyrical upgrade yet); see if upstream main flies on Jazzy.
- GOTCHA: the merged #3 is NOT the version the Pi ran. Upstream made TwistStamped OPT-IN via a new
  parameter use_stamped_cmd_vel (default false = subscribe to plain Twist). Stormy's stack sends
  TwistStamped, and the stack's config articubot_one robots/stingray/config/roboclaw.yaml did not
  set it => on upstream main as-is the driver would ignore cmd_vel (robot won't drive).
  Fix (user agreed): use_stamped_cmd_vel: true in that yaml.
- Merged #4 also differs (better): scale/offset applied only after a SUCCESSFUL main-battery read.
- Pi state before the switch: roboclaw_driver on branch local/stingray a2bb76e (TwistStamped +
  battery calibration + Stormy config) plus the uncommitted vy covariance line.

## Switch to upstream main (Jazzy)
- set_logic_battery_voltage_limits (new in #2, default false): when true the driver writes RoboClaw
  Command 58 (logic limits 0-14.0 V) at every startup. No record of a "Logic Voltage High" error on
  Stormy (notes, context.txt, configs, ~/.ros/log) => left FALSE. #2 also changed stop() to duty 0
  (motors free / coast) instead of speed 0 (PID hold) -- watch for creep in the dock or on a slope.
- vy line stashed (stash@{0} "12-07 vy covariance line (now upstream #5)") -- identical to #5.
- New branch local/stingray-v2 = upstream/main 1364c10 + Stormy's config/motor_driver.yaml
  (copied from local/stingray). local/stingray kept as the backup.
- Config edits (both files now byte-identical):
  articubot_one robots/stingray/config/roboclaw.yaml AND roboclaw_driver config/motor_driver.yaml:
  added use_stamped_cmd_vel: true + set_logic_battery_voltage_limits: false after device_timeout.
  motor_driver.yaml ALSO had a DUPLICATE "MAIN BATTERY VOLTAGE CALIBRATION" block that reset
  main_battery_offset to 0.0 after the -1.525 bench cal (preflight-only file) -- duplicate removed.
- colcon build --packages-select roboclaw_driver articubot_one: CLEAN on Jazzy (37 s), no warnings.
  Mike's Lyrical changes (target_link_libraries, tf2 .hpp headers) are Jazzy-compatible: both
  .hpp headers exist in /opt/ros/jazzy. Installed configs verified to carry the new lines.
- BENCH TEST (Stormy high-centered, bench PSU 15.00 V through a Schottky diode to the input bus that
  feeds both the RoboClaw and the 52Pi board), isolated driver per the context.txt preflight
  (preflight motor_driver.yaml, -r cmd_vel:=diff_cont/cmd_vel -r odom:=diff_cont/odom): ALL PASS.
  Params loaded: use_stamped_cmd_vel true, set_logic_battery_voltage_limits false,
  main_battery_offset -1.525 (duplicate block gone). Connected, "USB Roboclaw 2x7a v4.2.8",
  "initialized successfully". /diff_cont/odom 30.0 Hz (std dev <2 ms). twist.covariance [0], [7],
  [35] all 0.1 (= #5 live). Motion: ros2 topic pub -r 30 TwistStamped x=0.1 for ~1.7 s -> both
  wheels forward ~1/2 turn (= 0.1 m/s on 0.0615 m wheels), clean stop, no new errors.
  Battery reads 14.18 V on the 15.00 V bench supply: bus voltage after the Schottky drop (the 09-04
  cal was against a bus voltmeter) -- not a fault.
- NEW (from #2's logging): 5 WARNs in the first ~0.5 s after startup, then none:
  "RoboClaw ERROR: 0x80058000 [M1 Over Current Warning, Main Voltage High Warning,
  UNKNOWN:0x80008000] currents: M1=0.00A M2=0.00A". Startup transient; the old driver never printed
  the status word without do_debug, so it may always have been there. Decode is suspect (overcurrent
  at 0 A; bits 0x8000 + 0x80000000 unknown; #2 itself notes the v5.7 vs v6.0 manuals disagree).
  Possible feedback for Mike; not blocking.
  User's read: the RoboClaw reporting before it has settled at power-up. IGNORE them; at most
  mention it to Mike as a comment.
- Process note: the agent's ssh-to-self nohup launch never returned (ssh held open by the node);
  the user prefers to run live robot tests in their own terminal and paste the output back.

## Commits + pushes
- stingray main 6d03afa..3133315 (this note). articubot_one exploration 2069270..b5d1ef8
  (roboclaw.yaml: use_stamped_cmd_vel true, set_logic_battery_voltage_limits false).
  roboclaw_driver local/stingray-v2 cf2688e pushed as a NEW branch to the JHPHELAN fork (Stormy-only
  config on top of Mike's 1364c10; NOT a PR). local/stingray kept as the backup.
- Confirmed: stingray.hardware.launch.py -> stingray.drive.launch.py reads articubot_one
  robots/stingray/config/roboclaw.yaml, remaps cmd_vel -> diff_cont/cmd_vel, odom -> diff_cont/odom.

## Drive test (battery, from the dock)
- T1 ros2 launch articubot_one stingray.hardware.launch.py + joystick on LinuxBox: user reports
  DRIVE SUCCESSFUL. Mike's upstream roboclaw_driver main is now Stormy's production driver on Jazzy.

## WiFi dongle bypass check (dongle on a direct extension cable into a Pi USB2 port since 12-06 15:06)
- Previous boot (ended 12-06 19:37): 0 "failed to get tx report", 0 wifi-watchdog entries after 15:06.
- This boot (~2 h, ~18:57-21:00): 0 tx-report failures, 0 flush-queue timeouts, 0 watchdog entries.
- => ~6.5 h, 0 freezes since the move (vs 5 freezes in ~5 h on 12-06 before it). ENCOURAGING but
  NOT proof: the 12-06 freezes came with the full stack streaming (OAK + rtabmap + bags); since the
  move the Pi has been mostly idle. Prove it with a loaded mapping session of >= 1 h. Live check:
  journalctl -k --since today | grep -c 'failed to get tx report'

## Close-out (Recap)
- Mike merged all four of our roboclaw_driver PRs (#5 vy covariance, #3 TwistStamped opt-in, #4
  battery cal, #2 logic-battery fix) plus his own #6 (Lyrical build). Upstream main builds and runs
  on Jazzy; Stormy now runs it (branch local/stingray-v2) and passed bench + full-stack drive tests.
- Learned: upstream #3 is OPT-IN -- Stormy NEEDS use_stamped_cmd_vel: true or the driver ignores
  cmd_vel. The old preflight motor_driver.yaml had been silently cancelling the -1.525 V battery cal.
- Open / later: drop stash@{0} in roboclaw_driver (vy line, now upstream); maybe comment to Mike
  on the startup status-word warnings; local/stingray branch can retire once v2 has a few runs;
  WiFi loaded-run proof; wr_event_bag issue #1 and ldlidar_sl_ros2 issue #3 status not checked today.
- context.txt updated (RoboClaw driver block, EKF-fix reference, WiFi bypass status).
