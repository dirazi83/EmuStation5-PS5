# EmuStation5 — Credits

Date: 2026-12-29, for beta 0.1.0-beta.29. This is a credits and
licence inventory, **not legal advice**. Every upstream emulator,
core, library and tool we know of is listed with its repository
link where one was recorded; where no link was recorded the URL
cell says so rather than guessing. Known gaps and conflicts are
kept visible in the checklist at the end — they are being worked
through before a public .pkg release, and components with unknown
provenance are not knowingly shipped publicly.

EmuStation5 is free and never sold. It includes non-commercial
components (Snes9x, FBNeo, Genesis Plus GX, PicoDrive, Opera),
so it must stay free: no sale, paywall or donation gate.

No ROMs, BIOS files, copyrighted artwork, or secrets are included
in this repository. You supply your own games and BIOS files.

## Count summary

| Bucket | Count |
|---|---|
| Dashboard Thank-you page rows | 39 |
| Emulator ports in shipped title (NOTICE folder list) | 17 |
| Libretro-host cores in title (NOTICE folder list) | 19 |
| RetroArch engine + staged `cores/*.so` | 1 engine + **33–35 cores, pins unknown** |
| Download Center catalog rows | 6 (1 not elsewhere: PSXS5) |
| Non-commercial components named in NOTICE/README | 5 (Snes9x, FBNeo, Genesis Plus GX, PicoDrive, Opera) + likely NC staged cores/themes |
| Known unknown-provenance binaries | PS5SXHelper.elf, stellaPS5 pin, staged cores, ES-DE themes, system/ data |

Overlap note: ports + host cores + engine = 37 shipped emulator
components; the dashboard credits page covers most of them plus Kenney + LUAp0rt
(39 rows), but omits several non-emulator credits in §5–§7 below.

---

## 1. Engine

| Project | Upstream (verbatim) | URL | Licence (source) | Pin |
|---|---|---|---|---|
| RetroArch for PS5 (root `eboot.bin`, ex-PPSA99169, + cores/assets/shaders/overlays/info/picker/webui/forwarder) | Mihawk, `mihawk-99/PS5_RetroArch`; RetroArch itself | https://github.com/mihawk-99/PS5_RetroArch | GPL-3.0 (RetroArch GPLv3) | `7268510`, release `v4.0.0-beta-4`, + EmuStation5 patches `retroarch/patches/` |
| RetroArch assets (ozone/xmb/rgui) | `libretro/retroarch-assets` | https://github.com/libretro/retroarch-assets (slug in NOTICE) | CC BY 4.0 unless folder states otherwise | **unknown** |
| Shaders / overlays (296 MiB) / sounds | not named per-set in sources | — (not in sources) | own licences; some CC BY-NC reported for menu sounds — verify | **unknown** |
| `licenses/` in title (227 files) | from engine tree | — | various | audit vs shipped set required |

### 1a. RetroArch staged cores — GAP (biggest unknown)

33–35 staged `cores/*.so` (console licence inventory: 35 `.so`), taken from the
port's published release (`PS5_REUSE_STAGED_CORES`), **not compiled,
per-core pins unknown**, each own licence incl. non-commercial
MAME/FBNeo/Snes9x/Genesis Plus GX/PicoDrive-class; `mame_libretro.so`
alone 336 MiB (LICENSING-INVENTORY §B). `the launch routing code` names these routed
RetroArch core ids (no upstream slug/licence in source for the staged
builds): stella, fceumm, snes9x, genesis_plus_gx, picodrive, mgba,
mupen64plus_next, desmume, melondsds, fbneo, mame, swanstation,
mednafen_psx_hw, ppsspp, dolphin, mednafen_saturn, flycast,
mednafen_pce, prosystem, a5200, handy, virtualjaguar, azahar,
mednafen_wswan, mednafen_ngp, mednafen_vb, opera, puae, dosbox_pure,
vice_x64sc, scummvm, mednafen_pcfx, neocd, pokemini (34 ids).
Note mGBA, Mupen64Plus-Next, melonDS, MAME, Beetle PSX HW, Beetle
Saturn appear **only** here — no the dashboard credits page row, no pin, no licence
recorded. Options per licence licence inventory: rebuild each from source, trim to
routed cores, or drop duplicates of host cores/ports. Do not ship
unknown-provenance cores publicly.

