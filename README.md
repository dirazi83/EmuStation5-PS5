<div align="center">

# 🎮 EmuStation5

### One native PS5 title for your whole retro library

**41 systems · USB or network share (SMB/NFS) · box covers & details · back to the same system after every game**

![Firmware](https://img.shields.io/badge/Tested%20on-FW%2013.60-blue)
![Version](https://img.shields.io/badge/Version-0.1.0--beta.29-orange)
![Title ID](https://img.shields.io/badge/Title-PPSA99983-green)
![Price](https://img.shields.io/badge/Free-never%20sold-brightgreen)

![EmuStation5](screenshots/hero.svg)

![EmuStation5 home screen — PlayStation Portable](screenshots/home-psp.svg)

*Home screen preview in the app's real layout, using its emulator artwork. Every system gets its own full-screen background, controller and logo.*

[**⬇️ Download the .pkg from Releases**](https://github.com/dirazi83/EmuStation5-PS5/releases)

</div>

---

## 🧪 Tested on FW 13.60 — please test other firmwares!

EmuStation5 is **tested and working on firmware 13.60**.
It **may also work on other jailbroken firmwares**, but we have not tested
them yet — we need your help.

**Already on another jailbroken firmware? Please try it and tell us:**

1. Install the .pkg (steps below).
2. Open EmuStation5, add your games, start one game, exit back to the list.
3. Share your result in
   [Issues](https://github.com/dirazi83/EmuStation5-PS5/issues) — working or not.

Please include in your report:

- Your **firmware version** (for example 11.00, 12.02, 13.60)
- Your jailbreak / kstuff version
- What worked, what failed, and any error code (for example `CE-100096-6`)
- Which system/game you tried, and USB or network share

> ⚠️ **Do not update your console** just to try this. Stay on your
> jailbreakable firmware. Test only if you are already jailbroken.

Every report helps us build a real firmware compatibility list. Thank you! 🙏

## What is EmuStation5?

EmuStation5 is a free homebrew front end for the PlayStation 5.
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
| 🌍 **Web dashboard** | Manage storage, files, BIOS, scraping and settings from your phone or PC browser |
| ⌨️ **TV-first UI** | Full-screen console-style home, on-screen keyboard, settings |

---

# 📖 Easy user guide

## 1️⃣ Install

> You supply your own games and BIOS files — **no ROMs, no BIOS and no
> copyrighted artwork are included** in the package.

1. Jailbreak your PS5 and load **kstuff**.
2. Download **`EmuStation5-PPSA99983.pkg`** from
   [Releases](https://github.com/dirazi83/EmuStation5-PS5/releases)
   (1,116,148,789 bytes) and check it matches:
   ```
   sha256  287bf995772aa5221111ce713e1f939cb833895009646ed0b3bc081e867a3643
   ```
3. Install it with **PKG Manager / DPI / etaHEN Toolbox**
   (copy the .pkg to a USB drive, or send it to the console the way you
   normally install packages).
4. Launch **EmuStation5** from the home screen.

## 2️⃣ First start — setup wizard

The first time, the **setup wizard** opens. It takes about a minute:

1. Choose where your games live:
   - **USB drive**, or
   - **Network share** — SMB (Windows/macOS/NAS sharing) or NFS.
     The wizard can search your home network, or you can type the
     address yourself. It **tests the share first**, before scanning,
     so a wrong password or address is caught early.
2. Let the wizard **create the folders** for you. It only creates folders
   that are missing — it never deletes or overwrites your files:
   ```
   ROMs/
     nes/        <- your NES games
     snes/       <- your SNES games
     psx/        <- your PlayStation games
     psp/        <- your PSP games
     ... one folder per system (41 systems)
   BIOS/         <- ALL your BIOS files go in this one folder
   ```
3. Copy your games into the right `ROMs/<system>/` folders and your
   BIOS files into `BIOS/` (next step shows how).
4. Finish the wizard and let EmuStation5 **scan**. Your systems and
   games appear on the home screen.

You can run the wizard again any time: **Settings → Setup → Setup wizard**.

## 3️⃣ Add your games and BIOS files

**Games:** copy each game into its system folder, for example
`ROMs/psp/` for PSP games. Keep the original file names — good names
mean better cover matching when you scrape.

**BIOS:** some systems (PS1, PS2, Saturn, Sega CD, DS, GBA and others)
need BIOS files from your own consoles. Put **all BIOS files in the one
`BIOS/` folder** — do not rename them, emulators look for them by name.

Three easy ways to copy files in:

| Way | How |
|---|---|
| 💾 **USB** | Plug the drive into your PC, copy games/BIOS into the folders, plug it back into the PS5 |
| 🌐 **Network share** | Copy from your PC to the share as usual — EmuStation5 reads them in place, nothing to upload |
| 🌍 **Web dashboard** | Open the dashboard (next step), go to **Files**, open the `BIOS` folder, press **Upload** or drag & drop your BIOS files |

## 4️⃣ Web dashboard (webpage)

While EmuStation5 is open on the TV, it serves a webpage you can use
from your phone or PC on the same home network:

1. On the PS5, find your console IP:
   **Settings → Network → View Connection Status** (for example `192.168.1.50`).
2. On your phone/PC browser, open:
   ```
   http://<your-ps5-ip>:8550
   ```
   Example: `http://192.168.1.50:8550`
3. Type the **code shown on the TV** in EmuStation5 under
   **Settings → Web dashboard**.

From the dashboard you can:

- 📊 **Overview** — library counts and status
- 💾 **Storage** — add/remove SMB and NFS shares, create BIOS/ROMs folders
- 📁 **Files** — browse, **upload BIOS and games**, rename, move, delete
  (BIOS files ask twice before changing — they are protected)
- 🖼️ **Scrape** — sign in to ScreenScraper and download covers/details
- ⚙️ **Settings & emulator settings** — change options without the TV keyboard
- 📜 **Logs** — useful when reporting a problem in Issues

> 🔒 The dashboard is for your **home network only**. Never port-forward
> it to the internet.

## 5️⃣ Covers and game details (scraping)

1. Make a free account at
   [screenscraper.fr](https://www.screenscraper.fr/membreinscription.php).
2. In EmuStation5: **Settings → Scrape covers and details →
   ScreenScraper sign in** (or sign in on the web dashboard Scrape page).
   Each person uses their own account.
3. Start with **Test scrape 10 games** to see it work, then scrape one
   system or all systems. Only missing covers/details are downloaded,
   and an unfinished scrape can resume.

No account? Covers can still come from the free libretro database.

## 6️⃣ Play

1. Pick a system on the home screen — **✕** to open.
2. Browse the box-cover grid, **✕** to start a game.
3. **Square** marks a favorite. Favorites and Last Played are on the
   home screen too.
4. Exit the game (below) and you return to the **same system list**.

## 🎛️ Controls

| Button | Action |
|---|---|
| ✕ Cross | Select / open / start game |
| ○ Circle | Back |
| Square | Favorite |
| L1 / R1 | Page through games |
| L2 / R2 | Jump by letter |
| Touchpad | Menu (Settings · Scrape · Exit) |
| L1 + L2 + Touchpad | Exit app (confirm dialog) — landing in beta.30 |

**Exiting a game:** the combo depends on the emulator — EmuStation5 shows
a hint when the game starts. Libretro-host cores use **hold Touchpad 1s**.
In Porpoise (GameCube/Wii), L1 + L2 + Touchpad is quick save and stays
that way. When in doubt, the PS button → Close always works, and you
still return to EmuStation5.

**Exiting the app:** Touchpad menu → **Exit**. The
**L1 + L2 + Touchpad** shortcut arrives in beta.30.

## ❓ FAQ / troubleshooting

**Which firmware?** Tested on **13.60**. It may work on other jailbroken
firmwares — please test and share feedback in
[Issues](https://github.com/dirazi83/EmuStation5-PS5/issues).
Do not update your console for this.

**The app does not start / error CE-100096-6?** Make sure kstuff is
loaded, delete the tile, reinstall the .pkg, and report your firmware +
error code in Issues.

**A system shows no games?** Check the games are in the right
`ROMs/<system>/` folder, then re-run the scan / setup wizard
(Settings → Setup). For network shares, test the share in the wizard —
wrong address, user or password is the usual cause. SMB 1 is not
supported; use SMB 2/3 or NFS.

**A game does not start?** Some systems need BIOS files in `BIOS/`
with their original names. Also check the game file is not corrupted
and is in a format that emulator supports. Tell us the system, game
format, firmware and USB/network in Issues.

**Dashboard page does not open?** EmuStation5 must be open on the TV,
and your phone/PC must be on the same home network. Check the PS5 IP
again — it can change after a reboot.

**Are games or BIOS included?** No. Bring your own, legally obtained copies.

**Is it finished?** It's a beta (0.1.0-beta.29). 30 systems are
owner-verified starting a game on FW 13.60; the rest are being tested
one by one. Your feedback decides what gets fixed next.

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

## 📄 License

GPL-3.0-or-later for EmuStation5 code. Bundled components keep their own
licenses — see [CREDITS.md](CREDITS.md).

---

<div align="center">

Made by [Mohammed Habib](https://aldurazi.com) · Bahrain 🇧🇭

**Tested on FW 13.60 — tried another firmware?
[Share your feedback](https://github.com/dirazi83/EmuStation5-PS5/issues) 🙏**

</div>
