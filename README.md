# ThinkPad X1 Yoga 3rd Gen (20LE) — OpenCore EFI (macOS Tahoe)

Working OpenCore 1.0.6 EFI for the **Lenovo ThinkPad X1 Yoga 3rd Gen (20LE)** running
**macOS Tahoe (26)**. Adapted from [felikafelix/Hackintosh-Thinkpad-T480s](https://github.com/felikafelix/Hackintosh-Thinkpad-T480s)
and re-derived against this unit's own live firmware (VBT, full ACPI dump, ALC285 codec) plus
the sibling X1 Carbon Gen 6 "Yoda-2" NM-B481 schematic.

## Hardware
| | |
|---|---|
| Model | ThinkPad X1 Yoga 3rd Gen (20LE) · SMBIOS `MacBookPro16,4` |
| CPU / iGPU | i7-8650U (Kaby Lake-R) · UHD 620 |
| Audio | Realtek ALC285 (layout-id 21) |
| Ethernet | Intel I219-LM |
| Wi-Fi / BT | Intel AX210 (itlwm + IntelBluetoothFirmware) |
| Thunderbolt | JHL6540 (Alpine Ridge 4C) on PCIe root port RP09 |
| Digitizer | Wacom USB pen + touch |

## ⚠️ Before you boot — generate your own SMBIOS
The `PlatformInfo/Generic` identity in `EFI/OC/config.plist` has been **redacted** to
placeholders. Booting with these will NOT work for iCloud/iMessage and MUST be replaced:

- `SystemSerialNumber` → `CHANGEME-SERIAL`
- `MLB` → `CHANGEME-MLB-BOARDSERIAL`
- `SystemUUID` → `00000000-0000-0000-0000-000000000000`
- `ROM` → `001122334455` (set to your onboard NIC MAC)

Generate a fresh valid set with [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS)
(pick `MacBookPro16,4`) and set `ROM` to your Ethernet MAC. **Never** reuse someone else's
serial/MLB — it gets both machines flagged on Apple's servers.

## Feature status & tuning
See **[docs/SUPPORT-HDMI-WIFI-AUDIO-SLEEP.md](docs/SUPPORT-HDMI-WIFI-AUDIO-SLEEP.md)** for the
full write-up. Highlights specific to this board:

- **HDMI** is *not* a native PCH port — iGPU DDI-B → **Alpine Ridge** DP-sink → **PS8407 (DP→HDMI)** →
  jack. External video is Thunderbolt-tunneled; the GPU-side connector is typed **DP**. Verify the
  connector busid in Hackintool post-boot.
- **Suspend**: stock firmware is **S0ix / Modern-Standby only** (no `_S3`). `SSDT-S3.aml` injects S3
  so macOS can sleep. Disable that one ACPI/Add entry if wake misbehaves.
- **Audio**: Tahoe dropped AppleHDA — apply the OCLP/MyKextInstaller AppleHDA patch post-install.
- **Wi-Fi**: itlwm + HeliPort (internet + outbound AirPlay). Full AirDrop/Continuity needs the
  legacy AirportItlwm + IOSkywalk root-patch route (breaks the SSV seal; not included here).

Install notes and the running change-log are in **[docs/README-X1Y3.md](docs/README-X1Y3.md)**.

## Credits
OpenCorePkg, Lilu, VirtualSMC, WhateverGreen, AppleALC, itlwm/IntelBluetoothFirmware
(OpenIntelWireless), VoodooPS2, YogaSMC, USBToolBox, and the felikafelix T480s project.
Kexts are third-party binaries redistributed under their respective licenses.

*Provided as-is. Hackintoshing risks your data — keep backups.*
