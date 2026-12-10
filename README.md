# Omarchy on a Mac mini M6

A public log of an attempt to run [Omarchy](https://omarchy.org) (Arch Linux + Hyprland) natively on an Apple **Mac mini M6, 32 GB RAM**, next to macOS.

Everything we try is recorded here: research, decisions, exact commands, output, failures and recovery steps.

## Status

| Date | State |
|---|---|
| 2026-12-10 | Research done; no reproducible install path exists yet. Hardware for remote operation chosen ([hardware](docs/hardware.md), [wiring](docs/wiring.html)). Next: buy and wire, then day-one tests. |

## Why this is hard

- Omarchy 4.5 (Nov 2026) officially supports Apple Silicon M1–M3 and MacBook Neo only. The official installer refuses M6.
- Upstream Asahi Linux lists the M6 installer as "no".
- The only public notes for an M6 Mac mini are a hand-written bring-up by Joshua Warren and an alpha installer from Aurora Silicon that has started Linux on this board only from RAM.

Details: [docs/research.md](docs/research.md).

## Layout

- `docs/research.md` – sources and what they verify, as of the date given
- `docs/plan.md` – planned route, prerequisites and risk points
- `docs/hardware.md` – parts list with sources
- `docs/wiring.html` – wiring diagram for remote operation
- `log/` – one file per working session, with commands and output

## Warning

Following any of this can leave the Mac unable to boot until it is revived via DFU from a second Mac. Back up first. Nothing here is a supported procedure.

## License

Text: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Scripts: MIT.
