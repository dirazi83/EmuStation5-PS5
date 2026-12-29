<div align="center">

# 🎮 EmuStation5

### One native PS5 title for your whole retro library

**41 systems · USB or network share (SMB/NFS) · box covers & details · back to the same system after every game**

![Firmware](https://img.shields.io/badge/Firmware-13.60%20only-blue)
![Version](https://img.shields.io/badge/Version-0.1.0--beta.29-orange)
![Title ID](https://img.shields.io/badge/Title-PPSA99983-green)
![Price](https://img.shields.io/badge/Free-never%20sold-brightgreen)

![EmuStation5](screenshots/hero.svg)

![EmuStation5 home screen — PlayStation Portable](screenshots/home-psp.svg)

*Home screen preview in the app's real layout, using its emulator artwork. Every system gets its own full-screen background, controller and logo.*

[**⬇️ Download the .pkg from Releases**](https://github.com/dirazi83/EmuStation5-PS5/releases)

</div>

---

## What is EmuStation5?

EmuStation5 is a free, open-source homebrew front end for the PlayStation 5.
Install **one package** (`PPSA99983`) and browse, scrape and launch games for
41 classic systems from a TV interface built for the DualSense — no PC, no
second app, no copying your library to the console.

Your games stay where they already are: on a **USB drive** or a
**network share (SMB/NFS)**. EmuStation5 reads them in place.

## ✨ Features

| | |
|---|---|
| 🕹️ **41 systems** | PS1, PS2, PSP, NES, SNES, N64, GameCube, Wii, Dreamcast, Saturn, Genesis, Game Boy family, DS, 3DS, arcade and more |
| 📦 **One native .pkg** | Installs like any PS5 title — `EmuStation5-PPSA99983.pkg`, no folder-title setup |
| 🌐 **Network library** | Play straight from an SMB/NFS share or USB; setup wizard tests the share before scanning |
| 🖼️ **Covers & details** | Per-system box-art grid, favorites, last played, ScreenScraper + libretro scraping |
| ↩️ **Smart return** | Exit a game and you land back on the same system, same list |
| 🧙 **Setup wizard** | First-run guide creates your `ROMs/<system>/` folders and one shared `BIOS/` folder |
| ⌨️ **TV-first UI** | Full-screen console-style home, on-screen keyboard, settings, web dashboard |

## ⬇️ Install

> ⚠️ **Firmware 13.60 only** (tested). Do not update your console for this.
> You supply your own games and BIOS files — **no ROMs, no BIOS and no
> copyrighted artwork are included** in the package.

1. Jailbreak + load **kstuff** on FW 13.60.
2. Download **`EmuStation5-PPSA99983.pkg`** from
   [Releases](https://github.com/dirazi83/EmuStation5-PS5/releases)
   (1,116,148,789 bytes) and verify it:
   ```
   sha256  287bf995772aa5221111ce713e1f939cb833895009646ed0b3bc081e867a3643
   ```
3. Install it with **PKG Manager / DPI / etaHEN Toolbox**.
4. Launch **EmuStation5** and follow the setup wizard:
   pick USB or a network share, test it, let it create the folders,
   copy your games and BIOS files in, then scan.

Owner-verified working on FW 13.60, 2026-12-29.

## 🎛️ Controls

| Button | Action |
|---|---|
| ✕ Cross | Select / open |
| ○ Circle | Back |
| L1 / R1 | Page through games |
| L2 / R2 | Jump by letter |
| Touchpad | Menu (Settings · Scrape · Exit) |
| L1 + L2 + Touchpad | Exit app (confirm dialog) — landing in beta.30 |

In game, the exit combo depends on the emulator (see the in-app guide);
libretro-host cores use **hold Touchpad 1s**. In Porpoise,
L1 + L2 + Touchpad is quick save and stays that way.

## 📸 Screens

![EmuStation5 home screen — PlayStation](screenshots/home-ps1.svg)

![Emulator systems](screenshots/systems.svg)

41 systems, each with its own artwork — PlayStation, PlayStation 2, PSP, NES,
SNES, Nintendo 64, Dreamcast, Genesis, GameCube and more.

## 🙏 Credits

EmuStation5 stands on the work of the whole PS5 homebrew and emulation
community — every upstream emulator, core, library and tool is listed with
its repository link in **[CREDITS.md](CREDITS.md)**. Thank you to all of them.

This package includes non-commercial components (Snes9x, FBNeo,
Genesis Plus GX, PicoDrive, Opera), so EmuStation5 is **free and never sold**:
no sale, no paywall, no donation gate.

## ❓ FAQ

**Which firmware?** 13.60 only, tested. Other firmwares are not supported yet.

**Where do my games go?** USB or an SMB/NFS network share — the wizard
creates `ROMs/<system>/` folders and one `BIOS/` folder for all BIOS files.

**Are games or BIOS included?** No. Bring your own, legally obtained copies.

**Is it finished?** It's a beta (0.1.0-beta.29). 30 systems are owner-verified
starting a game; the rest are being tested one by one. Bug reports welcome
in [Issues](https://github.com/dirazi83/EmuStation5-PS5/issues).

## 📄 License

GPL-3.0-or-later for EmuStation5 code. Bundled components keep their own
licenses — see [CREDITS.md](CREDITS.md).

---

<div align="center">

Made by [Mohammed Habib](https://aldurazi.com) · Bahrain 🇧🇭

</div>
