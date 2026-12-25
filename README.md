# VW Golf Mk8 MIB3 (MOI3) CarPlay Instrument Cluster & Auto Start-Stop Off

> **Language:** English | [简体中文](README.zh-CN.md)

> **Looking for the source code, binaries, and full guides?**  
> **[Go to `blc1996/mib3-carplay-cluster` ->](https://github.com/blc1996/mib3-carplay-cluster)**  
> GitHub excludes forks from global search results, so this repository serves as a searchable landing page pointing directly to the active fork containing all source code, prebuilt `aarch64` binaries, documentation, and installation photos.

Bring **Apple CarPlay Apple Maps** directly into the **VW Digital Cockpit Pro** instrument cluster — plus an optional RAM-only **Auto Start-Stop default-OFF** module — on **Volkswagen Golf Mk8 (MQB Evo, GTI / R)** head units running **MIB3 (LG / MOI3)**, including **2024+ SFD2-locked** cars with **no GEM access**.

| Dual-Screen Night Mode | Instrument Cluster Close-Up |
| :---: | :---: |
| ![VW Golf Mk8 dual-screen Apple CarPlay night mode](https://raw.githubusercontent.com/blc1996/mib3-carplay-cluster/main/docs/images/golf8-dual-screen-night.jpg) | ![VW Golf Mk8 Digital Cockpit Pro CarPlay Apple Maps](https://raw.githubusercontent.com/blc1996/mib3-carplay-cluster/main/docs/images/golf8-cluster-night.jpg) |

## Overview

This project builds on [`aslaniar/mib3-carplay-cluster`](https://github.com/aslaniar/mib3-carplay-cluster) and adds full **VW Golf Mk8 / MQB Evo** support plus optional persistent startup via [`bolo9823/MIB3-LG-Toolbox`](https://github.com/bolo9823/MIB3-LG-Toolbox). Nothing in the CarPlay or navigation stack is modified on disk — the shim, sender, and supervisor run strictly in RAM (`/tmp` and `/dev/shm`).

## Tested Vehicle & Firmware

| Field | Value |
| --- | --- |
| Vehicle | 2024 US-spec VW Golf Mk8 GTI SE (MQB Evo, SFD2-locked, no GEM) |
| Head Unit | MIB3 (LG / MOI3) |
| Device Part Number | `5H0035877D` |
| Hardware / Software | HW `H67` / SW `1990` |
| Control Unit | HW `H49` / SW `2103` |
| Navigation Database | `22.12` |

## Key Features & Golf Mk8 Highlights

- **Golf Mk8 / MQB Evo networking fixes**: `eth0.3` (VLAN 3) & RSI endpoint auto-discovery, `SO_PRIORITY=3` (802.1Q PCP 3), `IPV6_MULTICAST_HOPS=255` (required for MQB Evo gateway multicast forwarding), 1 kHz monotonic ms RTP timestamps, PAT+PMT+PCR on every IDR, and steady **30 fps** streaming (`drop=0`).
- **Dynamic `AirPlayReceiverSession` offset discovery**: Runtime AArch64 instruction scanning locates `pairVerifySession` and `aesKey` struct offsets automatically instead of relying solely on hardcoded `MU0883` offsets.
- **Persistent RAM-only boot without GEM or SFD2 unlock**: Launches via `prework_btapp.sh` + `cluster_manager.py` with a safe-mode circuit breaker and an opt-out **`mib3shim.disable`** kill-switch on any FAT32 USB drive.
- **Optional Auto Start-Stop default-OFF**: Opt-in, RAM-only Java 8 agent (`startstop_off.jar`) that disables Start-Stop once per ignition cycle without patching disk `.jar` files or unlocking SFD2 (off unless explicitly copied to your USB drive).
- **Tuned safe area & cluster Always-Dark mode**: `VA2 = 416,56,448,336` clears both circular Digital Cockpit Pro gauges and top/bottom bars while preserving `classification=2`; `MIB3_SHIM_NIGHT=1` forces dark mode on the cluster map independently of the center screen.
- **Optional Steering-Wheel Voice Button (PTT) → Cycle Driving Mode**: Opt-in, RAM-only Java 8 agent (`ptt_mode.jar`) that remaps short-press Voice to cycle Driving Modes (`Comfort → Sport → Custom → Eco → Comfort`) without triggering native VW voice, while keeping long-press Siri intact.

## Quick Links (in `blc1996/mib3-carplay-cluster`)

| Document | English | 简体中文 |
| --- | --- | --- |
| Main Repository & Overview | [README.md](https://github.com/blc1996/mib3-carplay-cluster/blob/main/README.md) | [README.zh-CN.md](https://github.com/blc1996/mib3-carplay-cluster/blob/main/README.zh-CN.md) |
| Golf Mk8 Technical Guide & Install Photos | [docs/golf-mk8-guide.md](https://github.com/blc1996/mib3-carplay-cluster/blob/main/docs/golf-mk8-guide.md) | [docs/golf-mk8-guide.zh-CN.md](https://github.com/blc1996/mib3-carplay-cluster/blob/main/docs/golf-mk8-guide.zh-CN.md) |
| How It Works (Architecture & Injection) | [docs/how-it-works.md](https://github.com/blc1996/mib3-carplay-cluster/blob/main/docs/how-it-works.md) | [docs/how-it-works.zh-CN.md](https://github.com/blc1996/mib3-carplay-cluster/blob/main/docs/how-it-works.zh-CN.md) |
| Optional Auto Start-Stop Default-OFF | [contrib/startstop-off/README.md](https://github.com/blc1996/mib3-carplay-cluster/blob/main/contrib/startstop-off/README.md) | [contrib/startstop-off/README.zh-CN.md](https://github.com/blc1996/mib3-carplay-cluster/blob/main/contrib/startstop-off/README.zh-CN.md) |
| Optional PTT → Driving Mode Cycle | [contrib/ptt-mode/README.md](https://github.com/blc1996/mib3-carplay-cluster/blob/main/contrib/ptt-mode/README.md) | [contrib/ptt-mode/README.zh-CN.md](https://github.com/blc1996/mib3-carplay-cluster/blob/main/contrib/ptt-mode/README.zh-CN.md) |
| Mod Center Integration Scripts | [contrib/mib3-lg-toolbox/README.md](https://github.com/blc1996/mib3-carplay-cluster/blob/main/contrib/mib3-lg-toolbox/README.md) | [contrib/mib3-lg-toolbox/README.zh-CN.md](https://github.com/blc1996/mib3-carplay-cluster/blob/main/contrib/mib3-lg-toolbox/README.zh-CN.md) |

## Keywords

Volkswagen Golf Mk8 · MQB Evo · GTI · Golf R · MIB3 LG · MOI3 · Digital Cockpit Pro · Apple CarPlay · Apple Maps · Instrument Cluster · Alternate Screen · Always Dark · SFD2 · No GEM · `5H0035877D` · SW `1990` · Auto Start-Stop Off · Start-Stop Disable · Driving Mode · PTT · Voice Button

## Credits

- **[aslaniar/mib3-carplay-cluster](https://github.com/aslaniar/mib3-carplay-cluster)** — Upstream CarPlay cluster streaming project.
- **[bolo9823/MIB3-LG-Toolbox](https://github.com/bolo9823/MIB3-LG-Toolbox)** — MIT-licensed Mod Center base adapted for persistent boot integration.

No proprietary LG, VW, or Apple firmware, binaries, or SWDL payloads are redistributed in this repository or the linked fork.

## Disclaimer & License

**Install and use at your own risk.** This software is provided **AS IS**, without warranty of any kind, express or implied. It requires root privileges, injects code into the live `carplay` process via `ptrace`, and (when paired with `contrib/mib3-lg-toolbox/`) installs a boot hook onto the head unit. You assume all responsibility for head-unit stability, vehicle warranty, legal compliance, and safe driving.

The linked fork is licensed under **GPL-3.0-or-later**; `contrib/mib3-lg-toolbox/` integration scripts remain under the **MIT License**.
