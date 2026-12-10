# Hardware (as of 2026-12-10)

Goal: let an agent work over SSH as far as possible. Items marked *unverified* have no source for the M6.

| # | Item | Purpose | Need | Source |
|---|---|---|---|---|
| 1 | Mac mini M6 (`Mac18,5`, `j873g`) | target | required | [Apple tech specs](https://support.apple.com/en-us/128108) |
| 2 | Second Mac, macOS 14+, ~60 GB free, internet | DFU revive/restore via Finder | required | [Apple 108900](https://support.apple.com/en-us/108900) |
| 3 | USB-C to USB-C data/charge cable (not Thunderbolt 3), direct, no hub | DFU | required | [Apple 108900](https://support.apple.com/en-us/108900) |
| 4 | Ethernet cable into the built-in port | network under Linux (Wi-Fi not working) | required | [Warren 2026-11-18](https://joshuawarren.com/blog/omarchy-on-a-mac-mini-m6) |
| 5 | IP KVM, chosen: PiKVM V4 Plus (HTTP API, HID can be disconnected by API) + HDMI cable + USB-C cable | remote screen and keyboard, incl. recoveryOS | required for remote operation; startup options on HDMI *unverified* for M6 | [Geerling 2026-06-05](https://www.jeffgeerling.com/blog/2026/i-tested-every-ip-kvm/), [PiKVM EDID](https://docs.pikvm.org/edid/) |
| 6 | Monitor with HDMI | fallback if the KVM shows nothing during boot | recommended | – |
| 7 | USB-C keyboard (or USB-A + adapter) | local fallback console | recommended | – |
| 8 | Smart plug, chosen: Shelly, Swiss type J (local HTTP API) | power-cycle remotely; with "Start up when power is connected: Always" a cold boot without a hand | required for remote operation | [Apple 125517](https://support.apple.com/125517) |
| 9 | Button pusher, chosen: SwitchBot Bot + SwitchBot Hub Mini (API); stand that lifts the Mac mini | hold the power button for 1TR / DFU | required for remote operation, *unverified*; button position on M6 not documented by Apple | [GL.iNet docs](https://docs.gl-inet.com/kvm/en/user_guide/gl-rm1/console_guide/) |

Not needed: USB stick, external disk, HDMI capture card (the KVM covers it), Apple Configurator (Finder does DFU).

DFU port: "Mac mini introduced in 2025 or later: the middle USB-C port when you're facing the back" ([Apple 120694](https://support.apple.com/en-us/120694)).

## Steps that need a human hand

1. Enter 1TR: hold the power button from a cold boot. No software path ([Asahi security docs](https://asahilinux.org/docs/platform/security/), [Apple Platform Security](https://support.apple.com/guide/security/startup-disk-security-policy-control-sec7d92dc49f/web)).
2. In 1TR: `bputil` / `kmutil configure-boot --compress` with the owner password (typeable through the KVM if 1TR shows on HDMI).
3. DFU: unplug power, hold the button, plug power in. `macvdmtool dfu` is unreliable on M4 and newer ([macvdmtool#21](https://github.com/AsahiLinux/macvdmtool/issues/21)).
4. Back to macOS: hold the button at startup and pick the volume.
5. One-time setup of KVM and cables.

After installation, kernel and stage-2 updates do not need 1TR.