Also in the launch routing code, not shipped in title: Mupen64Plus PS5
(PPSA99064, shelf-open only, "its source was not found") — no upstream,
no licence; credit/ship status to decide, do not bundle on unknown terms.

## 2. Emulator ports in title (17, built from source + our patches)

Source duty each row: upstream at pin + `<port>/patches/` + build
script/workflow, licence texts in package.

| Port (systems) | Upstream slug | URL | Licence | Pin |
|---|---|---|---|---|
| PS5SX2 (PS2; PCSX2 base) | `Swordpdf/PS5SX2` | https://github.com/Swordpdf/PS5SX2 | GPL-3.0-or-later | `6ca7271e`; **PS5SXHelper.elf copied from PPSA99203, provenance unknown — blocker** |
| SwanStationPS5 (PS1) | `darkxex/SwanStationPS5` | https://github.com/darkxex/SwanStationPS5 | GPL-3.0-or-later (credits/NOTICE); the launch routing code says GPL-3.0 | `0a97ead8` (1.6.6) |
| PSP5 (PSP; PPSSPP v1.20.4 `fa50bb1`) | `tsuramatsu1/psp5` | https://github.com/tsuramatsu1/psp5 | GPL-3.0-or-later; PPSSPP GPL-2.0-or-later base — verify combined | `d7e15a03` |
| snes9xPS5 (SNES; Snes9x) | `MisterTemaki/snes9xPS5` | https://github.com/MisterTemaki/snes9xPS5 | PS5 layer MIT; **Snes9x non-commercial** | `92904f17` (2.11) |
| FBNeo PS5 (Arcade/Neo Geo; FBNeo) | `MisterTemaki/fbneo-ps5` | https://github.com/MisterTemaki/fbneo-ps5 | PS5 layer MIT; **FBNeo non-commercial** (no selling/profit/donation requests; source changes public) | `eecf6bba` (2.4) |
| Genesis Plus GX PS5 (MS/Genesis/GG/Sega CD) | `MisterTemaki/genplusgxPS5` | https://github.com/MisterTemaki/genplusgxPS5 | Port MIT; **Genesis Plus GX non-commercial** (+LGPL/BSD/CC0 parts). ⚠️ the launch routing code comment wrongly says "GPL-compatible core"; the dashboard credits page says only "Genesis Plus GX licence" — fix both to say non-commercial | `4565dace` (2.2.2) |
| Beetle PCE PS5 (PC Engine; Mednafen) | `MisterTemaki/beetlepcePS5` | https://github.com/MisterTemaki/beetlepcePS5 | Port MIT; Beetle PCE/Mednafen GPL-2.0-or-later | `df83e9d1` (1.1.1) |
| stellaPS5 (Atari 2600; Stella) | `MisterTemaki/stellaPS5` | https://github.com/MisterTemaki/stellaPS5 | the dashboard credits page GPL-3.0; licence inventory: Stella GPL-2.0 family, verify only/or-later — **conflict to resolve at pin** | **unknown** (`STELLA_REVISION` env, no README in branch) — pin blocker |
| PSGopher (N64; gopher64) | `Press5elect/PSGopher` | https://github.com/Press5elect/PSGopher | GPL-3.0-or-later | `d122736b`; PS5_Vulkan `7f492b4`, Crux2 `d47b51b`, Rust `nightly-2026-11-29` |
| PSFlyCast (Dreamcast; Flycast) | `Press5elect/PSFlycast` | https://github.com/Press5elect/PSFlycast | GPL-2.0-or-later | `846009b8` (v1.4.3) |
| YmirPS5 (Saturn; Ymir) | `Wamphyre/YmirPS5` | https://github.com/Wamphyre/YmirPS5 | GPL-3.0 (verify or-later) | `f16be339` |
| Porpoise (GameCube/Wii; Dolphin) | `elripalda/Porpoise-Dolphin-Emulator-for-PS5` | https://github.com/elripalda/Porpoise-Dolphin-Emulator-for-PS5 | GPL-3.0; Dolphin GPL-2.0-or-later base. Licence inventory shortens slug to `elripalda/Porpoise` — use full the dashboard credits page slug | `db5b439` (v5.0) |
| OGBox (Xbox; hakuX per the launch routing code) | `Press5elect/OGBox` | https://github.com/Press5elect/OGBox | GPL-3.0-or-later | `69690c78` (1.1.3) |
| TrinityX360 (Xbox 360; Xenia Canary base) | `grzegorz2047/TrinityX360` | https://github.com/grzegorz2047/TrinityX360 | GPL-3.0 and MIT mixed per-file (the dashboard credits page says only GPL-3.0) | `250366b7` (v1.0.9) + release files |
| GBCXY (GB/GBC; mGBA 0.10.5 per the launch routing code) | `Yahballon/PS5GBCX` | https://github.com/Yahballon/PS5GBCX | GPL-3.0; fonts/buttons/sounds from Porpoise pin — asset provenance note required | `66188f43` (v2.0.0) |
| pNES5 (NES; folder remains, NES now routes to FCEUmm) | `ITSeniy/pNES5` | https://github.com/ITSeniy/pNES5 | MIT | `caf4dd6`; decide ship-or-drop unused folder |
| Playtendoh (3DS; Azahar base) | `premohq/PlayTendoh` | https://github.com/premohq/PlayTendoh | GPL-3.0-or-later (the dashboard credits page name: "Playtendoh (Azahar)") | `ab75371` |

