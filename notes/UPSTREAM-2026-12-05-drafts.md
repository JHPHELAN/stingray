# Upstream drafts — 2026-12-05 (Stingray / "Stormy")

Three write-ups for problems found on 2026-12-05 while chasing RTAB-Map mapping failures.
FILED 2026-12-05 (text below is exactly what was sent, credit line included):
  1. https://github.com/wimblerobotics/roboclaw_driver/pull/5   (branch JHPHELAN:fix/odom-vy-covariance)
  2. https://github.com/wimblerobotics/wr_event_bag/issues/1
  3. https://github.com/slgrobotics/ldlidar_sl_ros2/issues/3
Our local copies of all three fixes stay in place on the Pi until upstream merges or answers.

| # | Repo | Owner | Type | Local change |
|---|---|---|---|---|
| 1 | wimblerobotics/roboclaw_driver | Mike Wimble | Pull request from JHPHELAN fork | 1 line, src/roboclaw_driver_node.cpp |
| 2 | wimblerobotics/wr_event_bag | Mike Wimble | Issue (fix included) | camera_stills.py parameter declare |
| 3 | slgrobotics/ldlidar_sl_ros2 | Sergei | Issue | src/demo.cpp tolerance 5 -> 30 |

---

## 1. roboclaw_driver — PULL REQUEST

**Title:** Set vy twist covariance in published odometry (0 is read as "perfectly certain")

**Body:**

`publish_odometry()` sets `twist.covariance` for vx `[0]` and vyaw `[35]` but never sets vy `[7]`,
so vy is published with variance 0. Downstream filters read 0 as "infinitely certain", which isn't what
the driver means.

This bit us on Stingray (Pi 5, Jazzy, robot_localization EKF -> RTAB-Map):

- Our EKF did not fuse vy at all, so its vy variance grew without bound: from 1.0e9 to 2.7e9 over
  14 minutes, with pose y variance around 1e15.
- RTAB-Map copies the odometry twist covariance into a graph link whenever scan refinement of that
  link fails. 92 of 2,500 links in our map ended up with y information around 1e-9, meaning
  "unconstrained sideways". The optimizer slid those links sideways for free, and RTAB-Map's
  RGBD/OptimizeMaxError check then rejected every new loop closure, so continue-runs never fused and
  ghosted.

The robot_localization fix for a differential-drive robot is to fuse vy = 0 from wheel odometry. That
needs a sensible nonzero vy variance from the driver. With vy published at variance 0,
robot_localization clamps it to about 1e-9, which makes the links rigidly overconfident sideways
instead. This PR gives vy the same variance as vx:

```cpp
  odom_msg.twist.covariance[0] = velocity_cov;   // vx
  odom_msg.twist.covariance[7] = velocity_cov;   // vy
  odom_msg.twist.covariance[35] = velocity_cov;  // vyaw
```

Result, with `odom0_config` vy = true in the EKF: EKF vy variance equals vx variance, 0.046, and stays
flat. A fresh RTAB-Map map then had 0 degenerate links and accepted all its closures at the default
OptimizeMaxError of 3.0.

A possible follow-up is to make the velocity and position covariances ROS parameters instead of
`const` values. Happy to do that if you'd like it.

Tested on Stingray (RoboClaw 2x7A, firmware 4.2.8, Jazzy).

