# Which DAT for which system

A DAT is the checklist RomVault uses: every known good file for one system, with its name and checksum. Pick **one DAT per system** from the lists below, turn it into a one-game-per-title DAT with Retool (see [One game per title](#one-game-per-title-1g1r)), and put it in `DatRoot\<folder>` (see the [ROM workflow](rom-workflow.md)).

Only one DAT per folder: when two DATs share a `DatRoot` folder, RomVault puts each one's games in its own subfolder, which breaks the flat folder rule in the README.

Four groups make the DATs. Each system has one best choice:

| Group | Covers | What's in it |
| --- | --- | --- |
| [No-Intro](https://datomatic.no-intro.org/) | Cartridges, handhelds, digital store games | Verified dumps only: retail, prototypes, betas, unlicensed, new aftermarket games. No hacks, no bad dumps. |
| [Redump](http://redump.org/) | Discs | Verified disc images, each confirmed by two or more dumps of the same disc. |
| MAME / FinalBurn Neo | Arcade, including Neo Geo | Sets tied to one emulator version. |
| [TOSEC](https://www.tosecdev.org/) | Home computers | Everything found, hacks and bad dumps included. Use it only where nothing above covers the system. |

**Status** in the tables below means: **Retired** = no new commercial games, so the DAT only changes for finds, re-dumps and renames (plus some homebrew). **Winding down** = a few new games still come out. Everything that isn't marked is retired.

## Where to download (checked 2026-12-04)

No-Intro and Redump have no numbered releases: their DATs are rebuilt every day and each download carries that day's date in its file name. The newest DAT is simply the one you download today.

| Source | Latest on 2026-12-04 | Where | Notes |
| --- | --- | --- | --- |
| No-Intro | Daily pack, dated the day you download it | [DAT-o-MATIC, Daily](https://datomatic.no-intro.org/index.php?page=download&s=64&op=daily) | Accept the terms, then **Prepare** and **Download**. One zip with a dated DAT per system. |
| Redump | Generated the day you download it | [redump.org/downloads](http://redump.org/downloads/) | One DAT per system. |
| FinalBurn Neo | Matches your FinalBurn Neo core | [FBNeo `dats` folder](https://github.com/libretro/FBNeo/tree/master/dats) | Take the "Arcade only" and "Neo Geo only" DATs; update them with the core. |
| MAME | 0.289 | [mamedev.org](https://www.mamedev.org/release.html) | Only if you play with MAME itself. The DAT is made by MAME (`mame -listxml`). |
| TOSEC | TOSEC-v2025-03-13 | [tosecdev.org downloads](https://www.tosecdev.org/downloads) | Downloads showed a "DATs offline" error on 2026-12-04. |
| Retool | v2.4.9 | [GitHub releases](https://github.com/unexpectedpanda/retool/releases) | Makes the 1G1R DATs. |
| RomVault | 3.8.0 (2026-08-04) | [romvault.com](https://www.romvault.com/) | |

A shared "complete set" is just the files that match one of these DATs, so its name carries the DAT's date (for example "No-Intro 2026-12-01"). RomVault checks any collection against today's DAT and shows what's missing or outdated.

## No-Intro (cartridges, handhelds, digital)

| System | Folder | Notes |
| --- | --- | --- |
| Atari 2600 / 5200 / 7800 | atari2600 / atari5200 / atari7800 | |
| Atari Lynx / Jaguar | atarilynx / atarijaguar | |
| ColecoVision, Intellivision, Vectrex, Odyssey² | colecovision, intellivision, vectrex, odyssey2 | |
| NES / Famicom | nes | |
| Famicom Disk System | fds | |
| SNES / Super Famicom (incl. Satellaview, Sufami Turbo) | snes | |
| Virtual Boy | virtualboy | |
| Game Boy / Game Boy Color / Game Boy Advance | gb / gbc / gba | |
| SG-1000, Master System, Game Gear | sg-1000, mastersystem, gamegear | |
| Mega Drive / Genesis, 32X | megadrive, sega32x | |
| PC Engine / TurboGrafx-16, SuperGrafx | pcengine, supergrafx | |
| Neo Geo Pocket / Color | ngp / ngpc | |
| WonderSwan / Color | wonderswan / wonderswancolor | |
| MSX / MSX2 | msx / msx2 | |
| Nintendo 64, 64DD | n64, n64dd | Use the Big-Endian (.z64) DAT. |
| Nintendo DS | nds | Cartridge DAT. |
| Nintendo 3DS | n3ds | Cartridge DAT, decrypted version (the format emulators read). |
| PS Vita | psvita | Cartridge DAT. |
| N-Gage, Pokémon Mini | ngage, pokemini | |

### Store games (digital): skip for now

No-Intro also has DATs for games that were only sold online: DSiWare, 3DS eShop, WiiWare, Wii U eShop, PlayStation Store (PSP, PS3, Vita) and Xbox Live Arcade. Wii, Wii U, PSP, PS3 and Xbox 360 had both discs and store games, so for these systems there are **two DATs**: Redump for the discs, No-Intro for the store games. They don't overlap; each lists different games.

Use only the Redump (disc) DAT for these systems. Store games need their own folders and install steps in each emulator, so leave them out until you actually want one.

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
| PSP (UMD) | psp | |
| Wii | wii | |
| Xbox 360 | xbox360 | |
| PlayStation 3 | ps3 | RPCS3 also needs each disc's key, listed with the same Redump entry. |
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

A full No-Intro DAT lists every region, revision, prototype, beta and demo: Super Mario Bros. alone has more than ten entries. That's right for an archive, but in ES-DE it means ten lines per game, and RomVault's red "missing" list fills up with betas you'll never look for.

**Retool** fixes this. It reads a No-Intro or Redump DAT and writes a new one with one entry per game, picked by your region order. The result is still made only of verified No-Intro and Redump files; it just leaves out the extra versions.

1. Download [Retool](https://unexpectedpanda.github.io/retool/) (Windows, free).
2. Set the region order once, for example Europe, USA, World, Japan. Leave out betas, prototypes, demos and pirate releases. Keep unlicensed and aftermarket games if you want the new homebrew carts.
3. Give it the downloaded DATs, and put the DATs it writes into `DatRoot\<folder>` in place of the originals.
4. In RomVault, **Update DATs**, then **Scan ROMs**, **Find Fixes**, **Fix ROMs**. Files that are no longer in the DAT (other regions, betas) move to `ToSort`.

Japan-only games still appear, because Retool only drops a version when another region has the same game.

Arcade sets are already one entry per game, and TOSEC isn't supported by Retool, so this step is for No-Intro and Redump only.

## RomVault notes

- RomVault reads No-Intro, Redump, TOSEC, MAME and FinalBurn Neo DATs as they are.
- NES, Famicom Disk System, Atari 7800 and Lynx files may or may not carry a header. No-Intro checks them without it, and RomVault detects these headers on its own, so either kind matches.
- Disc games are covered in the [ROM workflow](rom-workflow.md#disc-games-check-then-compress): Redump lists .bin/.cue files, and RomVault would treat a .chd made from them as an unknown file.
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