Shared graphics stack (several ports): PS5_Vulkan `7f492b4`,
PS5_Mesa/RADV pins `1ba9874`/`75238ae4`, Crux2 `d47b51b`/`08c3507`
(launch code/project notes: `Press5elect/Crux2`), PS5_PayloadSDK forks.
Licences: Mesa MIT-family, Vulkan headers Apache-2.0, SDK verify per
fork. No slugs/URLs in sources for PS5_Vulkan/PS5_Mesa/PS5_PayloadSDK
forks — **gap: record exact stack + slug per shipped binary**, pins
differ per port.

Base projects credited by name only (no slug/URL in sources):
PCSX2, PPSSPP, Snes9x, FBNeo, Genesis Plus GX, Mednafen, Stella,
gopher64, Flycast, Ymir, Dolphin, hakuX, Xenia Canary, mGBA, Azahar.
Their licence is the port row's licence above; add upstream slugs only
from a recorded source.

## 3. Libretro-host cores in title (19, statically linked, GPL-3.0-or-later host `hosts/es5_libretro.c`)

Pins from `.github/workflows/cores.yml` per licence inventory. Static-link
warning: GPL-2.0-**only** cannot combine with GPL-3.0 host; every
licence file at pin must be read/archived before release.
`prep` edits in cores.yml (desmume/puae) + `hosts/patches/` are
corresponding source.