Credit where due: the diagnosis was worked out together with Claude (Anthropic's AI, via Claude Code)
on the robot. It gets partial credit, and partial blame for anything wrong here.

---

## 2. wr_event_bag — ISSUE

**Title:** camera_stills crashes on Jazzy when stills_topics is set ("expecting type 'BYTE_ARRAY'")

**Body:**

Thanks for wr_event_bag. We wired it onto Stingray: a continuous main bag of small topics plus the
event ring for the OAK-D. It already paid off: a 14.5-minute failed mapping drive was captured in a
118 MB main bag, and the analysis of that bag found our root cause.

One startup crash: with `stills_topics` set, `camera_stills` dies immediately on Jazzy:

```
rclpy.exceptions.InvalidParameterTypeException: Trying to set parameter 'topics' to
'['/oak/rgb/image_rect/compressed']' of type 'STRING_ARRAY', expecting type 'BYTE_ARRAY': topics
```

Cause: `declare_parameter('topics', [], strings)` passes a default of `[]` with a
STRING_ARRAY descriptor. rclpy infers the parameter type from the default value and ignores the
descriptor's type. An empty list infers as BYTE_ARRAY, so the launch-supplied string list is rejected.

Fix (tested on Jazzy, Pi 5): declare the type instead of a default.

```diff
-    from rcl_interfaces.msg import ParameterDescriptor, ParameterType
     import rclpy
     from rclpy.executors import ExternalShutdownException
     from rclpy.node import Node
+    from rclpy.parameter import Parameter
@@
-            strings = ParameterDescriptor(type=ParameterType.PARAMETER_STRING_ARRAY)
-            topics = list(self.declare_parameter('topics', [], strings).value or [])
+            topics = list(self.declare_parameter(
+                'topics', Parameter.Type.STRING_ARRAY).value or [])
```

When `topics` is unset, `.value` is None, so the existing `or []` keeps your "no topics configured"
warning path working.

One usage note from our first run, possibly worth a line in the README: if nobody fires
`/event_bag/save` or a trigger, the event folder holds an empty bag. We now fire one save at the end
of every run by habit.

Happy to open a PR instead if you prefer.

Credit where due: found and fixed together with Claude (Anthropic's AI, via Claude Code) on the robot.
It gets partial credit, and partial blame for anything wrong here.

---

## 3. ldlidar_sl_ros2 — ISSUE

**Title:** Constant-beam-count filter drops every revolution when motor speed drifts after startup (/scan goes silent)

**Body:**

Thanks for the updated LD19 driver. It's running on Stingray (Pi 5, Jazzy) and works well. One
failure mode bit us, plus one observation about timestamps.

**1. /scan goes completely silent after warm-up.** `beam_count` is averaged over the first 20
revolutions (about 2 s) and then fixed for the life of the process. Afterwards, any revolution with
`abs(n_points - beam_count) >= 5` is dropped, and the only sign is a WARN line. On our unit the
average locked at 501 during spin-up, then the motor settled to 506 raw points per revolution. That's
exactly 5 off, so every revolution was dropped. The `/scan` publisher existed, but no messages were
published, and RTAB-Map got no laser data.

```
[ldlidar_publisher]: LIDAR beam count: 506 (it should be around average 501)   (repeating)
```

Local workaround: widen the tolerance to `< 30` (about 6%). Accepted revolutions are resized to
`beam_count` anyway, so the cost of an off-by-a-few revolution is a trimmed or padded sliver, not a
lost scan. After that: /scan at 9.9 Hz, standard deviation 1.3 ms. Ideas for a real fix, your call:

- re-measure or keep a rolling average of `beam_count` instead of locking it once;
- make the tolerance a parameter;
- escalate to ERROR, or re-average, after N consecutive dropped revolutions, so a silent /scan is
  obvious.

**2. Scan timestamps are taken at publish, the END of the revolution.**
`ToLaserscanMessagePublish` stamps `header.stamp = node->now()` after the full revolution has been
collected. REP convention is the time of the first beam. You have a commented-out `TIME_SHIFT` line
at about line 432. This isn't a regression: the original ldrobotSensorTeam driver does the same. But
it shows up when turning. From a recorded RTAB-Map drive, binned by motion, neighbor-link scan
matching succeeded 94% of the time driving straight, but only 47% of the time while turning at
about 0.45 rad/s. That's roughly 2.6 degrees of misplacement per scan at that rate. We now turn slowly
while mapping (0.2 rad/s), but stamping at revolution start (now minus scan_time) would help everyone
using it for SLAM.

Happy to test any change on our LD19.

Credit where due: diagnosed together with Claude (Anthropic's AI, via Claude Code) on the robot,
including the bag analysis. It gets partial credit, and partial blame for anything wrong here.
