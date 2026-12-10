# Research (as of 2026-12-10)

## Official support

- [Omarchy 4.5 release](https://phoronix.com/news/Omarchy-4.5-Released): Apple Silicon support for M1, M2, M3 and MacBook Neo; M4/M5/M6 "in development".
- [omarchy-mac-installer supported-models.json](https://github.com/omacom/omarchy-mac-installer/blob/main/scripts/supported-models.json) (changed 2026-12-09): M1–M3 + Neo stable, M4 edge/untested, M5 (`j815`) developer. Mac mini M6 (`j873g`) not listed.
- [Asahi Linux Progress Report 7.3](https://asahilinux.org/2026/11/progress-report-7-3/) (2026-11-07): M3 generally available; M4 Pro/Max and M5 boot to a TTY; M6 not mentioned.
- [Asahi M6 feature support](https://asahilinux.org/docs/platform/feature-support/m6/): installer "no", rest TBA.

## Aurora Silicon (Asahi-based fork)

- [supported-models-65.json](https://github.com/aurora-silicon/aurora-distributions/blob/main/keys/supported-models-65.json) (2026-11-16), on `j873g`: "experimental. aura has started Linux on it only from RAM, on the macOS 27.0 (26A428) firmware the installer's stub uses; this installer has not installed it."
- [aurora-installer releases](https://github.com/aurora-silicon/aurora-installer/releases): v0.1.0-alpha.27 (2026-11-30), nightly 2026-12-02.
- [Recovery README](https://github.com/aurora-silicon/aurora-installer/blob/main/macOS/Recovery/README.md): on M4 and newer, stage 1 loads `m1n1/boot-ctxr.bin` with a padded boot object; `kmutil configure-boot` needs `--compress`, never `--raw`, and can take up to 30 minutes.
- Loader: [aurora-silicon/aura](https://github.com/aurora-silicon/aura) (latest tag v1.0.0b20, 2026-12-06). Kernel: [aurora-silicon/linux](https://github.com/aurora-silicon/linux), device tree `arch/arm64/boot/dts/apple/t8152-j873g.dts`.

## Joshua Warren

- [Bringing Omarchy to my M6 Mac mini](https://joshuawarren.com/blog/bringing-omarchy-to-my-m6-mac-mini/) (2026-10-23): development bring-up via a USB proxy stage from a second machine; GPU-drawn desktop since 2026-10-22; Wi-Fi and Neural Engine not working; USB4/eGPU blocked.
- [Omarchy on a Mac mini M6](https://joshuawarren.com/blog/omarchy-on-a-mac-mini-m6) (2026-11-18, CC BY-SA): manual steps – aura at `v1.0.0b13`, aurora m1n1 fork at `017df95f8383`, kernel built with `LLVM=1`, Rust on, `CONFIG_ARM64_MTE` off, plus `CONFIG_CRYPTO_USER_API_HASH`, `CONFIG_CRYPTO_USER_API_SKCIPHER`, `CONFIG_KEY_DH_OPERATIONS`, `CONFIG_CRYPTO_ECB`, `CONFIG_DRM_ACCEL` = y; mandatory boot arg `apple_mailbox.ascwrap_v8_cpu_control=1`; root filesystem from the "Omarchy Apple silicon edge image"; copy kernel, DTB, initramfs and finally `boot.bin` into the ESP's `m1n1/` folder. Works: LAN, NVMe btrfs root, console, GPU probe, SSH. Missing in the post: image link, kernel tree link, build command, exact boot-policy commands. Possibly outdated versus the Aurora README (`boot-ctxr.bin`).
- [omarchy-egpu hosts/m6](https://github.com/joshuaswarren/omarchy-egpu/tree/main/hosts/m6) (last change 2026-10-29): "Do not install its modules on an M6 or copy its device tree."

## Recovery

- [Apple: revive or restore a Mac with Apple silicon](https://support.apple.com/en-us/108900): second Mac, USB-C data cable on the DFU port. Revive keeps data; restore erases the disk.
- No public report of DFU on an M6 Mac mini specifically.