| Core (system) | Upstream slug | URL | Licence (verify at pin) | Pin |
|---|---|---|---|---|
| gpSP (GBA) | `libretro/gpsp` | https://github.com/libretro/gpsp | GPL-2.0-or-later | `6d362f60` |
| FCEUmm (NES) | `libretro/libretro-fceumm` | https://github.com/libretro/libretro-fceumm | GPL-2.0-or-later | `fb919fb6` |
| PokeMini (Pokemon Mini) | `libretro/PokeMini` | https://github.com/libretro/PokeMini | GPL-3.0 family (credits: GPL-3.0) | `132111b7` |
| Handy (Lynx) | `libretro/libretro-handy` | https://github.com/libretro/libretro-handy | zlib (verify GPL parts) | `bc55d462` |
| ProSystem (7800) | `libretro/prosystem-libretro` | https://github.com/libretro/prosystem-libretro | GPL-2.0-or-later + zlib audio (credits: GPL-2.0) | `8a880142` |
| Beetle WonderSwan / Cygne (Mednafen) | `libretro/beetle-wswan-libretro` | https://github.com/libretro/beetle-wswan-libretro | GPL-2.0-or-later (credits: GPL-2.0) | `4b012958` |
| Beetle NeoPop (NGP, Mednafen) | `libretro/beetle-ngp-libretro` | https://github.com/libretro/beetle-ngp-libretro | GPL-2.0-or-later (credits: GPL-2.0) | `a50d5ac2` |
| Beetle VB (Mednafen) | `libretro/beetle-vb-libretro` | https://github.com/libretro/beetle-vb-libretro | GPL-2.0-or-later (credits: GPL-2.0) | `3d8052cf` |
| Beetle PC-FX (Mednafen) | `libretro/beetle-pcfx-libretro` | https://github.com/libretro/beetle-pcfx-libretro | GPL-2.0-or-later (credits: GPL-2.0) | `c1650bad` |
| a5200 (5200; Atari800) | `libretro/a5200` | https://github.com/libretro/a5200 | GPL-2.0-or-later (credits: GPL-2.0) | `40c6f2f1` |
| Virtual Jaguar (Jaguar) | `libretro/virtualjaguar-libretro` | https://github.com/libretro/virtualjaguar-libretro | GPL-3.0 family | `128e158e` |
| Opera (3DO; FreeDO) | `libretro/opera-libretro` | https://github.com/libretro/opera-libretro | **Non-commercial** FreeDO terms, LGPL-based; no commercial use without owners' approval, full credits required (credits: "FreeDO-derived") | `ad9d717a` |
| NeoCD (Neo Geo CD) | `libretro/neocd_libretro` | https://github.com/libretro/neocd_libretro | ⚠️ the dashboard credits page LGPL-3.0 vs licence inventory GPL-2.0 family only/or-later verify — **conflict** | `b1e04c73` |
| PUAE (Amiga; UAE) | `libretro/libretro-uae` | https://github.com/libretro/libretro-uae | GPL-2.0-or-later verify (credits: GPL-2.0) | `cf9ae8b2` |
| DOSBox Pure (DOS) | `libretro/dosbox-pure` | https://github.com/libretro/dosbox-pure | GPL-2.0-or-later (credits: GPL-2.0) | `e39497e7` |
| VICE x64sc (C64; VICE) | `libretro/vice-libretro` | https://github.com/libretro/vice-libretro | GPL-2.0-or-later (credits: GPL-2.0) | `cd72607d` |
| ScummVM | `libretro/scummvm` | https://github.com/libretro/scummvm | GPL-3.0-or-later verify (credits: GPL-3.0; libretro table outdated) | `9ca99835` |
| DeSmuME (DS) | `libretro/desmume` | https://github.com/libretro/desmume | GPL-2.0-or-later (credits: GPL-2.0) | `95b4d798` |
| PicoDrive (32X/Sega CD; notaz) | `libretro/picodrive` | https://github.com/libretro/picodrive | **Non-commercial** PicoDrive/MAME-like terms, modified builds ship source + BSD/MIT/zlib parts. ⚠️ the dashboard credits page slug is `libretro/picodrive (notaz)` → rendered link `github.com/libretro/picodrive (notaz)` is broken; fix slug, keep notaz as author note | `dbdec263` |

## 4. Download Center catalog (catalog.txt, 6 rows — fetched from official releases, not hosted/mirrored)

| Name | Title | Slug | Systems | Licence in sources |
|---|---|---|---|---|
| PS5SX2 | PPSA99203 | `Swordpdf/PS5SX2` | PlayStation 2 | §2 |
| **PSXS5** | PPSA97510 | `SynoPiia/PSXS5` | PlayStation | **none recorded — gap; also no the dashboard credits page row.** Not in shipped title per sources (separate download); credit + licence needed if catalog ships |
| SwanStation PS5 | PPSA98510 | `darkxex/SwanStationPS5` | PlayStation | §2 |
| Stella PS5 | PPSA99927 | `MisterTemaki/stellaPS5` | Atari 2600 | §2 (pin/licence conflict) |
| FBNeo PS5 | PPSA99924 | `MisterTemaki/fbneo-ps5` | Arcade, Neo Geo | §2 non-commercial |
| Genesis Plus GX PS5 | PPSA99921 | `MisterTemaki/genplusgxPS5` | Genesis, Sega CD, Master System | §2 non-commercial |

