# ThinkPad X1 Yoga 3rd (20LE) — macOS Tahoe OpenCore EFI

Adapted 2026-08-24 from felikafelix/Hackintosh-Thinkpad-T480s v9.0.1 (OpenCore 1.0.6, Tahoe 26.3).
Target: i7-8650U · UHD 620 · ALC285 · I219-LM · Intel AX210 · JHL6540 TB3 on RP09 · Wacom USB pen/touch.

## What changed vs the T480s EFI
- SSDT-TB3-RP05 → **SSDT-TB3-RP09** (TB root port is 00:1d.0 here); `_INI→XINI` patch base = `\_SB.PCI0.RP09`
- DeviceProperties TB paths `Pci(0x1C,0x4)` → `Pci(0x1D,0x0)`; model strings JHL6540 4C
- Audio `layout-id` 11 → **21** (ALC285). If no sound try 11, then 13 (change in DeviceProperties, or `alcid=N` boot-arg)
- Dropped SSDT-T480s-KBRD + `_Q1F` rename (T480s-specific Fn mapping; YogaSMC/BrightnessKeys cover it here)
- Dropped SSDT-INIT-GOOD (no-op on this DSDT — OINI lives in \_SB.PCI0 here)
- Sleep renames: kept the standard `GPRW→XPRW` + SSDT-GPRW; **disabled** the duplicate `GRPW→ZRPW` and the bare `_WAK/_PTS` renames. If sleep/wake misbehaves, try re-enabling those.
- VoodooI2C / VoodooI2CHID **disabled** (touch/pen is USB Wacom; trackpad+TrackPoint run over PS/2 via VoodooPS2)
- CPUFriend + CPUFriendDataProvider **disabled** (T480s i5 data) — regenerate for i7-8650U post-install
- SMBIOS MacBookPro16,4, fresh serial/MLB/UUID, ROM = onboard I219 MAC
- `-v` added to boot-args for the first boots; `ShowPicker`=true, timeout 10 s

## BIOS (F1 at boot)
Security: Secure Boot OFF · Security Chip OFF · Fingerprint OFF · Virtualization VT-x + VT-d ON · Always-On USB OFF
Config: Thunderbolt BIOS Assist ON · TB Security "No Security" · TrackPoint+TrackPad ON · SpeedStep + Hyper-Threading ON
Startup: UEFI/Legacy = Legacy First, CSM Yes (as in the T480s guide) — UEFI Only also works with OpenCore.

