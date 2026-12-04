# ROM workflow: add, check, play

ROMs go through one checkpoint before any front end sees them. You run the ROM manager on **one computer only** (the Windows PC in this guide), and only when you add a new system or a batch of new games. Every device then reads the checked library.

```
Incoming  ──►  RomVault (check, rename, sort)  ──►  ROMs library  ──►  LaunchBox / ES-DE / RetroDECK
(ToSort)                                            (shared, short names)
```

The tool is **[RomVault](https://www.romvault.com/)**: free, Windows, and its tree shows at a glance what is complete (green), fixable (yellow) and missing (red). Igir does the same from the command line on any OS, if you ever need it off Windows.

## Folders

```
D:\Games\
├── ROMs\          the library every front end reads (RomVault's RomRoot)
├── ToSort\        incoming: drop new files here, never straight into ROMs
├── DiscCheck\     disc games being checked before they're compressed
├── BIOS\
└── RomVault\
    └── DatRoot\   one DAT per system folder
```

If the library lives on a NAS, `ROMs` and `ToSort` are folders on the share; RomVault runs on the PC and works on them over the network.

## 1. Set up RomVault (once)

1. Install RomVault into `D:\Games\RomVault`.
2. In its settings, set **RomRoot** to `D:\Games\ROMs` and **ToSort** to `D:\Games\ToSort`.
3. Download the DATs for your systems:

    | Systems | DAT source |
    | --- | --- |
    | Cartridge consoles and handhelds | [No-Intro](https://datomatic.no-intro.org/) |
    | Disc systems (PlayStation, Saturn, Sega CD, Dreamcast) | [Redump](http://redump.org/) |
    | Arcade | The MAME or FinalBurn Neo DAT for the exact emulator version you play with |
    | Older home computers | TOSEC |

    For the exact DAT per system, up to PS4, see [Which DAT for which system](dat-sets.md).

4. Run the No-Intro and Redump DATs through Retool to get one game per title (see [1G1R](dat-sets.md#one-game-per-title-1g1r)). Use the DATs Retool writes from here on.
5. Put each DAT in `DatRoot`, one subfolder per system named like the library folder (for example `DatRoot\snes`), so each DAT lines up with `ROMs\snes`. Only one DAT per folder: two DATs in one folder make RomVault create subfolders. Disc systems go in `DatRoot\discs\<folder>` instead (see [Disc games](#disc-games-check-then-compress)). Click **Update DATs**.

## 2. Add a new system

1. Copy all files for that system into `ToSort`, in any state (zipped, badly named, mixed).
2. Add its DAT (step 1.3 and 1.4) and click **Update DATs**.
3. Click **Scan ROMs**, then **Find Fixes**, then **Fix ROMs**. RomVault moves every file that matches the DAT out of `ToSort` into `ROMs\<system>`, under its official name. For a disc system, continue with [Disc games](#disc-games-check-then-compress).
4. Read the tree for that system:
    - **Green:** you have it, correct and named right.
    - **Red:** in the DAT but you don't have it. This is your missing list.
    - Anything left in `ToSort` matched nothing: a bad dump, a hack, or a wrong system. Check it by hand, then delete it or keep it in a separate folder outside `ROMs`.
5. Now add the system to the front ends (section 4).

## 3. Add new games to an existing system

1. Drop the new files into `ToSort`.
2. **Scan ROMs**, **Find Fixes**, **Fix ROMs**. Good files land in the right system folder with the right name; the rest stay in `ToSort`.
3. The front ends pick them up (section 4).

When a newer DAT comes out, replace the old one in `DatRoot` and run the same three buttons. RomVault may rename files to match; see the note in section 4 about LaunchBox.

## Disc games: check, then compress

Redump DATs list .bin/.cue (or .iso, .gdi) files, but the library keeps discs as .chd to save space, and multi-disc games need an .m3u playlist. RomVault can't match a .chd to a Redump entry, and any file in `ROMs` that isn't in a DAT gets moved to `ToSort` on the next **Fix ROMs**. So discs take a short detour:

1. **Once:** in RomVault's directory settings, point `DatRoot\discs` at `D:\Games\DiscCheck` instead of `ROMs`. Then mark each disc-system folder in `ROMs` (`psx`, `ps2`, `segacd`, `saturn`, `dreamcast` and so on) as **locked** (read-only), so RomVault never moves the .chd and .m3u files in them.
2. Drop the disc files into `ToSort` as usual and run **Scan ROMs**, **Find Fixes**, **Fix ROMs**. Checked games land in `DiscCheck\<system>` with their official names.
3. Convert each checked game to .chd with `chdman` (it comes with MAME; `chdman createcd -i game.cue -o game.chd`, or `createdvd` for PS2 DVD games) and save it in `ROMs\<system>`. For a multi-disc game, add an .m3u that lists its .chd files.
4. Start the .chd once. If it plays, delete the .bin/.cue from `DiscCheck`.

For disc systems RomVault is the check on the way in, not the inventory: after step 4 it shows those games as missing, because the checked files have left `DiscCheck`. That's expected.

The directory setting and the lock in step 1 are the parts of this guide not yet tried on the PC; check the menu names in RomVault the first time.

## 4. Into the front ends

Only `ROMs` is ever read by a front end, so whatever RomVault rejected never reaches them.

| Front end | New games in an existing system | New system |
| --- | --- | --- |
| LaunchBox (Windows) | Picked up by **Automated Imports**, or run **Tools > Scan** | **Tools > Import > ROM Files > Single Platform**, set Platform and Scrape As, check a core is set ([guide](windows-launchbox.md#bulk-import)) |
| ES-DE (Linux, Mac) | Restart ES-DE, then scrape with "only missing media" | Same, as long as the folder uses the ES-DE short name |
| RetroDECK (Steam Deck) | Copy or sync `ROMs` into `retrodeck/roms`, restart, scrape missing media | Same |

**Renames and LaunchBox:** LaunchBox stores each game's file path. If RomVault renames files that LaunchBox already imported (usually after a DAT update), run **Tools > Scan** in LaunchBox: it removes the entries for the old names and adds the new ones. ES-DE has no such problem because it rescans every start, though scraped media for a renamed game may need re-scraping.

## Rules of thumb

- Never copy straight into `ROMs`. Everything goes through `ToSort`.
- Run RomVault from one computer only, and only after adding files or DATs.
- Arcade: keep the DAT version and the emulator version the same; update both together.
- Disc games: check the .bin/.cue against Redump in `DiscCheck`, then convert to .chd into `ROMs`. Never convert first.
- One DAT per system folder, made one-game-per-title with Retool.
