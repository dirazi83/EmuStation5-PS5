# EmuStation5

Free, open-source homebrew game front end for PlayStation 5.
One installed title `PPSA99983`, 41 systems, games from USB or a
network share (SMB/NFS), return to the same system after a game.

> **Firmware 13.60 only** (tested). Beta 0.1.0-beta.29.
> You supply your own games and BIOS files. No ROMs, no BIOS,
> no copyrighted artwork are included.

## Install
1. Jailbreak + kstuff on FW 13.60.
2. Download the clean public `EmuStation5-PPSA99983.pkg` from
   Releases and check its sha256:
   `287bf995772aa5221111ce713e1f939cb833895009646ed0b3bc081e867a3643`
   (1,116,148,789 bytes; no .pkg is stored in this repository.)
   Owner-verified working on FW 13.60, 2026-12-29.
3. Install with PKG Manager / DPI / etaHEN Toolbox.
4. Launch EmuStation5, follow the setup wizard (USB or network
   share, test before scan, one `BIOS/` folder for all BIOS).

## Controls
- Cross select, Circle back, L1/R1 page, L2/R2 letter jump
- Touchpad menu (Settings, Scrape, Exit)
- **L1 + L2 + Touchpad: exit app** (confirm dialog) — landing in
  next beta, owner TV test pending; do not claim until verified.
- In game: exit combo differs per emulator (see in-app guide);
  libretro hosts hold Touchpad 1s. Porpoise L1+L2+Touchpad = quick save.

## Screenshots
Fresh beta.29 captures are pending — see
[`screenshots/README.md`](screenshots/README.md). No screenshot is
published yet: the only verified real TV photo shows personal
console art and is withheld pending owner approval, and mockups
are never presented as screenshots.

## Credits
Full inventory: [CREDITS.md](CREDITS.md) —
every upstream emulator, core, library and tool with repo links.
EmuStation5 stands on their work; thank you to all of them.
Non-commercial cores (Snes9x, FBNeo, Genesis Plus GX, PicoDrive,
Opera): this package is free, never sold.

## License
GPL-3.0-or-later for EmuStation5 code; bundled components keep
their own licenses (see [CREDITS.md](CREDITS.md)).