## Install
1. Plug this drive into a USB-C port (or USB-A via adapter if the picker can't see it), F12 → pick it.
2. OpenCore picker → "Recovery". Ethernet cable plugged in (Wi-Fi does not work in Recovery).
3. Disk Utility → select the **macOS** partition of this same drive → Erase as APFS, name "Macintosh HD".
4. Reinstall macOS Tahoe → target Macintosh HD. ~2 h, several reboots; always pick the "macOS Installer" entry.
5. After first login: this EFI is already on the drive's EFI partition — move the NVMe into the M.2 slot whenever you want; it boots the same way.

## Post-install checklist (in macOS)
- Remove `-v` from boot-args once stable.
- USB mapping: run USBToolBox (Windows) or use Hackintool; replace UTBDefault with your own UTBMap, then disable UTBDefault.
- CPUFriend: generate CPUFriendDataProvider for i7-8650U (CPUFriendFriend), re-enable both kexts.
- Audio: MyKextInstaller (OCLP-Mod AppleHDA patch) if ALC285 is silent after layout tests.
- Wi-Fi: HeliPort app for itlwm (AX210). For native menu-bar Wi-Fi/AirDrop follow the T480s "Option A" AirportItlwm + OCLP patch.
- iGPU/Tahoe: OCLP-Mod root patches per the T480s Tahoe guide; redo after every point update.
- YogaSMC app for Fn keys/fan; VoltageShift for undervolt; BetterDisplay for 2560×1440 HiDPI.
- Touch/pen: no driver expected. Disabled TB SSDT if USB-C misbehaves after sleep.

## Boot 2 — 2026-08-25 (keyboard dead on boot 1)
Target may be an **X1 Carbon 6th (20KH/20KG)** instead of the Yoga 3rd: same platform, TB3 also on RP09 (checked against tylernguyen/x1c6-hackintosh), so this EFI applies unchanged. Only real X1C6 difference is the trackpad (Synaptics/SMBus → VoodooRMI is nicer than VoodooPS2Trackpad, post-install).

Checked and found sane: DSDT `KBD` (PNP0303) has no `_STA`, every ACPI rename patch matches exactly one target (the `_STA` one hits only `EC`), VoodooPS2Controller 2.3.8 + Keyboard plugin enabled, `KeySupport=true` for the picker.

Changed on the drive (backup: `EFI/OC/config.plist.bak-20260825`):
- **VoodooInput** (VoodooPS2Controller plug-in) was disabled → enabled. VoodooPS2Trackpad/Mouse depend on it; without it they fail to link.
- `Misc/Debug/Target=67` → OpenCore now writes `opencore-<date>.txt` to the root of this EFI partition on every boot. Read it on Linux after the attempt.
- boot-args + `keepsyms=1 debug=0x100` (readable panic if one happens).

How to tell where the keyboard died:
- **OpenCore picker** (blue-grey icons screen): if arrows/Enter do nothing → firmware key input problem. Workaround: plug any USB keyboard, or just wait — after 10 s it auto-boots the default (Recovery). In BIOS, set Startup → UEFI/Legacy Boot = **UEFI Only**, CSM **No**, and re-try.
- **Installer** (Apple language picker): if the internal keyboard is dead but a USB keyboard works → VoodooPS2 didn't load; the `opencore-*.txt` log shows the kext injection lines ("Prelink injection VoodooPS2…"). Trackpad works via USB mouse meanwhile.
- **Nothing responds at all / frozen** → a hang, not a keyboard issue; photograph the last `-v` lines.

## 2026-08-26 — Wi-Fi / Bluetooth / USB tuned for X1 Yoga 3rd (20LE) on Tahoe

Boot logs from the night of 08-25/26 show the install went through (6× `autoinstall-msu`, then the
`-restore` phase, then normal boots of the installed system at 07:54/07:56/07:59 UTC). Backups of what
was changed: `EFI/OC/config.plist.bak-20260826`.

**Wi-Fi — Intel AX210 (8086:2725):** `itlwm.kext 2.3.0` stays. AirportItlwm has NO Tahoe build; the
only way to native menu-bar Wi-Fi is the Ventura AirportItlwm + OCLP-Mod root-patch route (Option A below).
On first login install **`Post-install/HeliPort-2.0.0-alpha.dmg`** (1.5.0 does not work on Tahoe),
add it to Login Items, join your network from its menu-bar icon. Wi-Fi does not work in Recovery.

**Bluetooth — AX210 BT (USB 8087:0032 on HS07):** replaced `IntelBluetoothFirmware.kext` +
`IntelBTPatcher.kext` 2.5.0 with **2.5.1 from github.com/lshbluesky/IntelBluetoothFirmware**
(upstream + "Add compatibility for macOS Tahoe 26" + "Fix Bluetooth LE devices for macOS Tahoe 26.5",
tested by the community on 26.5.2 / 26.6). `BlueToolFixup 2.7.2` kept. The two NVRAM keys the fix needs
(`bluetoothExternalDongleFailed=00`, `bluetoothInternalControllerInfo=00…00`) were already in config.plist.
- If BT turns itself off in a loop after an OS update: reset NVRAM from the picker, then cold boot
  (full power-off), which recovers the "BCM_4350C2 / Address NULL" state reported for 26.6 betas.
- If BLE keyboards/mice pair but never connect (`wait-for-phy` in Console): swap in
  `Post-install/IntelBTPatcher-if-lensman-datalen2-ALT.kext (folder)` (adds a fake LE Data Length Change event,
  IntelBluetoothFirmware issue #514).

**USB map:** `UTBMap.kext` is now a real map for this unit, built from the DSDT + lsusb on Linux and
tylernguyen's X1C6 SSDT-XHC1 (same board): HS01/SS01 right USB-A, HS02/SS02 left USB-A, HS03/HS04 the two
USB-C/TB3 ports (USB2 lanes), HS07 Bluetooth (Internal), HS08 camera, HS09 fingerprint, HS10 Wacom
pen+touch, SS03 SD reader; plus the JHL6540 xHCI (60:0:0 / 3c:00.0) with 2 HS + 2 SS USB-C ports.
`UTBDefault.kext` is now disabled. If USB-C storage stops working, re-enable UTBDefault and disable
UTBMap (the TB controller bus number may differ under macOS).

**Audio (ALC285, layout 21):** Tahoe removed AppleHDA — after login run
`Post-install/MyKextInstaller-1.9.zip` → Download KDKs → Install Kexts → AppleHDA (needs AMFIPass, already
enabled). Or OCLP-Mod (github.com/laobamac/OCLP-Mod, 770 MB — not staged) which also offers the audio patch.

**Option A later (native Wi-Fi menu, one-way AirDrop, Handoff):** T480s post-install guide
"Wireless Setup → Option A": IOSkywalkFamily 1.2.0 + IO80211FamilyLegacy 1.0.0 + AMFIPass +
AirportItlwm **Ventura** 2.3.0 in that order, block `com.apple.iokit.IOSkywalkFamily` (MinKernel 24.0.0),
csr `03080000`, boot-arg `-amfipassbeta`, then OCLP-Mod "Intel wireless" root patch. Breaks the system
seal: every macOS update = full installer + redo patches. Stay on Option B unless you need AirDrop.

Sources: perez987/Intel-AX210-on-Sonoma-Sequoia-Tahoe, OpenIntelWireless/itlwm#1062 & #1044,
OpenIntelWireless/IntelBluetoothFirmware#505 #513 #514, felikafelix T480s docs/post-install.md,
5T33Z0/OCLP4Hackintosh Kaby_Lake+.md, iatkos.uk 2026-07 AX210 article.
