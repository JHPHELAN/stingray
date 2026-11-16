# NOTES 2026-11-15 — RTAB-Map continue FAILED to re-localize (ghosted): discarded via keeper restore; diagnosed the hallway SKEW as a junction hinge (under-constraint)

Machine: AI session on the Stingray Pi (Opus 4.8 via Claude), robot UP the whole session
(battery 14.28 V, healthy). Picks up from the 2026-11-05 multi-session expand. This session:
a continue-run went bad (no re-localization, duplicated walls); we discarded it cleanly and
used rtabmap-databaseViewer + direct db queries to find the ROOT CAUSE of the hallway skew.

## SESSION ROUTINES — do these EVERY session (carry this block forward)
### OPEN — "Read, Recall, Pull"
1. READ: .github/copilot-instructions.md AND context.txt (both canonical in THIS repo root).
2. RECALL: read the NEWEST notes/NOTES-YYYY-MM-DD-*.md BY DATE, state back where we left off,
   wait for the user to confirm. Skills are Pi-local (/home/ubuntu/.copilot/skills).
3. PULL: git pull --ff-only on the repo(s) you'll touch (stingray main; articubot_one exploration).
   NO cross-machine AI memory — orientation travels ONLY through committed files + Pi skills.
### CLOSE — "Recap, Remember, Push"
1. RECAP what changed and what was learned.
2. REMEMBER: write a NEW notes/NOTES-*.md AND update context.txt. Carry THIS block forward.
   context.txt = STABLE facts only; day-to-day activity belongs in NOTES-, NOT context.txt.
3. PUSH (notes/context -> JHPHELAN/stingray main; robot code -> JHPHELAN/articubot_one exploration).
   Session-state copies are DRAFTS only — unpushed = invisible next time.

## What happened — a continue-run ghosted
User resumed the EXPAND exercise (delete_db_on_start:=false continue). The run FAILED to
re-localize onto the saved map and produced DUPLICATED walls (a second, offset copy of the
world). User did NOT want to keep this imperfect session and worried that Ctrl-C would save it.

## Finding 1 — a bad continue-session is ALREADY in the db before you Ctrl-C; the UNDO is the keeper
RTAB-Map writes nodes to LTM AS IT RUNS, not only at shutdown. The live ~/.ros/rtabmap.db had
already grown 574 MB -> ~1.12 GB during the bad run. So Ctrl-C-vs-kill is IRRELEVANT — the bad
session is on disk regardless. The clean UNDO is to DISCARD the whole live db and restore a
known-good keeper:
  1. stop rtabmap (pkill -f 'rtabmap.launch.py'; then pkill -f 'rtabmap_slam/rtabmap'); confirm dead.
  2. rm ~/.ros/rtabmap.db (+ any -wal/-shm sidecars).
  3. cp ~/rtabmap-final-20261105-215835.db ~/.ros/rtabmap.db
  4. verify: sqlite3 ... "pragma integrity_check;" = ok; cmp against the keeper = IDENTICAL.
