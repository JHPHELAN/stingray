# NOTES 2026-12-18 — Stormy: Pi 5 board swap, step 4 (NVMe won't boot)

Machine: AI session (Claude) on HankRearden, stingray-repo window, ssh to the Pi.
Continues notes/NOTES-2026-12-14-pi5-board-swap-prep.md. Incremental crash-guard note.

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
- stingray main 214bf13 = GitHub; audacity main f921d57 = GitHub (no pull needed).

## Stormy sandwich assembled, NVMe NOT seen
- Stormy = bad-pin Pi 5 (...3edb) + 52Pi power board + X1001 + EN600 NVMe (Stormy's software).
- Boot screen: SPACE -> 6 (NVME) -> "failed to open device 'nvme'". Stormy has no SD card.
- X1001 power LED is OFF (the X1001 does have one).
- AUDACITY's SD card boots fine in Stormy: eth0 192.168.68.60, wlan0 192.168.68.69 (as predicted:
  addresses follow the board MAC).
- Read-only check over ssh ubuntu@192.168.68.69 (SD boot):
  serial 8f731bd2058f3edb (the bad-pin board, correct).
  EEPROM OK: BOOT_ORDER=0xf416, PCIE_PROBE=1, PSU_MAX_CURRENT=5000, BOOT_UART=1; bootloader
  2025/12/08.
  lspci: only the internal RP1 bus. lsblk: only mmcblk0 (no nvme0n1).
  dmesg: external PCIe connector (brcm-pcie 1000110000.pcie) "link down".
- CONCLUSION: settings are right; the NVMe is not connected electrically (LED off + link down) ->
  ribbon (FPC) seating / orientation at the Pi or X1001 end.

## FIXED: Stormy boots from the NVMe (~14:35)
- User fix: used the SPARE ribbon from the new X1001 kit (it ships with 2) AND restacked: 52Pi
  now on the BOTTOM, X1001/NVMe on TOP. X1001 blue LED now lit.
- ip a: eth0 192.168.68.60 (follows the board MAC, as predicted), wlxUSB .66 (dongle), wlan0 down
  (normal: fallback only).
- Read-only check (ssh .66, no ROS running): serial 8f731bd2058f3edb, root /dev/nvme0n1p2,
  external PCIe "link up, 5.0 GT/s PCIe x1". config.txt [pi5] = uart4-pi5, uart1-pi5,
  enable_uart=1. /dev/ttyAMA4 EXISTS (= 1f00040000.serial = uart4). Both RoboClaw yamls line 11
  "/dev/ttyAMA4". throttled=0x0.
- /dev/ttyAMA0 STILL exists (1f00030000.serial = uart0 on GPIO 14/15 = the dead pins 8/10), even
  with uart0-pi5 removed -- apparently enabled by enable_uart=1 / the base DT. Harmless: nothing
  wired there, serial-getty@ttyAMA0 and @ttyAMA4 both inactive.
- WATCH: temp 72.5-73.6 C idle 8 min after boot (load ~1, no ROS). Kernel shows NO fan device
  (no cooling_fan hwmon, no thermal cooling_device) -> asked the user to check the new Active
  Cooler spins / its cable is in the FAN header. No earlier Stormy temp baseline in the notes.

## Fan (new Active Cooler on the bad-pin board) -- NOT spinning
- User: cable firmly in the FAN header, fan turns freely by finger, but does not run.
- CAUSE #1 (software, FIXED): Ubuntu's bcm2712-rpi-5-b.dtb has cooling_fan AND rp1 pwm@9c000
  status "disabled"; config.txt never enabled them -> no pwm-fan driver at all. Stormy's OLD
  board almost certainly never ran its fan under Linux either (same config.txt on the NVMe).
- FIX (user OK ~14:50): /boot/firmware/config.txt new line 64 `dtparam=cooling_fan=on` in the
  [pi5] block (after enable_uart=1, before [all]). Backup ~/claude-probe/swap-backup/
  config.txt.20261218. Rebooted.
- After reboot (14:56): DT fan okay, pwm@9c000 okay; modules pwm_rp1 + pwm_fan loaded; hwmon3
  pwmfan; cooling_device0 pwm-fan state 3/4; trips 50 / 60 / 67.5 / 75 C (110 C critical);
  pwm-3 (cooling_fan) enabled, period 41566 ns, duty 28525 ns, inverse = pwm1 175 (~69%).
  BUT fan1_input = 0 RPM and the user sees it stopped at 71.9 C -> Linux commands it, fan does
  not respond -> fan / plug / header suspected (hardware).
- User plugged AUDACITY's Active Cooler into Stormy's FAN header: also did NOT run.
- Full-speed test (15:00, user OK): pwm1 175 -> 255 (debug pwm duty 41565/41566 ns), fan1_input 0
  RPM for all 10 s; restored 175. Temp 69.2 C.
- CONCLUSION: the bad-pin board's FAN HEADER is dead too (2 coolers, 0 RPM at full; a 4-wire fan
  normally runs full with PWM floating, so likely no 5 V on the header). Without a fan Stormy
  idles ~70 C and would throttle under mapping load.
- Proposed workaround: power the cooler from the 40-pin header 5 V (pin 2/4) + GND (6/9/14/20;
  34 is now RoboClaw GND) via a JST-SH adapter/splice = always full speed. Pi 5 fan header
  pinout believed 1 = +5 V, 3 = GND (verify before splicing). Asked the user whether the old
  board's fan ever spun (config never enabled it).

## Fan rewired by the user (12-18 evening / 12-19 morning) -- RUNS
- Cooler lead spliced (DuPont - 20 ga wire - solder + heat shrink - the cooler's hair-fine
  wires) to the 40-pin header: +5 V = pin 2, GND = pin 30. Fan runs always-on at full speed (no
  speed control; tach not connected).
- Stormy 40-pin header now: RoboClaw GND 34 / TX 32 / RX 33; fan 5 V 2 / GND 30.
- Standoffs: 480-pc M2/M2.5/M3 standoff assortment (Amazon) arriving 12-19, same price as 10
  from McMaster. Full Stormy assembly deferred until they arrive.

## CLOSE-OUT (12-19 morning, before switching to AUDACITY)
### RECAP
1. Stormy boots from its NVMe on the bad-pin board (...3edb). Fix = the spare ribbon from the
   new X1001 kit + restack (52Pi bottom, X1001/NVMe top). eth0 .60 (follows the board),
   wlxUSB .66 (follows the dongle).
2. uart4 works: /dev/ttyAMA4 present; both RoboClaw yamls already say ttyAMA4. (ttyAMA0 =
   uart0 on the dead pins 8/10 still exists; harmless, nothing wired, no getty.)
3. Fan: config.txt [pi5] line 64 dtparam=cooling_fan=on added; the fan driver now loads
   (Stormy's fan was never driven by Linux before, even on the old board). This board's FAN
   HEADER is dead (2 coolers, 0 RPM at full command) -> cooler wired to header pins 2 (5 V) and
   30 (GND), always on.
### NEXT (Stormy)
- Finish the DuPont wiring + assembly once the standoffs arrive.
- RoboClaw preflight on /dev/ttyAMA4; then push Stormy's articubot_one ce445c5 + roboclaw_driver
  b682aa6; Deco reservations (step 5); update context.txt (RoboClaw device + pins 32/33/34,
  preflight lines, board serial, fan header dead + cooling_fan dtparam + fan on pins 2/30).
