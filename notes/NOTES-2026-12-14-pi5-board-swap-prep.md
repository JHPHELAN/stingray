# NOTES 2026-12-14 — Stormy: Pi 5 board swap with AUDACITY (prep)

Machine: AI session (Claude) on HankRearden, stingray-repo window, ssh to the Pi. Most of the day
was AUDACITY work -- full detail in JHPHELAN/audacity notes/NOTES-2026-12-14-stage3-port.md.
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

## Startup state (07:45)
- stingray main 381506d, Pi stingray 381506d, Pi articubot_one exploration 3e8592e (= GitHub).
- MT7921AU dongle has NOT arrived yet. Pi up 1 min at 07:45, no ROS running.

## Why a board swap
- The spare Pi 5 (serial ...3edb, now on the AUDACITY bench) has BAD header pins 8 + 10
  (GPIO 14 TXD / 15 RXD) -- user, from prior testing. AUDACITY's OSR control board reaches the
  RoboClaws ONLY through pins 8/10 of a 40-pin ribbon; Stormy's RoboClaw is on 2 DuPont jumpers.
- PLAN (user): swap the bare Pi 5 boards. Stormy keeps its NVMe + 52Pi + X1001, gets the bad-pin
  board, and its RoboClaw moves to uart4-pi5 = GPIO 12/13 = pins 32 (TX) / 33 (RX) ->
  /dev/ttyAMA4. AUDACITY gets Stormy's good board (serial 8998fe4546fdecc1).
- Board-bound settings found: EEPROM (boot order), eth0 netplan MAC match, Deco reservations by
  MAC (Stormy .66 = the USB dongle, moves with Stormy; wlan0 fallback .96 = board MAC).
- Stormy's Pi 5 UART setting is the [pi5] section of /boot/firmware/config.txt (lines 60-63:
  dtoverlay=uart0-pi5, dtoverlay=uart1-pi5 (unused; pins 27/28 free), enable_uart=1) -> on the
  NVMe, travels with Stormy.

## Step 1 DONE: bench board EEPROM = Stormy's (BOOT_ORDER 0xf416, PCIE_PROBE=1, PSU 5000)
## Step 2 DONE (11:18-11:22): Stormy eth0 no longer MAC-pinned
- /etc/netplan/50-cloud-init.yaml: removed match (name + macaddress 2c:cf:67:96:ac:b2) and
  set-name; kept DNS 8.8.8.8/8.8.4.4, dhcp4/6, route-metric 600. Backup
  /etc/netplan/50-cloud-init.yaml.bak.2026-12-14T11-18-58. netplan apply rc=0; eth0 .73 kept.
- The apply re-associated the WiFi and the RTL8812BU WEDGED during the handshake (11:19:30
  "failed to get tx report from firmware" -> 4-way handshake timeout -> wpa_supplicant blames the
  key -> NM "need authentication"). wifi-watchdog reloaded rtw88_8822bu at 11:20:25 -> .66 back by
  11:22; gateway ping 0% loss. LESSON: `netplan apply` on Stormy can trigger a dongle wedge.

## Remaining swap steps (each with the user's OK)
3. Stormy: config.txt line 61 uart0-pi5 -> uart4-pi5; device_name "/dev/ttyAMA0" ->
   "/dev/ttyAMA4" in articubot_one robots/stingray/config/roboclaw.yaml line 11 AND
   roboclaw_driver config/motor_driver.yaml line 11 (keep identical).
4. User: shut both down, swap boards, move DuPont wires 8/10 -> 32/33.
5. User: swap Deco reservations (or update ssh config).
6. Test Stormy: NVMe boot, .66, RoboClaw preflight on /dev/ttyAMA4.
- Not on the same day as the MT7921AU dongle install.

## New DuPont pin assignment (user made new connectors, ~14:00)
- Verified from the Pi 5 base device tree (bcm2712-rpi-5-b.dtb, node rp1_uart4_12_13):
  pin_txd = gpio12 (bias-disable), pin_rxd = gpio13 (bias-pull-up).
- Stormy RoboClaw wiring, old -> new:
    GND  pin 6  -> pin 34 (GND)
    TXD  pin 8  (GPIO 14) -> pin 32 (GPIO 12, "PWM0") = Pi TX -> RoboClaw S1
    RXD  pin 10 (GPIO 15) -> pin 33 (GPIO 13, "PWM1") = Pi RX <- RoboClaw S2

## Stormy shutdown for the wiring look (~16:30) -- back up 16:32
- Booted NVMe (/dev/nvme0n1p2); eth0 192.168.68.73 by itself = name-based netplan PASSES a cold
  boot. throttled 0x0.
- OLD DONGLE ABSENT: no wlxUSB, no 0bda device; Genesys hub port 2 (4-2.2) empty (user had
  unplugged it while dissecting Stormy; plugged back ~17:10). wifi-watchdog
  16:34 reload -> "still dead" -> raised fallback wlan0 192.168.68.96 (routes metric 200/300);
  it keeps retrying the reload every ~5 min (harmless). .66 unreachable; ssh via .73 or .96.
- OAK-D shows as 03e7:2485 on bus 4 port 1 at 480M = its normal UNBOOTED id with no ROS running
  (becomes 03e7:f63b on the 5000M bus once depthai loads it).