Done this session: restored byte-identical to the 215835 keeper. rtabmap-info confirms we are
back exactly at the 11-05 state: Maps 4/4 [0(298),1(1),2(175),3(234)], LTM 2073 / WM 708,
GlobalClosure 226, LocalSpaceClosure 227. The bad ~1.12 GB db was deleted (user's call).
All four earlier keepers untouched.

## Finding 2 — the hallway SKEW is a JUNCTION HINGE (under-constraint), proven from the db Link table
User's real question: the saved map already had the hallway kinked at an angle off the study,
and hoped a re-run would "snap to" / straighten it. It won't — and now we know exactly why.
First red herring: in databaseViewer Graph View the one node sitting OUTSIDE the house (node
1326, map 2, weight 0, optimized xyz ~1.18,4.09) looked like a bad loop closure. The db says
otherwise: node 1326's ONLY links are ordinary NEIGHBOR (odometry) links to 1323 and 1327 plus
a gravity self-constraint (link type 9). NO loop closures touch it. It is just a tiny 3-node
odometry spur that poked outside and came back — harmless, nothing to delete.
Real cause — loop-closure connectivity BY SESSION (Link table joined to Node.map_id;
map 0 = 11-01 base study, 2 = Run A study, 3 = Run B hallway):
  study block is WELDED: maps 0<->2 share ~92 global + ~176 local-space closures.
  hallway (map 3) hangs off that block by a THREAD: only ~8 global closures to the study
    (4 each way, map 2<->3), ZERO local-space cross-session, and NOTHING to the base study (0).
    Internally the hallway is fine (59 global + 88 local closures within map 3).
So the hallway is pinned to the house at essentially ONE spot (the junction) and is otherwise
cantilevered out on odometry + weak corridor scan-matching -> free to PIVOT about that junction
to a skewed angle. This is the classic bare-corridor under-constraint, now quantified. It also
matches the viewer: wall THICK at the junction (nodes/closures clustered) and NARROWING toward
the front of the house (fewer constraints, swinging free).

## Finding 3 — therefore: nothing to fix OFFLINE; straightening needs a CORRECTIVE DRIVE
The defect is MISSING closures, not a bad link. databaseViewer cannot invent closures the sensor
data doesn't support, so there is no offline snip/re-optimize that straightens this. And a
re-run does NOT passively "snap" a skewed map straight: g2o already converged; it needs NEW
constraints. A re-run that FAILS to re-localize (like today's) only adds a ghost.

## Finding 4 — why today's run ghosted (re-localization failure, a PROCEDURE issue, not corruption)
Camera was fine (image live in Rviz2), so not a blind OAK-D. A continue-run must catch a
cross-session loop closure to lock onto the old map BEFORE you drive; if you move into new area
before it locks, the new session floats in OFFSET = duplicated walls. The fix is the start ritual:
begin AT THE DOCK (densest-closure spot) and CONFIRM re-localization before moving.

## >>> NEXT SESSION <<< — a deliberate CORRECTIVE HALLWAY drive (to pin the angle)
Same continue recipe (delete_db_on_start:=false, localization:=false, g2o args), BUT:
  1. Start physically AT THE DOCK. In a spare terminal run:
       ros2 topic echo /rtabmap/info --field loop_closure_id
     Do NOT move until it goes NONZERO (locked onto the old map). (Or watch rtabmap_viz links.)
  2. Drive SLOWLY into the hallway HUGGING ONE WALL so the LiDAR holds both walls and the camera
     keeps features in view. NO open-space spinning (Run B's diagonal-advance + spins added the
     rotation uncertainty that skewed it).
  3. Go to the FAR end and COME BACK, re-observing the junction + study from the far side. The
     return CLOSES A LOOP so g2o can distribute the hallway's error and pin its angle. (Out-and-back
     through the SAME corridor is weaker than a true circuit, but far better than a one-way venture.)
  4. Optional --Grid/RangeMax 5.0 to tame open-hallway ray-trace streaks.
  5. Finalize: Ctrl-C rtabmap, copy ~/.ros/rtabmap.db to a new timestamped keeper.
SAFETY NET: if it ghosts again, restore ~/.ros/rtabmap.db from ~/rtabmap-final-20261105-215835.db
(Finding 1 recipe). Verify with a Link-table connectivity re-check: after a good corrective drive
the map-3<->study closure counts should rise well above the current ~8 global / 0 local-space.

## Context.txt corrections made this session
- SETSCREW: user corrected the record — the right-wheel setscrew was NEVER confirmed loose; the
  "loose setscrew" was a HYPOTHESIS that was checked and DISPROVEN (wheel found TIGHT). The
  "circling around the right wheel" is intermittent, never root-caused, and resolved on its own.
  Rewrote the context.txt block so it no longer asserts the setscrew "worked loose 2x"; kept the
  standing odom-lies warning as a conditional precaution and the 10-28 Loctite as precautionary.
- MULTI-SESSION: added the re-localize-BEFORE-moving confirmation (loop_closure_id nonzero), the
  "won't snap straight" fact, the one-way-venture -> junction-hinge/skew lesson + close-a-loop fix,
  "nothing to fix offline when closures are missing," and the UNDO-via-keeper restore recipe.

## Scratch left on the Pi (not in git)
  ~/rtabmap-fixtest.db  = scratch copy opened in databaseViewer (delete anytime).
  Live ~/.ros/rtabmap.db = restored 708-WM keeper, UNTOUCHED, ready for the next continue.

## OUTCOME (same session) — the CORRECTIVE DRIVE WORKED, hallway squared up and KEPT
User then ran the corrective drive from the dock exactly as planned (re-localized at the dock
first, then slow wall-hugging drive out the hallway and BACK, turning only a few degrees at a
time; closures appeared infrequently while inching/turning, which is normal). Result:
  - Hallway geometry SQUARED UP (the skew/hinge is gone). Front west/north walls still a little
    THICK = expected far-end residual (least-constrained point, where the robot turned).
  - New session landed as map 4 (547 WM nodes). WM 708 -> 1255, LTM 2073 -> 4129,
    GlobalClosure 226 -> 260, LocalSpaceClosure 227 -> 328. Maps 5/5 [0(298),1(1),2(175),3(234),4(547)].
  - THE FIX, quantified (Link table): the old hallway (map 3) was tied to the house by only ~8
    global + 0 local-space cross-session closures (one hinge at the junction). The corrective
    session (map 4) added to that same hallway 28 global + 68 local-space closures ALONG its
    length, and anchored itself in the study (map4<->map2: 20 global/36 local; map4<->map0:
    6 global/30 local). So the hallway is now cross-braced, not hinged. This is the mechanism of
    the straighten: close a loop back to the dense dock/study and the new session's closures
    redistribute the corridor error.
  - KEPT this time (vs. the discarded ghost run): snapshotted ~/rtabmap-final-20261115-174307.db
    (1.13 GB, integrity ok) = NEW BEST MAP, supersedes the 11-05 keeper. Live ~/.ros/rtabmap.db
    left in place for the next continue.
  - Exported a PNG of this map: /home/ubuntu/rtabmap-final-20261115-174307.png (native 399x169)
    plus /home/ubuntu/rtabmap-final-20261115-174307_4x.png (upscaled view), and the grid
    /home/ubuntu/rtabmap-final-20261115-174307.pgm + .yaml. Standard "export a map PNG" recipe
    (rtabmap-export --map, then ImageMagick convert .pgm -> .png) added to context.txt.

## Finding 5 — shutdown: launch's 5 s SIGINT->SIGTERM timeout is too short for a big db (save still OK)
On Ctrl-C, rtabmap logged "Saving database..." + "2D occupancy grid map saved" but took >5 s, so
launch escalated SIGINT->SIGTERM ("failed to terminate... escalating", process died exit -15).
This is NOT corruption: SQLite commits are atomic, and verification after showed integrity_check
= ok, no -wal/-shm sidecars, and the full map 4 session present. Lesson: after a SIGTERM-escalated
finalize, VERIFY before trusting the db (sqlite3 integrity_check + rtabmap-info "Maps in graph")
— then snapshot the keeper. (Optional future nicety: Ctrl-C the rtabmap node directly, or raise the
launch SIGINT timeout, to avoid the scary-looking escalation.)

## Parked (carry)
- Right-wheel "circling": intermittent, NOT the setscrew (never loose), never root-caused, resolved
  on its own; did not recur this session. Diagnose LIVE if it returns.
- Grid/RangeMax cap (5.0) to tame hallway ray-trace streaks — optional cosmetic.
- PR #4 roboclaw_driver: ball on Mike to merge; nothing blocked locally.
- keepout: use alias launchkeepout for house nav; stingln bare otherwise.
- wifi v2 limitations to report to Mike (passive=associated-AP only; zero-dBm glitch), from 10-26.
- ros2-testing -> stable ros2 channel migration still TODO (context.txt).

## Commits this session
- stingray main: this note + context.txt (setscrew correction + multi-session re-localize/under-
  constraint/undo-via-keeper lessons). No robot-code changes. Committed locally as a crash guard;
  PUSH pending user OK (robot kept up for a possible corrective drive).
