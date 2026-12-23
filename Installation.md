## Install

1. Download `HF-Blade-<version>.zip` from the [Releases](https://github.com/Tunakal/hf-blade/releases/latest) page.
2. In Steam, right-click the game > **Manage** > **Browse local files**.
3. Unzip these four files into that folder, next to `METAL GEAR RISING REVENGEANCE.exe`:
   - `dinput8.dll`: the mod
   - `hfblade-launcher.exe`: the settings launcher
   - `hfblade.ini`: the settings
   - `hfblade-banner.jpg`: the launcher's banner
4. Run `hfblade-launcher.exe`. On its first start it asks which theme you want (Raiden blue or
   Jetstream Sam red). Pick your settings, then press **Save & Play**. Starting the game from the
   Steam library also works, because the mod always reads the ini.
5. Playing with a DualSense? Turn Steam Input off for the game: see [[DualSense]].
6. In the game's graphics settings choose **1920x1080** and **fullscreen**. The mod renders that
   option at your screen's resolution, so 16:10 and ultrawide screens get a full picture without
   black bars. On a 1920x1080 screen nothing changes.

To check that the mod is running, start the game once, then open the launcher. Its **Play** page shows
what the mod reported at that start: "HF Blade 0.4.1 active", or which check failed. The **Log** page
(or `hfblade.log` in the game folder) lists every patch that was applied.

## Steam Deck and Linux (Proton)

Proton uses its own `dinput8.dll` unless told otherwise. In Steam, right-click the game >
**Properties** > **General** > **Launch options**, and enter:

```
WINEDLLOVERRIDES="dinput8=n,b" %command%
```

The project author has not tested HF Blade under Proton yet. Reports are welcome.

## Update

Copy the new `dinput8.dll` and `hfblade-launcher.exe` over the old ones. You can keep your
`hfblade.ini`; new settings start at their defaults. If the launcher's Play page says the last start
ran an older version, the old `dinput8.dll` is still in the game folder.

- **From 0.1.2 or older:** also set `EffectTimingFix=0` under `[Fixes]`.
- **From a version before the rename:** an older `mgr-hfr.ini` is copied to `hfblade.ini` automatically.

## Uninstall

Delete the four files (and `hfblade.log` if it is there). The game's own files are never changed.

## Your save

The mod never writes to your save file. Keeping a backup is still a good idea while it is a work in
progress.

## Requirements

- The Steam version of the game.
- To see more than 60 fps you need a screen above 60 Hz, and V-Sync off (the default,
  `FullscreenVSync=0`). Check that dgVoodoo or the graphics driver does not force V-Sync on.
- Above 165 fps you need a fast CPU: the frame limiter mostly spins at 240 to 360 fps.

## Build it yourself

You need Visual Studio 2022 with the C++ x86 tools.

1. Run `build.bat`. It produces `build\dinput8.dll` and `build\hfblade-launcher.exe`.
2. Run `py -3 tools/make_release.py` for the zip.

On Linux, `./build.sh` builds `build/dinput8.dll` (not the launcher) with clang-cl, lld-link and Wine's
headers.
