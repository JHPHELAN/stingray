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
