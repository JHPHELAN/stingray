# NOTES 2026-12-19 — Stormy: ssh fallback fix, WiFi dongle swap to the Alfa (MT7921AU)

Machine: AI session (Claude) on HankRearden, stingray-repo window, ssh to the Pi.
Continues notes/NOTES-2026-12-18-pi5-board-swap-nvme.md. AUDACITY side of the day:
JHPHELAN/audacity notes/NOTES-2026-12-19-pi5-nvme.md. Incremental crash-guard note.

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

## Addresses after the board swap
- Stormy eth0 = plain DHCP (192.168.68.69 since the 11:23 reboot; was .60), wlxUSB .66 (Deco
  reservation on the dongle MAC 90-DE-80-10-12-A6), wlan0 fallback = STATIC 192.168.68.96 set
  on Stormy (NM netplan-wlan0-H0bb1tH0l3, ipv4 manual) -> no Deco reservation needed; it is
  outside the Deco's reservable range (.50-.79) and never shows in the Deco client list.
  Verified by test: dongle + Ethernet unplugged -> ssh to .96 OK.
- HankRearden C:\Users\jhphe\.ssh\config line 18: `Host Stingray` fallback (used when
  ping-stingray.ps1 can't ping .66) HostName 192.168.68.97 -> 192.168.68.96 (user OK).

## Dongle swap: RTL8812BU -> Alfa "6E AX3000" (MediaTek MT7921AU, mt7921u) -- planning
- User has the Alfa in hand; asked to do the swap now while waiting for standoffs. Ethernet is
  connected (.69) = safety net for WiFi work.
- Read-only survey of what is tied to the old dongle:
  1. /etc/systemd/network/10-wlxUSB.link: [Match] MACAddress=90:de:80:10:12:a6 -> Name=wlxUSB.
  2. /usr/local/bin/wifi-watchdog.sh lines 2, 4, 26, 27, 29: rtw88_8822bu (module reload).
  3. Deco reservation .66 = old dongle MAC 90-DE-80-10-12-A6.
  Bound to the NAME wlxUSB only (no change needed): NM profile H0bb1tH0l3 (interface-name
  wlxUSB, no MAC lock, metric 100); ~/cyclonedds.xml NetworkInterface wlxUSB.
  No udev/modprobe/tmpfiles rules for the old dongle.
- mt7921u module + MT7961 firmware (WIFI_RAM_CODE_MT7961_1*, patch_mcu) present on 6.8.0-1062.
- Old dongle: 0bda:b812 on bus 4 (Genesys hub). Free port: black USB2 bus 2 port 2 (direct).

## Step 1: Alfa plugged in alongside the old dongle (~13:14) -- dropped off the bus
- User: LD19 + OAK-D unplugged (Stormy apart); Alfa in a black port via an EXTENSION cable,
  its LED on; the hub was unplugged while juggling wires and is now in the OTHER black port
  (now bus 2 port 2, dongle at 2-2.2). Blue ports empty. (Both fans running.)
- Checked over Ethernet: ssh -o HostKeyAlias=192.168.68.66 ubuntu@192.168.68.69 (.69's saved
  key is AUDACITY's SD).
- Kernel log (boot 11:23): [6636] usb 4-2 0e8d:7961 "MediaTek Wireless_Device" high-speed (480M);
  btusb hci1 came up with -110 timeouts; [6663] USB DISCONNECT, "mt7921u: probe of 4-2:1.3
  failed with error -5" (driver finished loading just as the device vanished); [6671-6673]
  "usb4-port2: attempt power cycle ... unable to enumerate". Not in lsusb since. throttled 0x0.
  [6725] hub re-enumerated on 2-2 with the old dongle (rtw88 fw 30.20.0); watchdog had raised
  wlan0 .96 twice during the juggling, lowered it 13:15:36; .66 back on the old dongle.
- Disconnect happened during the wire juggling -> first suspect a bumped plug / the extension
  cable, not the adapter.

## Step 1b: Alfa direct (L adapter, no extension) in the TOP black port, hub in the BOTTOM -- SAME FAILURE
- Now: hub = bus 4 port 2 (old dongle 4-2.2 wlxUSB .66, re-associated fine), Alfa = bus 2 port 2.
- [7591] Alfa enumerates 0e8d:7961 at 480M; Bluetooth hci1 setup with -110 timeouts again;
  [7617] (26 s later) "mt7921u: probe of 2-2:1.3 failed with error -5" + USB DISCONNECT at the
  same instant; re-enumeration fails "device not accepting address, error -62" x2 -> "unable to
  enumerate". throttled 0x0.
- REPRODUCIBLE and not the extension cable: the chip drops off USB when the WiFi driver probes
  (firmware load / RF power-up). Suspects: USB power at the WiFi power-up spike (Pi 5 USB budget
  1.6 A shared), the adapter itself, or mt7921u on kernel 6.8.0-1062-raspi.

## Step 1c: Alfa in the TOP BLUE (USB3) port -- SAME FAILURE at SuperSpeed
- [7850] usb 5-1 SuperSpeed 0e8d:7961; Bluetooth hci1 -110 timeouts (7854-7858); [7870-7903]
  "device not accepting address 2, error -62" x4 WHILE the WiFi probe was still running;
  [7903] "mt7921u: probe of 5-1:1.3 failed with error -5" + disconnect. No WiFi firmware
  version line ever printed (the WiFi side never got as far as firmware load).
- Pattern in all 3 tries: Bluetooth half (btusb + btmtk) times out (-110) -> the whole chip
  resets/drops -> WiFi probe -5. HYPOTHESIS: btusb's MediaTek command-timeout handling resets
  the shared chip and kills the WiFi probe. Stormy does NOT use the Alfa's Bluetooth (onboard
  BT = hci0 via hci_uart; btusb/btmtk loaded only for the Alfa, use count 0; no modprobe.d
  rules for btusb/mt79 today).
- Proposed test (asked the user): /etc/modprobe.d/blacklist-btusb-alfa.conf "blacklist btusb",
  modprobe -r btusb btmtk, replug the Alfa. Reversible: delete the file.
- DONE (user OK ~13:45): created /etc/modprobe.d/blacklist-btusb-alfa.conf (comment line +
  "blacklist btusb"); modprobe -r btusb btmtk OK. Remaining: hci_uart (onboard BT hci0), usbhid
  + logitech (the hub's wireless mouse = Logitech Unifying 2.4 GHz receiver, NOT Bluetooth).

## Step 1d: replug with btusb blocked -> ALFA WORKS (~13:55)
- [8599] usb 5-1 SuperSpeed 0e8d:7961 (after a burst of "not accepting address 81..87" = the
  chip still hung from the previous try, cleared by the replug); [8600] mt7921u HW/SW
  0x8a108a10, WM Firmware Version ____010000 Build 20240219111038; [8601] interface
  wlx00c0cabea31f (MAC 00:c0:ca:be:a3:1f, Alfa OUI), DOWN/idle as expected (NM profile only
  binds the name wlxUSB). btusb/btmtk NOT loaded. throttled 0x0.
- CONFIRMED: with btusb on the Alfa, the Bluetooth half's -110 timeouts reset the whole chip and
  the WiFi probe fails -5 (kernel 6.8.0-1062-raspi). Keep btusb blacklisted on Stormy.
- Next (asked the user): link file MAC -> 00:c0:ca:be:a3:1f; watchdog rtw88_8822bu -> mt7921u;
  Deco .66 reservation -> 00-C0-CA-BE-A3-1F; unplug the old dongle; reboot; verify .66.

## Step 2: switch-over edits DONE (user OK, 14:01)
- Backups: Stormy ~/claude-probe/swap-backup/{10-wlxUSB.link,wifi-watchdog.sh}.20261219.
- /etc/systemd/network/10-wlxUSB.link: line 1 comment -> "Rename the Alfa MT7921AU USB WiFi
  adapter (since 2026-12-19; was Realtek 88x2bu 90:de:80:10:12:a6) ..."; line 3 MACAddress
  90:de:80:10:12:a6 -> 00:c0:ca:be:a3:1f.
- /usr/local/bin/wifi-watchdog.sh: lines 2 + 4 comments; lines 26, 27, 29 rtw88_8822bu ->
  mt7921u (log text + modprobe -r / modprobe). bash -n OK, still 755 root.
- /etc/modprobe.d/blacklist-btusb-alfa.conf kept (permanent).
- User next: Deco .66 -> 00-C0-CA-BE-A3-1F, unplug old dongle, reboot.

## Step 3: SWITCHED -- Alfa is wlxUSB .66 (14:10)
- User: Deco "Stingray .66" reservation re-created on 00-C0-CA-BE-A3-1F; old RTL8812BU dongle
  unplugged (kept as fallback); rebooted ~14:07.
- After reboot: wlxUSB = 00:c0:ca:be:a3:1f, driver mt7921u, USB3 bus 5 port 1 at 5000M (blue
  port); 192.168.68.66; eth0 .69. Link: H0bb1tH0l3, 5240 MHz (ch 48, 80 MHz), -31 dBm,
  HE-MCS 11 NSS 2 = 1200.9 Mbit/s rx + tx (WiFi 6). btusb not loaded. Watchdog: no entries since
  boot (healthy). throttled 0x0.
- iperf3 Stormy wlxUSB <-> LinuxBox (wired) 10 s: upload 657 Mbit/s, download 754 Mbit/s, 0
  retransmits (old dongle: ~250 Mbit/s ceiling on USB2). Stormy on the bench near the Study Deco.
- USB now: Alfa in the TOP BLUE port (so the OAK-D and LD19 must share the other blue port /
  black ports when reassembled -- OAK-D needs a blue USB3 port); hub in a black port.

## CLOSE-OUT (~14:30)
### RECAP
1. Fan: cooler spliced to header pins 2 (5 V) + 30 (GND), always on (FAN header on this board
   is dead). Pins 32/33/34 stay reserved for the RoboClaw.
2. Addresses after the board swap: Stormy eth0 plain DHCP (.69 today); wlxUSB .66; wlan0
   fallback = STATIC .96 set on Stormy (not a Deco reservation; Deco can only reserve .50-.79).
   HankRearden ~/.ssh/config `Host Stingray` fallback .97 -> .96.
3. WiFi dongle swap DONE: Alfa MT7921AU (00:c0:ca:be:a3:1f, mt7921u) is wlxUSB .66 in a blue
   USB3 port; 1200 Mbit/s link, iperf3 657 up / 754 down Mbit/s (was ~250). Required fix:
   /etc/modprobe.d/blacklist-btusb-alfa.conf (btusb's Bluetooth timeouts reset the chip and
   killed the WiFi probe, every port). 10-wlxUSB.link + wifi-watchdog.sh switched to the Alfa;
   Deco .66 re-created on the Alfa MAC. Old RTL8812BU dongle retired (spare).
4. context.txt updated: board serial/stack/fan, RoboClaw ttyAMA4 + pins, WiFi adapter + btusb
   blacklist + watchdog, static .96 fallback, USB layout being redone, preflight ttyAMA4.
### LESSONS
- A combo WiFi+BT USB chip can be killed by its BLUETOOTH driver: if a WiFi adapter drops off
  USB right at the WiFi driver probe, look for btusb -110 timeouts first and try blacklisting
  btusb before blaming power/cables.
- The Deco names clients by remembered MAC (a board's MAC kept the label "AUDACITY") and can
  only reserve .50-.79; an address that never shows in its client list is probably static.
### NEXT (Stormy)
- Standoffs (arriving 12-19) -> full reassembly: OAK-D in the other BLUE port, LD19 black/hub.
- RoboClaw preflight on /dev/ttyAMA4, then push Stormy's local commits articubot_one ce445c5 +
  roboclaw_driver b682aa6. Full stack soak (OAK-D 5000M, /scan, odom) after reassembly.
- Watch the Alfa through a real mapping run (the old dongle wedged ~3x per 4 h): count
  "wifi-watchdog" journal lines afterwards.
