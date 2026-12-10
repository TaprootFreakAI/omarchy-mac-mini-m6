# Plan

## 0. Prerequisites

- [ ] Confirm model: `sysctl hw.model` must print `Mac18,5` (board `j873g`). Any other value: stop.
- [ ] Record macOS version and build (`sw_vers`).
- [ ] Full backup, or confirm the Mac holds nothing worth keeping.
- [ ] Second Mac with Apple Configurator / Finder DFU support and a USB-C data cable. Practice a DFU *revive* once before touching boot policy.
- [ ] Wired Ethernet for the Mac mini (Wi-Fi does not work under Linux yet).

## 1. Route A – Aurora installer (preferred)

Guided, knows its own recovery steps, warns for `j873g`. Steps to be written from its README before running.

## 2. Route B – manual (fallback)

Joshua Warren's 2026-11-18 notes, filling the gaps (image, kernel tree, build, boot object) from Aurora sources.

## Risk points

1. Shrinking the macOS container (data loss possible).
2. `bputil` / `kmutil configure-boot` in paired 1TR recovery (an interrupted run or wrong default volume leaves the Mac booting the unfinished install).
3. Recovery images (encrypted images caused panics in Warren's bring-up).