- 17:00 user: Active Cooler, X1001 + EN600 NVMe and the MT7921AU WiFi dongles ARRIVED.
- After the swap the DHCP addresses will trade places with the boards (leases/reservations by
  MAC): Stormy eth0 likely .60 + wlan0 fallback .69; AUDACITY eth0 likely .73 + wlan0 .96.
- Dongle back 17:10: 0bda:b812 enumerated, watchdog "wlxUSB healthy again; lowering fallback
  wlan0" 17:10:58; wlxUSB .66 (metric 100) + eth0 .73 (600); wlan0 down again. Normal state.
- What moves where (decided ~17:20): Stormy's board has an Active Cooler -> it STAYS on that board
  (coolers are fitted with thermal pads + push pins; don't strip one) and goes to AUDACITY with
  it. The NEW Active Cooler goes on the bad-pin board before it goes into Stormy. Stormy's NVMe
  (X1001 + EN600 + 52Pi stack) moves WITH Stormy onto the bad-pin board = Stormy's whole
  software/maps/config. AUDACITY's new X1001 + EN600 goes under the good board; AUDACITY's OS +
  OSR code are on the SD card today -> copy SD -> NVMe later (the good board's EEPROM is already
  NVMe-first 0xf416).

## Step 3 DONE on Stormy (~17:30, user OK) -- takes effect at the next boot
- Backups: Stormy ~/claude-probe/swap-backup/{config.txt,roboclaw.yaml,motor_driver.yaml}.20261214.
- /boot/firmware/config.txt line 61: dtoverlay=uart0-pi5 -> dtoverlay=uart4-pi5 ([pi5] block now
  uart4-pi5, uart1-pi5, enable_uart=1). synced.
- device_name "/dev/ttyAMA0" -> "/dev/ttyAMA4" (line 11) in articubot_one
  robots/stingray/config/roboclaw.yaml AND roboclaw_driver config/motor_driver.yaml; cmp identical.
  Installed roboclaw.yaml is a symlink to src -> no rebuild.
- Only other ttyAMA0 mentions: roboclaw_driver README + node.cpp built-in default (unused, the
  yaml sets it) -- left alone.
- Committed locally on Stormy, NOT pushed: articubot_one exploration ce445c5; roboclaw_driver
  local/stingray-v2 b682aa6 (same message).
- UNTIL THE SWAP: Stormy must not drive on the old board (yaml now says ttyAMA4 while ttyAMA0 is
  still live on pins 8/10 until reboot).
- context.txt to update at close: preflight `ls -l /dev/ttyAMA0` + serial-getty@ttyAMA0 lines,
  RoboClaw device, board serials, cooler, pins 34/32/33.

## Step 4 IN PROGRESS (evening) -- stopped for the day
- User assembled the "Stormy sandwich": Stormy's X1001 + NVMe, the BAD-PIN Pi 5 (...3edb), the
  52Pi power board; mounted in Stormy. Tricky: 4x M2.5 x 5 mm male/female standoffs would have
  held the NVMe board in place while mounting (add to shopping lists).
- NOT YET: DuPont wires onto GPIO 34/32/33 (+ the other header connectors), rest of the wiring,
  power-up. Stormy is OFF. AUDACITY is disassembled (good board ...ecc1 out, no SD/NVMe work yet).
- AI lesson: I started probing the network for Stormy before the user said "done" -> user stopped
  it. Hardware steps take longer than they sound: wait for "done".

## CLOSE-OUT ~evening
### RECAP
1. Pi 5 board swap with AUDACITY decided (bad pins 8/10 on the spare board; Stormy's RoboClaw is
   on DuPont jumpers -> easy to move). Steps 1-3 done and verified; step 4 (physical) half done.
2. Board-bound settings handled: bench board EEPROM = Stormy's (0xf416, PCIE_PROBE, PSU 5000);
   eth0 netplan matched by name (cold boot verified 16:32); [pi5] config.txt block found (travels
   on the NVMe) and switched to uart4-pi5; both RoboClaw yamls -> /dev/ttyAMA4 (local commits
   articubot_one ce445c5, roboclaw_driver b682aa6 ON STORMY, NOT PUSHED).
3. netplan apply on Stormy re-associated WiFi and wedged the RTL8812BU once (watchdog recovered).
4. Arrived: Active Cooler, X1001 + EN600 (AUDACITY), MT7921AU dongle(s) (Stormy).
### NEXT SESSION
- Finish step 4: DuPont GND 34 / TX 32 / RX 33, remaining wiring, power up Stormy on Ethernet.
- Find Stormy (addresses follow the boards: probably eth0 .60, wlan0 fallback .69; wlxUSB .66 =
  dongle, unchanged); verify NVMe boot, serial 8f731bd2058f3edb, /dev/ttyAMA4, then RoboClaw
  preflight with the new device; push articubot_one ce445c5 + roboclaw_driver b682aa6.
- Deco reservations (step 5); update context.txt (RoboClaw device, preflight lines, board).
- Later: MT7921AU dongle on Stormy (separate session/step); AUDACITY good board + cooler + NVMe.
