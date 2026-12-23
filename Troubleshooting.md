## First checks

- **Is the mod running?** The launcher's **Play** page shows, next to the in-game keys, what the mod
  reported the last time the game started. For the details open the launcher's **Log** page or
  `hfblade.log` in the game folder. Every start writes a line per patch. If a check fails (another game version, another mod in the same
  place), HF Blade leaves that one feature off and says so in the log, instead of breaking the game.
- **Frame-rate problem?** Press **F9** in game to switch to the original 60 fps. If the problem goes
  away, it comes from the high frame rate; say so when you report it.

## Common problems

**The game stays at 60 fps.**
- You need a screen above 60 Hz. V-Sync must be off; this is the default, `FullscreenVSync=0`.
- Make sure dgVoodoo or the graphics driver does not force V-Sync on.
- In the game's settings choose **1920x1080** and **fullscreen**.

**"Game exe not found" in the launcher.** The launcher must be in the game folder, next to
`METAL GEAR RISING REVENGEANCE.exe`.

**"Could not save the settings".** Windows does not let the launcher write `hfblade.ini`, usually
because the game is under Program Files or the file is read-only. Clear the file's **Read-only** box
(right-click > Properties), or start the launcher once with right-click > **Run as administrator**.

**"Last start: unknown game version, mod inactive".** HF Blade supports the current Steam version of
the game. Other versions are left alone; open an issue with `hfblade.log`.

**The game runs in slow motion with a frame limit of 30.** Use version 0.3.1 or newer and choose 30 fps in the
launcher instead of limiting the game from outside (SteamOS, the graphics driver). Values in between, such as
`TargetFPS=40`, can be set in `hfblade.ini`, but are not tested.

**Steam Deck or Linux: nothing changes in game.** Set the launch options to
`WINEDLLOVERRIDES="dinput8=n,b" %command%` (see [[Installation]]).

**The DualSense has no adaptive triggers or haptics.** Steam Input or another controller is in use, or the
controller is on Bluetooth (no haptics there). See [[DualSense]].

**A DualShock 4 does nothing.** The game reads controllers only through XInput, so a DualShock 4 works only
through Steam Input or DS4Windows.
- Turn on Steam Input: in Steam, right-click the game > **Properties** > **Controller** >
  "Enable Steam Input".
- When the controller reaches the game, `hfblade.log` shows `Controllers: XInput slots 0 connected.`
- For PlayStation button icons in game, set **PlayStation button icons** on the launcher's Controller page.

**Antivirus removed `dinput8.dll`.** Some antivirus products flag DLL mods that load into a game and
patch its memory. This is a false positive; Kaspersky has been seen doing it.
- Add an exclusion for the game folder.
- Or build the mod from source (see [[Installation]]).

**A QTE fails at a high frame rate.** Press **F9** to switch to 60 fps for that moment, then F9 again.

**Something moves too fast or too slowly.** Press **F9** (original 60/30 fps) to compare. If it is only wrong with the mod's
frame rate, set `MoveSpeedFix`, `TurnSpeedFix`, `MoreTimingFix`, `EnemyDecisionFix`, `EnemyTimingFix` and `CameraFollowFix` under `[Fixes]` to 0 one at a time,
restarting the game each time, and open an issue with the one that helps. Version 0.4.0 changed about 2,500 timers.

**Menus or the HUD flicker.** Set `LogUiOrder=1` under `[Display]` (add the line if it is not there), play until it flickers and
quit the game. Attach `hfblade.log` to [issue 4](https://github.com/Tunakal/hf-blade/issues/4) and set it back to 0. Needs 0.4.1.

**The next area does not load after a fight.** Fixed in 0.4.0.

**The game crashes.** Open an issue and attach `hfblade.log`. If Windows wrote a crash dump to
`%LOCALAPPDATA%\CrashDumps` (`METAL GEAR RISING REVENGEANCE.exe.*.dmp`), attach that too: it shows
where the crash happened.

**Photo mode: the menu is in my screenshot.** Press **Tab** (controller: **Back**) to hide it before
you take the picture. See [[Photo Mode]].

## Other mods and tools

- **ReShade:** works together with HF Blade. In photo mode, take screenshots with ReShade's key (PrtSc)
  or Steam's F12.
- **Frouk's Mod Loader and Ultimate ASI Loader:** use version 0.4.0 or newer; before, the game stopped at start-up with
  "No current context". Keep HF Blade as `dinput8.dll` and rename Ultimate ASI Loader to `winmm.dll`. If Alt+F2 does not open the
  Mod Loader menu, set `GUIHotkey=129` and `GUIHotkey.Modifier=157` in `MGRModLoaderSettings.ini`.
- **dgVoodoo 2:** works together with HF Blade. Make sure it does not force V-Sync on. Use version 0.3.2 or newer:
  before, the game's automatic brightness cost a lot of fps with dgVoodoo.
- **[File Limit Disabler](https://www.nexusmods.com/metalgearrisingrevengeance/mods/444) (v1.2):**
  compatible (checked statically). Save your settings in the launcher, then start the game with the
  File Limit Disabler exe as that mod describes.
- **[PC Fix by Steam006](https://community.pcgamingwiki.com/files/file/3197-metal-gear-rising-revengeance-pc-fix-by-steam006):**
  not tested. Both change the frame rate and resolution; if you use both, turn off PC Fix's FPS and
  resolution options.
- **Linux / Steam Deck (Proton):** the mod can be built on Linux (`build.sh`, contributed by
  guidocella). The project author has not tested it under Proton.

## Known issues

- **Quick weapon switch (experimental, off by default):** before 0.3.4, switching shortly after a boss-weapon
  attack (for example with L'Étranger) could crash the game; 0.3.4 fixes it. 0.3.5 fixes one more crash, when the new weapon
  took more than 3 seconds to load. If it still happens, set `Debug=1`
  under `[WeaponSwitch]` and send `hfblade.log`.
- The DualSense Edge is not tested yet.
- Blood on the floor fades sooner above 60 fps. `EffectTimingFix=1` fixes that, but
  makes sword trails lag behind.
- PlayStation button icons: the controls screen still shows the Xbox controller drawing.
- Photo mode slow motion: enemies keep acting while the world runs.
- Ultrawide was tested at 2560x1080 on a 16:10 screen, not on a real ultrawide monitor.

## Reporting a problem

[Open an issue](https://github.com/Tunakal/hf-blade/issues/new/choose) with:
- `hfblade.log` from the game folder;
- your graphics card and screen resolution;
- what you did and what happened.

Ideas are welcome too; choose "Feature request".
