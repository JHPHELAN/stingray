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
- NEXT: bench test, Stormy high-centered on bench power (isolated driver preflight).
