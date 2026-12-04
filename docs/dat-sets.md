# Which DAT for which system

A DAT is the checklist RomVault uses: every known good file for one system, with its name and checksum. Pick one DAT per system from the list below, put it in `DatRoot\<folder>` (see the [ROM workflow](rom-workflow.md)), and you're done.

Four groups make the DATs. Each system has one best choice:

| Group | Covers | What's in it |
| --- | --- | --- |
| [No-Intro](https://datomatic.no-intro.org/) | Cartridges, handhelds, digital store games | Verified dumps only: retail, prototypes, betas, unlicensed, new aftermarket games. No hacks, no bad dumps. |
| [Redump](http://redump.org/) | Discs | Verified disc images, each confirmed by two or more dumps of the same disc. |
| MAME / FinalBurn Neo | Arcade, including Neo Geo | Sets tied to one emulator version. |
| [TOSEC](https://www.tosecdev.org/) | Home computers | Everything found, hacks and bad dumps included. Use it only where nothing above covers the system. |

**Status** in the tables below means: **Retired** = no new commercial games, so the DAT only changes for finds, re-dumps and renames (plus some homebrew). **Winding down** = a few new games still come out. Everything that isn't marked is retired.

## No-Intro (cartridges, handhelds, digital)

### Up to the PS1 era

| System | Folder |
| --- | --- |
| Atari 2600 / 5200 / 7800 | atari2600 / atari5200 / atari7800 |
| Atari Lynx / Jaguar | atarilynx / atarijaguar |
| ColecoVision, Intellivision, Vectrex, Odyssey² | colecovision, intellivision, vectrex, odyssey2 |
| NES / Famicom | nes |
| Famicom Disk System | fds |
| SNES / Super Famicom (incl. Satellaview, Sufami Turbo) | snes |
| Virtual Boy | virtualboy |
| Game Boy / Game Boy Color / Game Boy Advance | gb / gbc / gba |
| SG-1000, Master System, Game Gear | sg-1000, mastersystem, gamegear |
| Mega Drive / Genesis, 32X | megadrive, sega32x |
| PC Engine / TurboGrafx-16, SuperGrafx | pcengine, supergrafx |
| Neo Geo Pocket / Color | ngp / ngpc |
| WonderSwan / Color | wonderswan / wonderswancolor |
| MSX / MSX2 | msx / msx2 |

### After the PS1 era

| System | Folder | Notes |
| --- | --- | --- |
| Nintendo 64, 64DD | n64, n64dd | Use the Big-Endian (.z64) DAT. |
| Nintendo DS, DSi | nds | Cartridge DAT. DSiWare is a separate digital DAT. |
| Nintendo 3DS | n3ds | Pick the decrypted DAT, which is the format emulators read. eShop games are a separate digital DAT. |
| Wii (WiiWare, Virtual Console) | wii | Digital only. Discs are in Redump. |
| Wii U (eShop, updates, DLC) | wiiu | Digital only. Discs are in Redump. |
| PSP (PlayStation Store) | psp | Digital only. UMD discs are in Redump. |
| PS3 (PlayStation Store) | ps3 | Digital only. Discs are in Redump. |
| PS Vita (cartridges and Store) | psvita | Vita cartridges and Store games are both No-Intro. |
| Xbox 360 (Xbox Live Arcade) | xbox360 | Digital only. Discs are in Redump. |
| N-Gage, Pokémon Mini | ngage, pokemini | |

## Redump (discs)

| System | Folder | Status / notes |
| --- | --- | --- |
| Sega CD / Mega-CD | segacd | |
| PC Engine CD / TurboGrafx-CD | pcenginecd | |
| PC-FX | pcfx | |
| 3DO | 3do | |
| Neo Geo CD | neogeocd | |
| Amiga CD32 | amigacd32 | |
| Philips CD-i | cdimono1 | |
| Atari Jaguar CD | atarijaguarcd | |
| Sega Saturn | saturn | |
| PlayStation | psx | |
| Sega Dreamcast | dreamcast | GD-ROM images (.gdi). |
| PlayStation 2 | ps2 | |
| GameCube | gc | |
| Xbox | xbox | |
| PSP (UMD) | psp | Merge with the No-Intro Store DAT in the same folder only if you want both. |
| Wii | wii | |
| Xbox 360 | xbox360 | |
| PlayStation 3 | ps3 | Emulators need the disc keys too, from the same Redump entry. |
| Wii U | wiiu | Disc images need the matching keys to play. |
| PlayStation 4 | ps4 | **Winding down.** Redump's set is partial and still growing. Most PS4 games also need updates from the Store, which no DAT here covers. Emulation (shadPS4) is still early. |
| Xbox One | n/a | **Winding down.** Few dumps and no usable emulator. Skip it. |

Switch is left out on purpose: it still gets new games and doesn't fit the "finished system" idea. No-Intro does have DATs for it if you ever want them.

## Arcade: MAME or FinalBurn Neo

| System | Folder | DAT |
| --- | --- | --- |
| Neo Geo (MVS/AES) | neogeo | The FinalBurn Neo DAT for the FinalBurn Neo core you run |
| Other arcade | fbneo (or arcade, mame) | FinalBurn Neo: smaller and runs well. MAME: the largest, for everything else. |

Arcade is the only group where the newest DAT can be the wrong one. Every MAME and FinalBurn Neo release can rename sets or change what a zip must contain, so the DAT and the emulator always stay at the same version and get updated together.

## TOSEC (home computers)

Use TOSEC only for computers like the Amiga, Commodore 64, ZX Spectrum, Amstrad CPC and Atari ST, where No-Intro and Redump have little or nothing. TOSEC keeps hacks, cracks, trainers and bad dumps next to the good files, so expect a lot of red in RomVault: that's normal, not missing games.

## One game per title (1G1R)

A full No-Intro or Redump DAT lists every region, revision, beta and demo. To get one copy of each game, run the DAT through [Retool](https://unexpectedpanda.github.io/retool/), choose your region order (for example Europe, then USA, then Japan), and load the DAT it makes into RomVault in place of the full one. A 1G1R folder is easier to browse in ES-DE and LaunchBox, but it's a filter: it's never more complete than the full DAT.

## RomVault notes

- RomVault reads No-Intro, Redump, TOSEC, MAME and FinalBurn Neo DATs as they are.
- NES, Famicom Disk System, Atari 7800 and Lynx files may or may not carry a header. No-Intro checks them without it, and RomVault detects these headers on its own, so either kind matches.
- Disc games: check the .bin/.cue (or .iso, .gdi) against the Redump DAT first, then convert to .chd. After the conversion RomVault no longer checks them against Redump.
- 3DS, Wii U and PS3 come in encrypted and decrypted forms with different checksums. Use the DAT that matches the files you keep.

## Why these DATs still change

Even for systems retired 30 years ago, the DATs get new versions every few weeks:

1. **New finds.** Prototypes and unreleased games still turn up and get dumped.
2. **New games.** Homebrew and aftermarket cartridges still come out (No-Intro marks them "Aftermarket").
3. **Official re-releases.** Collections such as Nintendo Switch Online contain slightly changed builds of old games.
4. **Re-dumps.** A second copy of a cartridge or disc turns out to be a different revision, or replaces an old bad dump.
5. **Format changes.** For example NES headers moved from iNES to NES 2.0, and disc dumping tools improved.
6. **Names and metadata.** Titles, region and language tags get corrected, so files are renamed while the data stays the same.
7. **Arcade:** new emulator versions change sets (see above).

For retired systems the changes each year are small. Updating the DATs once or twice a year is enough.
