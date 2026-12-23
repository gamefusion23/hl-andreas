# HL Andreas (HalfAndreas) 0.5.2

**by GameFusion**

**HL Andreas Trilogy** - also as Shephard (Opposing Force) and Barney (Blue Shift): https://github.com/gamefusion23/hl-andreas/releases/tag/trilogy

**How to install / Как установить:** https://github.com/gamefusion23/hl-andreas/blob/main/INSTALL.md

HL Andreas is a free, non-commercial fan-made modification for Grand Theft Auto: San Andreas.
It gives CJ Half-Life's player mechanics: movement and bunny hopping, the HEV suit, Half-Life's weapons, HUD,
console, saves and death, with Half-Life's own numbers.

Players must provide their own copies of the required games. This project does not distribute original game files.

HL Andreas is an independent fan project and is not affiliated with, endorsed by, or sponsored by
Rockstar Games, Take-Two Interactive, or Valve Corporation.
All trademarks and copyrights belong to their respective owners.

> **Please read first: HL Andreas is an early fan project in active development.** You may run into
> bugs. The game can crash or close, a mission can behave oddly, the mod can clash
> with other San Andreas mods (CLEO, Mod Loader, ENB, widescreen / windowed-mode plugins ...), and Windows or an
> antivirus can warn about the launcher. **Keep a copy of your saves** (Documents\GTA San Andreas User Files) before
> you play. If something goes wrong, see [Reporting a problem](#reporting-a-problem).

## Requirements - you need two games
- **Grand Theft Auto: San Andreas** for PC, version **1.0 US or 1.01 EU**. The Steam / Rockstar Launcher versions
  (2.0 and later) and the Definitive Edition are different programs and are not supported.
- **Half-Life** (Steam or non-Steam), installed. The mod reads Half-Life's models, sounds and sprites from its `valve`
  folder (it needs Half-Life's own weapons there, e.g. `valve\models\v_crowbar.mdl`); Half-Life is never started or
  changed. Counter-Strike 1.6 is **not** needed.
- Optional: Half-Life's high-quality models (`HDModels=1`, `HalfLifeDir` in `hlandreas.ini`).
- Windows 10 or 11.

## What to do (install and start)
1. Unpack the ZIP into any folder of its own (for example `Documents\HL Andreas`).
2. Start `hlandreas.exe`.
3. The launcher looks for both games by itself: its own folder and the one above it, Rockstar's registry entry,
   the Steam libraries and the usual folders on your drives. If it does not find one, it asks you once to choose its
   folder (San Andreas: the folder with `gta_sa.exe`; Half-Life: the folder with the `valve` folder in it, for Steam
   `steamapps\common\Half-Life`). The choice is kept in `%LOCALAPPDATA%\HLAndreas\launcher.ini`.
4. San Andreas starts with the HL Andreas title screen. Start a new game or load your save as usual.
5. On foot, press **`]`** (on a Russian keyboard `Ъ`): CJ is now in Half-Life mode - first person, Half-Life's HUD,
   the crowbar and the 9mm handgun. Press `]` again to go back to San Andreas. In a vehicle San Andreas' own controls
   stay.
6. **Esc** opens Half-Life's menu (the game pauses): Resume, New Game, Load / Save Game, Options (keys, mouse, sound,
   video, content lock), Quit. "Leave game" opens San Andreas' own menu (map, stats, its own saves).

You can also give the folders yourself:
`hlandreas.exe --game "<GTA San Andreas folder>" --hl "<Half-Life folder>"`

**How it runs:** `hlandreas.exe` starts your `gta_sa.exe` and loads `hlandreas.dll` into it before the game runs
(DLL injection). Nothing is written into the game folders: the title screen, menu pictures and loading screens are
shown from copies the mod makes in `%LOCALAPPDATA%\HLAndreas`. Some antivirus programs warn about programs that load
a DLL into another program; check the files against the SHA-256 sums given with the release.

## If Windows or your antivirus stops it
- **"Windows protected your PC"** (SmartScreen) on the first start: `hlandreas.exe` is new and not signed. Click
  **More info**, then **Run anyway**.
- **The antivirus quarantined `hlandreas.exe` or `hlandreas.dll`:** loading a DLL into a game is also what some
  malware does, so this is a false alarm. Restore the file and allow it, or unpack the ZIP again.
- "This gta_sa.exe is not supported": your San Andreas is the Steam / Rockstar Launcher version (2.0 or later).

## What Half-Life mode is
- **Movement from Half-Life's `pm_shared`:** 320 units/s with any weapon, Half-Life acceleration and friction, ducking,
  the long jump module, Half-Life fall damage, swimming and drowning, step smoothing and view roll.
- **Bunny hop:** the auto bunny hop is on from the start (`O` turns it off); `I` switches **Ultimate Bunnyhop**
  (Half-Life 2's jump boost) through level 1, 2, 3 and off: a forward hop adds 160, 320 or 480 units/s. While
  hopping in first person the mod moves CJ through the air itself (Half-Life's `PM_FlyMove`, 3 steps a frame), so
  San Andreas no longer eats the speed on landings and walls; `OwnAirPhysics=0` in `hlandreas.ini` turns that off.
  With either hop on there is no fall damage, and CJ rides up slopes instead of stopping; only upright walls stop
  him. Holding `Shift` while hopping brakes: the speed goes down smoothly to the normal 320 units/s
  (`BrakeFriction` in `hlandreas.ini`).
- **Enemies like Half-Life's monsters:** in Half-Life mode the Half-Life weapons hurt people as if they had
  Half-Life's health (armed ones 50 like a soldier, the others 20 like a scientist; headshots x 3), and enemies on
  foot shoot at CJ like Half-Life's soldiers (10 degree cone, `skill.cfg` bullet damage).
- **HEV suit:** armour takes 80 % of the damage, the suit's voice, Half-Life's pain sounds and red damage flash.
- **Half-Life's weapons:** crowbar, 9mm, .357, MP5 with grenades, shotgun, crossbow, RPG, gauss, egon, hornet gun,
  hand grenades, satchels, trip mines and snarks, with their own models, sounds, damage (`skill.cfg`) and HUD.
- **Items on the map:** while you are in Half-Life mode, San Andreas' weapon, health and armour pickups are Half-Life's.
- **Half-Life crates:** San Andreas' wooden and cardboard boxes break like `func_breakable` and can drop Half-Life
  items; they can be pushed and pulled (`E`) like `func_pushable`.
- **Console** (`~`): `sv_cheats 1`, `give`, `impulse 101`, `noclip`, `notarget`, `thirdperson`, `bind` and more. Auto-aim is off: `sv_aim 1` turns it on (kept for the next start).
- **Saves and death like Half-Life:** `F6` quick save, `F7` quick load; after death any key loads the newest save.
- **Speedometer** (`P`, OpenAG style).

## Keys (Half-Life mode, on foot)
| Key | What it does |
|---|---|
| `]` (`Ъ`) | Half-Life mode on / off |
| `W` `A` `S` `D` | move |
| `Space` | jump (hold it for the bunny hop) |
| `Ctrl` | duck (`Ctrl` + `Space` while running: long jump, once you have the module) |
| `Shift` | walk; while bunny hopping: brake smoothly |
| `LMB` / `RMB` | fire / alternate fire |
| `R` | reload |
| `1`-`5`, mouse wheel | weapon menu (`LMB` takes the chosen weapon) |
| `Q` | the last weapon |
| `E` | use: push / pull a box |
| `F` | flashlight |
| `O` | auto bunny hop on / off |
| `I` | Ultimate Bunnyhop: level 1 / 2 / 3 / off |
| `L` | classic bunny hop on / off: no help, you time every jump and strafe in the air yourself |
| `P` | speedometer |
| `F6` / `F7` | quick save / quick load |
| `~` | console (`thirdperson`, `firstperson`, `sv_cheats 1`, `give`, `impulse 101` ...) |
| `Esc` | Half-Life's menu |

After death: wait until CJ has fallen, let go of every key, then press any key - the newest save is loaded.
In vehicles every key is San Andreas' own. Keys can be changed in Esc > Options > Keyboard; other settings:
`%LOCALAPPDATA%\HLAndreas\hlandreas.ini`.

**Language:** English by default - the menus and texts are Half-Life's own English ones (`valve\resource`). Another
language your Half-Life has: `Language=russian` (or `spanish` ...) under `[game]` in `hlandreas.ini`.

## Uninstall
Delete the HL Andreas folder and `%LOCALAPPDATA%\HLAndreas`. The game folders were never changed.

## Reporting a problem
Open an issue on GitHub (https://github.com/gamefusion23/hl-andreas/issues) with your San Andreas version, what you did and what happened, and attach
`%LOCALAPPDATA%\HLAndreas\hlandreas.log`. Its folder paths may show your Windows user name - you can blank it out
before you post the log.

## Known limits
- Only the PC versions 1.0 US and 1.01 EU of San Andreas. Single player only.
- Half-Life's creatures appear only in Black Project: vortigaunts, headcrabs and the G-Man. Everywhere else San
  Andreas' own people stay.
- Very high bunny hop speeds can outrun San Andreas' world streaming.

## License
HL Andreas is free to download and play. All rights to the HL Andreas code are reserved by its author; no open-source
license is given. This covers only HL Andreas itself, not the games, their content or their trademarks.
Third-party components: see `THIRD_PARTY_NOTICES.txt` and `CREDITS.md`.
