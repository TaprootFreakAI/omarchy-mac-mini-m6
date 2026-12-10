# Plan

Target: the agent works without anyone at the Mac mini, after a one-time hardware setup. Wiring: [wiring.html](wiring.html). Parts: [hardware.md](hardware.md).

## 0. One-time setup (owner)

- [ ] Check where the M6 power button sits (Apple does not document it; on the M4 it is underneath).
- [ ] Buy and wire the parts as in `wiring.html`: IP KVM (PiKVM V4 Plus), smart plug (Shelly, Swiss type J), SwitchBot Bot + Hub Mini on the power button, stand, cables.
- [ ] USB-C data cable (not Thunderbolt 3) from the middle rear USB-C port (DFU port) to the second Mac.
- [ ] Ethernet for Mac mini, KVM and second Mac.
- [ ] Shelly and SwitchBot Hub on Wi-Fi; second Mac reachable over SSH; access credentials handed to the agent (stored encrypted).

## 1. Day-one tests (agent, before any change to the system)

1. Startup options and recoveryOS visible on HDMI through the KVM, keyboard works there.
2. SwitchBot Bot holds the power button long enough to reach "Loading startup options".
3. DFU revive driven remotely: KVM USB disconnected via API, power off, button held, power on, revive from the second Mac.

Any failure: that step needs a human hand; record it in `log/`.

## 2. Preparation (agent)

- [ ] `sysctl hw.model` must print `Mac18,5` (board `j873g`). Any other value: stop.
- [ ] Record `sw_vers`.
- [ ] macOS setup assistant through the KVM, FileVault off, Remote Login on.

## 3. Route A – Aurora installer (preferred)

Guided alpha, warns for `j873g`, knows its own recovery steps. Steps written from its README before running.

## 4. Route B – manual (fallback)

Joshua Warren's 2026-11-18 notes; gaps (image, kernel tree, build, boot object) filled from Aurora sources.

## Risk points

1. Shrinking the macOS container (data loss possible; the Mac holds no data).
2. `bputil` / `kmutil configure-boot --compress` in paired 1TR recovery (an interrupted run or wrong default volume leaves the Mac booting the unfinished install).
3. Recovery images (encrypted images caused panics in Warren's bring-up).
