# X1 Yoga 3rd (20LE) — HDMI / Wi-Fi(AirPlay) / Audio / Suspend support
Built 2026-08-26 from live hardware + the Yoda-2 (X1C6) schematic. See README-X1Y3.md.

## Evidence base (what was actually on this machine)
- **No stock X1 Yoga 3rd BIOS dump exists** on this laptop or on node.yaya.tech
  (that box is the X1 **Carbon** 6th, 20KH — holds only T460/T480/V15 dumps + its own
  coreboot.rom). The X1C6_Carbonara `.bin`/`.rom` dumps are all **Carbon Gen 6**, not this Yoga.
- **Schematic on disk = X1 Carbon Gen 6 "Yoda-2" NM-B481** (`~/Downloads/YODA-2 NM-B481 EX480.pdf`,
  88pp) — electrically the sibling of this Yoga board for display/audio/PM. No Yoga-specific
  schematic present; the Yoga HMM is in Trash (`tp_x1yoga 3rd Gen _hmm.pdf`, 104pp).
- Authoritative source used instead = **this unit's own live firmware**: VBT (6144 B from
  i915 debugfs), full ACPI dump (DSDT + 19 SSDTs), live i915 connector/DDI map, ALC285 codec.

## 1. HDMI  —  the important finding
Schematic sheets 3/29/30 prove the topology:
- iGPU **DDI-A (DDI1)** -> internal **eDP** panel.
- iGPU **DDI-B (DDIP1)** -> **Alpine Ridge DP-sink0** -> **PS8407 (DP->HDMI converter)** -> **HDMI jack**.
- iGPU **DDIP2** -> **Alpine Ridge DP-sink1** -> USB-C DP-alt.
=> The physical HDMI port is **not a native PCH DDI**. Every external display is tunneled
   through the **JHL6540 Thunderbolt/Alpine Ridge** controller. HDMI works in macOS only if
   Alpine Ridge is alive (native on SMBIOS MacBookPro16,4) AND the GPU-side connector is DP.

**Applied:** `framebuffer-con1-type` 0x00080000 (HDMI) -> **0x00040000 (DP)** — the GPU drives
DP into Alpine Ridge; the PS8407 does DP->HDMI downstream, invisible to the GPU. `enable-hdmi20`
kept. `SSDT-TB3-RP09` already remaps the TB root port (00:1d.0) — keep it enabled.

**To verify post-boot (needs macOS):** open **Hackintool -> Connectors**; read the real busid
for the DDI-B/AR connector and set `framebuffer-con1-busid` to match (current guess 0x04).
If HDMI still dark: (a) confirm Thunderbolt shows in System Info; (b) try boot-arg `-igfxtypec`;
(c) test con1-busid 0x05 and 0x06. Do NOT touch con0 (eDP) — that's the internal panel/boot path.

## 2. Wi-Fi + AirPlay  —  Intel AX210 (8086:2725)
- **AirPlay *to* a TV/receiver, and plain internet:** already work over **itlwm + HeliPort**
  (`Post-install/HeliPort-2.0.0-alpha.dmg`). No AWDL needed for outbound AirPlay.
- **AirDrop / AirPlay-Receiver / Handoff / Sidecar / Continuity** need **awdl0**, which itlwm
  does NOT provide. On Tahoe there is **no AirportItlwm build**, so full Continuity requires the
  legacy route ("Option A", post-install, breaks the seal):
  IOSkywalkFamily 1.2.0 + IO80211FamilyLegacy 1.0.0 + AMFIPass + **AirportItlwm (Ventura) 2.3.0**,
  Kernel/Block `com.apple.iokit.IOSkywalkFamily` (MinKernel 24.0.0), csr `03080000`,
  boot-arg `-amfipassbeta`, then OCLP-Mod "Intel Wi-Fi" root patch.
- **Bluetooth** (Continuity handoff trigger) already on 2.5.1 lshbluesky fork.
- Decision: stay on **itlwm (Option B)** unless you specifically need AirDrop/Continuity; then
  do Option A and expect to redo the root patch after every macOS update.

## 3. Audio  —  ALC285 (subsystem 0x17aa2259, live)
- `layout-id 21` set (good ALC285 default). Tahoe **removed AppleHDA**, so sound needs the
  post-install patch: run `Post-install/MyKextInstaller-1.9.zip` -> Download KDKs -> Install
  Kexts -> AppleHDA (AMFIPass already enabled). Or OCLP-Mod audio patch.
- If silent after the AppleHDA patch, try layouts in this order: **21 -> 3 -> 28 -> 13 -> 11**
  (change `layout-id` in DeviceProperties, or boot-arg `alcid=N`). Speaker=pin0x14,
  headset=pin0x21/0x19, int-mic=pin0x12 (matches codec dump).

## 4. Suspend  —  S3 injected (this is the key fix)
- Stock N25ET firmware is **Modern-Standby / S0ix only**: DSDT has `Name(SS3, Zero)` (static,
  never written) and **no `_S3` package**; FADT `LOW_POWER_S0_IDLE=1`. macOS can't do S0ix.
- **Applied:** `SSDT-S3.aml` injects `Scope(\){ Name(_S3, Package(){0x05,0x05,0,0}) }` (Sunrise
  Point-LP S3 SLP_TYP=5). Pairs with the existing GPRW->XPRW rename + `SSDT-GPRW` (instant-wake
  fix) and `SSDT-USBX`.
- **Test:** Apple menu -> Sleep, or close lid. Expect the power LED to breathe and a clean wake.
  **If wake black-screens / hangs:** disable this one ACPI/Add entry (set `Enabled=false` for
  `SSDT-S3.aml`, or delete `EFI/OC/ACPI/SSDT-S3.aml`) and you're back to the current behaviour;
  worst case force a power-off. Optionally also re-enable the parked `_WAK->ZWAK` / `_PTS->ZPTS`
  renames if wake is unstable.

## Reverting everything
Restore `EFI/OC/config.plist.bak-20260826-111402-hdmi-s3` over config.plist. That undoes both
the HDMI connector change and the SSDT-S3 registration (the .aml file is then just ignored).
