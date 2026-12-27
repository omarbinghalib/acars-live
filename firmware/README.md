# Unofficial RT-950 Pro build with marine DSC

Ferrite's development code at commit `c213f097` (after 0.9.18) plus `marine-dsc.patch`, which connects Ferrite's own marine DSC decoder: ships' calls and distress alerts on VHF channel 70 (156.525 MHz), into the radio's event log and over Bluetooth. It also has Ferrite's band scope over Bluetooth, which no release up to 0.9.18 has.

**Unofficial.** Not made, checked or supported by the Ferrite project: don't report its problems to them. It has been tested on a computer only, not on a radio. Don't rely on it for safety at sea.

Receive only: it listens in Ferrite's Pager mode, which never transmits. The rest of the radio transmits as Ferrite does.

Install `unofficial-rt950-marine.ffw` with Ferrite Console after a backup (Update, Advanced, with "Allow unsigned files" ticked). To go back, install the official Ferrite the same way.

Ferrite is under the [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0), and so is this build.

Required Notice: Copyright 2026 Alex Harvey (https://ferritefw.dev)
