# NOTES 2026-12-20 — Stormy: bad-pin Pi 5 board (...3edb) won't boot

Machine: AI session (Claude) on HankRearden. Continues
notes/NOTES-2026-12-19-stormy-wifi-dongle-swap.md. AUDACITY side: JHPHELAN/audacity
notes/NOTES-2026-12-20-nvme-not-detected.md. Incremental crash-guard note.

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

## User report (~12:35)
- The bad-pin board (8f731bd2058f3edb; dead pins 8/10 + dead FAN header) first refused to boot
  unless the fan (spliced to header pin 2 = 5 V, pin 30 = GND on 12-19) was disconnected; now
  it refuses to boot at all; red LED on ("trying").
- Stormy's NVMe (EN600, Stormy's whole OS) is fine: it boots/is seen on the good board
  (8998fe) with AUDACITY's SD -> Stormy's software is safe.
- Advice: stop powering the bad board with the fan splice attached; diagnose later bare (no
  stack, no fan, HDMI monitor for the bootloader diagnostic screen, watch green-LED flash code).

## Decision (~13:00): GOOD board (8998fe4546fdecc1) goes back to Stormy
- AUDACITY's new EN600 is DOA (USB-adapter test; see the audacity note) -> AUDACITY waits on its
  SD card; one working Pi 5 for two robots -> user: good board to Stormy.
- Plan: good board (with its own Active Cooler, plugged into its working FAN header) + Stormy's
  X1001 + Stormy's EN600 + 52Pi; AUDACITY's SD card OUT; RoboClaw DuPont 32/33/34 (uart4 works
  on any Pi 5); nothing on pins 2/30 (the spliced cooler stays with the bad board); Alfa in a
  blue port; Ethernet in. Expect: wlxUSB .66 (Alfa MAC), wlan0 static .96, eth0 = .71 (the Deco
  reservation for this board's eth0 MAC, made for AUDACITY on 12-19).

## Stormy reassembled on the GOOD board (~18:20) -- all works EXCEPT the amber beacons
- Up 1:39, serial 8998fe4546fdecc1, eth0 .71 (as predicted), wlxUSB .66.
- User: headlights, sound, wheels (RoboClaw on ttyAMA4!), lidar, camera all work. Indicators
  node shows "Beacon manual override OFF/ON". Power reaches the MOSFETs; wires triple-checked.
- Config (indicators.yaml, loaded via --params-file): headlights GPIO 17 = header pin 11,
  beacon GPIO 22 = header pin 15, both active-high direct IRLZ44N MOSFET; beacon blinks
  1.0 s on / 0.8 s off. (Node's built-in default beacon_pin is 27, but the yaml sets 22.)
  Neither pin was touched by the board swap (RoboClaw 32/33 = GPIO 12/13; fan internal).
- Kernel GPIO table (/sys/kernel/debug/gpio, read-only): GPIO17 "lg" out lo; GPIO22 "lg" OUT HI
  -> the node holds the beacon line and drives it high -> Pi side works; fault is downstream
  (pin 15 -> MOSFET gate wire, MOSFET, beacon supply, or the beacon LEDs).
- Asked the user to meter header pin 15 vs GND with override ON (expect 3.3 V blinking), then
  the MOSFET gate, then the beacon side.
- FIXED: beacon wiring corrected to header pin 15 (GPIO 22) -> beacons work.
- Stormy 40-pin header (good board): headlights 11 (GPIO 17), beacon 15 (GPIO 22), RoboClaw TX 32
  / RX 33 / GND 34 (+ whatever else was already on the header). Fan = the board's FAN socket.
  context.txt still describes the BAD board (serial ...3edb, fan on pins 2/30) -> fix at close.

## Pushed + context.txt (user OK, ~18:45)
- RoboClaw on ttyAMA4 PROVEN (wheels drive) -> pushed from Stormy: articubot_one exploration
  3e8592e..ce445c5; roboclaw_driver local/stingray-v2 cf2688e..b682aa6 (to the JHPHELAN fork
  origin, NOT upstream).
- Stormy fan (good board, own FAN socket): pwm1 75 = 3090 RPM at 57.6 C (auto); EXT5V 5.04 V,
  throttled 0x0.
- context.txt: Pi 5 block -> board 8998fe back on Stormy, bad board out of service, stack, LED
  states (X1001 ON / EN600 off = working), link-down causes, fan auto in its socket, 52Pi 5.04 V,
  header map (headlights 11, beacon 15, RoboClaw 32/33/34) + the debug/gpio check; RoboClaw
  "NOT YET DRIVEN" -> PROVEN + pushed commits; eth0 = .71 (Deco reservation on this board's MAC).
- AUDACITY now has NO Pi 5 (its context.txt still says board 8998fe + .54/.71) -> asked the user
  before editing it.

## Bench test of the bad board (8f731bd2058f3edb), ~19:30
- Bare board, official 27 W PSU, HDMI monitor, no fan/keyboard/mouse/SD: RED LED steady, no
  green at all, no HDMI picture (a healthy Pi 5 flashes green + shows the bootloader screen even
  with no SD). Power button press: no change.
- Last test: bootloader recovery SD (Raspberry Pi Imager -> Misc utility images -> Bootloader
  (Pi 5 family)) on a SPARE card. Success = rapid green flashing + green HDMI screen. If nothing
  -> the board is dead (hardware).
- RESULT: recovery SD did nothing (no green, no green screen) -> board 8f731bd2058f3edb is DEAD.
  History: dead pins 8/10 (before 12-14), dead FAN header (12-18), wouldn't boot with the fan
  spliced to pins 2/30, then not at all (12-20). AUDACITY needs a NEW Pi 5.