URLs are `https://github.com/<slug>` per catalog header ("GitHub
repository", SHA-256 GitHub publishes per release file).

## 5. In the dashboard credits page but not a shipped emulator

| Project | Slug / site (verbatim) | Licence | Note |
|---|---|---|---|
| Kenney Input Prompts (PS5 button pictures on TV) | `kenney.nl` | CC0 | ⚠️ the dashboard credits page renders `https://github.com/kenney.nl` — broken; intended site is the verbatim `kenney.nl`, fix renderer/slug. No pin/version recorded |
| LUAp0rt ("Showed gpSP on the PS5") | `TheNxtBigThing8/LUAp0rt` | "see repo" — **licence unknown in sources, gap** | Credit/reference; gpSP itself is §3. Confirm whether any LUAp0rt code/assets ship; if yes licence+pin required |

## 6. Shipped / used but MISSING from the dashboard credits page (add before public credits page)

| Component | Upstream (verbatim) | URL | Licence | Pin / gap |
|---|---|---|---|---|
| Lapy root helper `lapy-root-daemon.elf` | © Arksama / Team PHU; + PS5_RetroArch patches; + ps5log header + payload SDK fork (licence inventory) | — (not in sources) | Lapy MIT; patches GPL-3.0; ps5log/SDK fork verify | built by `tools/build-root-helper.sh`; licence text ships beside it; record slug/pin per build |
| libsmb2 (dashboard SMB client) | Ronnie Sahlberg and contributors | — (not in sources) | LGPL-2.1-or-later | `68f1136e7f6e`, `tools/build-libsmb2.sh`, no Kerberos/GSSAPI/libdcerpc; static-link relink/source duty verify |
| ps5-native-app-boilerplate (original base code) | © 2026 BlackBearReloaded | — (not in sources) | GPL-3.0-or-later | keep notices; no pin recorded |
| ORION Media Center launch helper (approach/layout followed) + ps5-payload-dev homebrew loader | © 2026 BlackBearReloaded (ORION); ps5-payload-dev | — (not in sources) | GPL-3.0-or-later (ORION); loader licence not stated — gap | `payload/launcher/main.c` is EmuStation5's own code |
| stb_image v2.30 / stb_truetype v1.26 | Sean Barrett and contributors, `third_party/stb/` | — (not in sources) | Public domain / MIT per file | versions recorded |
| Fonts: Poppins, Oxygen, Barlow Condensed | — | — (not in sources) | SIL Open Font License 1.1, `third_party/*/OFL.txt` | versions not recorded |
| ES-DE "Linear" theme (screen layout follows it; no ES-DE theme files in app code) | ES-DE | — (not in sources) | MIT | — |
| ES-DE themes shipped in package (8 themes) | third-party themes, unnamed in sources | — | each own, often CC BY-NC-SA class — **per-theme licence/attribution blocker, pins unknown** | ship one licensed default / optional pack / drop (owner) |
| `system/` core data (141 MiB review; 7,254 files after BIOS removal) | mixed; PPSSPP/Dolphin Sys/ScummVM data allowlisted | — | rest verify per folder | BIOS/firmware excluded from public packaging |
| Selection track `sce_sys/snd0.at9` "Night Drive" | © 2026 BlackBearReloaded | — | GPL-3.0-or-later | — |
| Icon/backgrounds `sce_sys/icon0.png`, `pic0.dds`, `pic1.dds`, dashboard logo | `tools/make-artwork.py` from owner-supplied artwork 2026-11-15 | — | shipped-art source list still to publish; personal console artwork never ships | provenance decision open |
| ScreenScraper (cover/details service, sign-in + developer account built in) | ScreenScraper | — (no URL in sources read) | service/API terms not recorded in sources — **gap: credit line + terms check**; dev credentials protected, never in repo/credits | recorded 2026-12-23 |
| EmuStation5 own code (TV front end, dashboard, launch helper, libretro host, patches, tools, clean-room `runtime/libc.prx` + ELF/FSELF tooling) | EmuStation5 contributors | https://github.com/dirazi83/EmuStation5-PS5 | GPL-3.0-or-later | `libc.prx` clean-room provenance must be re-confirmed before public release. No Sony code/keys/BIOS/games are included in this repository |

## 7. Build / packaging dependencies (not shipped as separate components; credit in source offer)

| Tool/dep | Upstream (verbatim) | Licence | Pin |
|---|---|---|---|
| LLVM/Clang/lld (Clang/LLD 18; lld-21 in some builds) | LLVM | Apache-2.0 WITH LLVM-exception (libc++ headers via public SDK) | version per build |
| zlib | — | zlib (implied; not stated — verify wording) | 1.3.2 |
| Public PS5 payload SDK | ps5-payload-dev (named §6) | per fork / SDK terms verify | v0.42, SHA-256 verified, `.deps/` |
| SharpProspero | — | public format reference only; not fetched/copied/linked/required | — |
| GoogleTest (host tests only) | — | BSD-3-Clause | 1.17.0, never in PS5 artifacts |
| impacket (SMB test server only) | — | Apache-1.1 variant | 0.12.0 |
| PacBrew, UFS2Tool, MkPFS (optional, only when selected) | — | UFS2Tool BSD-2-Clause; others upstream, review linked-library terms before redistribution | ignored caches, not distributed |
| LibProsperoPkg (beta.29 native .pkg builder) | SvenGDK; earlier drakmor HomebrewPackager / ps5-ultrapack `fe1ec06` reference | **not recorded in sources — gap** (build tool, not in pkg; still credit + licence check) | v3.0, `3da91e0c` |
| Rust toolchain (PSGopher) | Rust | not stated in sources | `nightly-2026-11-29` |
| Runtime environment (not bundled, user-supplied): kstuff-ng, ShadowMountPlus | — | not recorded | thanks; not bundled |

## 8. Gaps / conflicts checklist (before public .pkg release)

**Non-commercial (bundle must stay free, no sale/paywall/donation-gate; FBNeo also no donation requests):**
1. Snes9x, FBNeo, Genesis Plus GX (ports); PicoDrive, Opera (host cores).
2. Likely NC: staged RetroArch cores (MAME-class etc.), ES-DE themes, some shaders/overlays/sounds — unenumerated.

**Unknown pin / provenance (rebuild, pin, or do not ship):**
3. 33–35 staged RetroArch `cores/*.so` + assets/shaders/overlays/sounds pins.
4. `PS5SXHelper.elf` (from PPSA99203), stellaPS5 pin, console-copied engine/port folders (replace with rebuilt artifacts before public packaging).
5. ES-DE themes (8) + `system/` data per-folder licences; `licenses/` 227 files audit.
6. `libc.prx` clean-room claim + payload SDK fork licences; Sony code anywhere = hard stop.
7. PSXS5 licence, LUAp0rt licence ("see repo"), Mupen64Plus PS5 source, LibProsperoPkg licence, ScreenScraper terms, ORION/ps5-payload-dev loader licence, Lapy/ps5log slug+pin, libsmb2 slug (pin known), shared Vulkan/Mesa/Crux2/SDK stack per binary.
8. Shipped art `SOURCES.md` not yet landed; pic0/pic1 provenance.

**Licence wording conflicts to fix in the dashboard credits page / the launch routing code:**
9. NeoCD LGPL-3.0 (credits) vs GPL-2.0 family verify (licence inventory).
10. stellaPS5 GPL-3.0 (credits/launch) vs Stella GPL-2.0 family (licence inventory).
11. Genesis Plus GX: credits omits "non-commercial"; the launch routing code "GPL-compatible" is wrong per NOTICE/inventory.
12. TrinityX360 credits omit MIT; SwanStation/PSGopher/OGBox/Playtendoh or-later wording differs credits vs inventory/launch.
13. Host-core credits write "GPL-2.0" where licence inventory says GPL-2.0-or-later (ProSystem, Beetle×4, a5200, PUAE, DOSBox Pure, VICE, DeSmuME) — only/or-later decides static-link legality; verify at pin and align.
14. Broken credit links: Kenney (`github.com/kenney.nl`), PicoDrive (`github.com/libretro/picodrive (notaz)`).
15. the dashboard credits page missing §6 rows (Lapy/Arksama, libsmb2, BlackBearReloaded boilerplate/ORION/Night Drive, stb/Sean Barrett, fonts, ES-DE, retroarch-assets, ScreenScraper, PSXS5).

**Source-offer duties (licence inventory §F):** release tag with EmuStation5
source + all `<port>/patches/` + `hosts/patches/` + cores.yml prep
edits + build scripts; per-binary upstream+pin+stack; licence texts
in package audited vs manifest; written source offer valid for
GPL-required period; NC modified-build source duties (FBNeo/
PicoDrive/Genesis Plus GX); manifest diff proving zero
ROMs/BIOS/personal art/secrets in the public package; no sale/paywall/donation language
while NC components included.

## 9. README system table cross-check

41 systems are claimed (combined rows such as GB/GBC, GC/Wii).
Switch/PS3 are explicitly not supported. Firmware 13.60 only.
Credits here do not imply a system is verified on console.
