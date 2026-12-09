# UPSTREAM drafts 2026-12-08

## slgrobotics/ldlidar_sl_ros2 issue #3 — reply to Sergei (DRAFT, not posted)

Thanks, Sergei, that was quick. Stingray now runs your unmodified master (1cd09d2), and both fixes
work here.

**Beam count.** We dropped our local LD19 alias and use `product_name: LDLiDAR_LD14P` with
`beam_count_tolerance: 30`. Startup reports `Average beam count: 504 (min: 504, max: 506,
n_samples: 20)`. `/scan` runs at 9.90 Hz with a 1.4 ms standard deviation, and no revolutions are
dropped. The min/max logging is a nice touch: it shows our unit warms up differently from run to
run (locked at 501 on 12-05, 504 today), which fits your head-RPM explanation.

**Timing.** The new fields look like Seggy's: `scan_time` 0.101 s, `time_increment` -0.000201 s.
We haven't driven with it yet. When we do, we'll re-run the straight-vs-turning scan-match
comparison and report back.

**do_filtering.** Your default change matters a lot for our LD19. We'd been running with
`do_filtering: true` (the old default). I ran a bench A/B today, robot stationary, 100 scans each:

| | finite | NaN | +Inf | bins NaN in every scan |
|--|--|--|--|--|
| `do_filtering: true` | 120 / 504 (24%) | 370 | 14 | 254 |
| `do_filtering: false` | 463 / 504 (92%) | 27 | 14 | 1 |

With the filter on, nothing beyond 1.86 m survived. It blanked 78% of the solid returns at
0.5–2 m and all of them at 2–3 m, across most of the circle. Those same bins were steady, finite
returns with the filter off. Mapping bags from 12-06 (older code, filter on) show the same
pattern: about half of each scan NaN, only 2–4% of beams past 2 m, and a 4–6 m maximum in a house
with a 10 m hallway. So `NearFilter`'s distance/confidence thresholds don't seem to match this
unit's intensities. We now run `do_filtering: false`.

Was that why you changed the default? If it's useful, a one-line README note that `NearFilter`
can blank valid LD19 returns might save the next person some trouble.

Fine to close from our side. Thanks again.

Credit as before: Claude (Anthropic's AI, via Claude Code) did the A/B measurement and bag
analysis on the robot.

## Email reply to Sergei — "Re: Frontier Exploration – Standalone ROS 2 Package" (DRAFT)

Hi Sergei,

Thank you for packaging the explorer, and for the kind words about how it compares with
mertgulerx's. It's done as you suggested:

https://github.com/JHPHELAN/frontier_exploration_jp

It's a public repo with the Apache 2.0 license (byte-identical to yours). There are three commits:
1. Your package imported unchanged from your bce9352, so the history shows exactly what you made.
2. Jazzy compatibility. Stormy is still on Jazzy, where nav2_simple_commander has no RunningTask
   or getTaskError(), goToPose() returns a bool, and rclpy.init() isn't a context manager.
   The node now detects which API is installed, so the same code should still run on Lyrical.
   Please confirm on Seggy when you get a chance; I could only test on Jazzy.
3. Ownership: copyright and maintainer changed to me, and a README "Tuning history" table that
   brings back the reasons behind the defaults. Your packaging is credited at the top.

On Stingray (Jazzy, Pi 5) it builds, your tests pass (flake8, pep257, copyright, frontier
selection), and it starts and stops cleanly in both dry-run and live mode. I haven't driven it
with Nav2 yet. Your seggy_sim.yaml and the Seggy example are still there, so you can clone it as
is, and you're welcome to remove your copy.

Also, thanks for the quick ldlidar_sl_ros2 fixes. The do_filtering finding (in issue #3) was an
eye-opener: we'd been mapping with about half of each scan blanked out.

Best regards,
Jim

(Claude, Anthropic's AI via Claude Code, did the Jazzy port and packaging work with me.)
