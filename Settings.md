All settings live in `hfblade.ini` next to the game's exe. The launcher edits most of them; the rest can
be changed by hand. Changes apply the next time the game starts. The exception is cheats, which apply to
the running game within about a second.

## The launcher

`hfblade-launcher.exe` has a sidebar with these pages. Every setting has a short description under it.

| Page | What you set there |
| --- | --- |
| **Play** | A summary of your settings, and **Save & Play** (starts the game through Steam) |
| **Gameplay** | FPS (30, or a preset from 60 to 360), menu FPS, VSync in fullscreen, the timing fixes, QTE ease, kept pieces and bodies |
| **Display** | Render size, aspect-correct FOV, HUD proportions, supersampling |
| **Effects** | Film grain, Ripper Mode and Blade Mode glow, screen shake (since 0.4.3) |
| **Controller** | PlayStation button icons, quick weapon switch |
| **DualSense** | Direct use, adaptive triggers, haptics, vibration strength; how it was connected in the last game |
| **Photo Mode** | Turn it on or off; the main controls |
| **Cheats** | Infinite health, fuel cells and repair items |
| **Launcher** | Theme (Raiden blue / Jetstream Sam red), language, opening animation, sound |
| **Log** | The last lines of `hfblade.log` |

**Supersampling** (Display page, factor 1.78x or 2.25x) renders the game larger than the screen and
shrinks it, for a cleaner image. It can cost a lot of fps: in one test, 2.25x on a laptop RTX 5070 Ti
went from about 200 to 110 fps.

## In game

| Key | What it does |
| --- | --- |
| **F8** | Next FPS preset, saved to the ini |
| **F9** | Switch between the mod's frame rate and the original 60/30 fps |
| **F10** | [[Photo Mode]] |

## [General]

| Key | Default | Meaning |
| --- | --- | --- |
| `Enabled` | 1 | 0 turns off every patch |
| `TargetFPS` | 120 | Gameplay frame rate, 30 to 360. Presets: 60, 90, 120, 144, 165, 240, 360. Below 60 needs version 0.3.1; F8 skips 30 |
| `MenuFPS` | 0 | Frame rate of scenes the game runs at 30 fps (menus and others). 0 = same as `TargetFPS`, 30 = original |
| `TitleFPS` | 0 | Title screen cap. 0 = same as `MenuFPS` |
| `HighFrameRate` | 1 | 0 turns off only the frame-rate patches; display patches still apply |
| `SkipLogos` | 0 | 1 = skips the six start-up logos (about 24 s); the game still loads as usual. Also in the launcher (Gameplay page). Since 0.3.4 |
| `EyeAdaptFix` | 1 | Automatic brightness adapts at its 60 fps speed and no longer makes the game wait for the graphics card every frame. A large fps gain with dgVoodoo. 0 = as in the game. Since 0.3.2 |
| `PreciseFrameTime` | 1 | Measures frame time with a double-precision clock, so long sessions stay smooth |
| `ToggleKey` | 120 (F9) | Key that switches to the original 60/30 fps and back. 0 = none |
| `PresetKey` | 119 (F8) | Key for the next FPS preset. 0 = none |
| `LogStats` | 1 | Writes fps, the frame multiplier and frame times to the log every 600 frames. 2 = also counts slow motion and some QTEs separately |
| `LogInput` | 0 | Diagnostic: logs button press counts |

Keys are Windows virtual-key codes in decimal (F8 = 119, F9 = 120, F10 = 121).

## [Fixes]

| Key | Default | Meaning |
| --- | --- | --- |
| `QteFix` | 1 | Button-mash QTEs (Sundowner's shield and others) run in real time |
| `QteEase` | 60 | How much of the original mash-gauge drain to keep at high fps, 10 to 100%. Lower is easier |
| `BladeModeFix` | 1 | Blade Mode slow motion and its synced animations at real-time speed. Since 0.3.5 also the final Armstrong QTE and his attack with the wreckage |
| `SlowMoFix` | 1 | Timed slow-downs and hit-stop last as long as at 60 fps |
| `JumpFix` | 1 | Jumps reach the same height and distance as at 60 fps |
| `CameraTurnFix` | 1 | The right-stick camera turns at the same speed at any frame rate |
| `RumbleFix` | 1 | Controller rumble lasts as long as at 60 fps, with any controller |
| `InputWindowFix` | 1 | Stick moves such as forward, forward + attack, 360-degree spins and the attack buffers have the same time window as at 60 fps. Since 0.3.4 |
| `CameraFollowFix` | 1 | The follow camera catches up with Raiden at the same speed as at 60 fps. Since 0.4.0 |
| `EnemyTimingFix` | 1 | Timers, fades and eases of enemies, bosses, the player and the camera run in real time. Since 0.4.0 |
| `MoreTimingFix` | 1 | The second part of those timers. 0 = only this part off, to find a fault. Needs `EnemyTimingFix=1`, except for its HUD and menu part. Since 0.4.0 |
| `EnemyDecisionFix` | 1 | Enemies decide to attack as often per second as at 60 fps. Needs `EnemyTimingFix=1`. Since 0.4.0 |
| `MoveSpeedFix` | 1 | Leaps, throws, dashes and aim of enemies, bosses and Raiden go as far as at 60 fps. Needs `EnemyTimingFix=1`. Since 0.4.1 |
| `TurnSpeedFix` | 1 | Characters turn, and homing missiles steer, as fast as at 60 fps. Needs `EnemyTimingFix=1`. Since 0.4.1 |
| `GroundFix` | 1 | Raiden keeps his feet on uneven ground as at 60 fps. Since 0.4.1 |
| `LogoMovieFix` | 1 | The main-menu logo never runs faster than its own 30 pictures per second. Since 0.4.1 |
| `EffectTimingFix` | 0 | 1 = particles update at 60 Hz, so blood on the floor lasts as in the original. Off by default because sword trails and attack telegraphs then lag behind |

## [Display]

| Key | Default | Meaning |
| --- | --- | --- |
| `Width`, `Height` | 0, -1 | Size the game's "1920x1080" option is rendered at. `Height=-1` = your screen's resolution; `Height=0` = unchanged. Examples: 1920x1200, 2560x1080, 3440x1440, 5120x1440 |
| `VertPlusFov` | 1 | Aspect-correct FOV: taller screens see more above and below, wider ones keep the game's Hor+ |
| `HudAspect` | 1 | HUD and menus keep their 16:9 proportions in the centre of the screen |
| `LogUiOrder` | 0 | Diagnostic for flickering menus: logs what the menus and the HUD draw. The log grows quickly, so set it back to 0 afterwards. Since 0.4.1 |
| `ScreenShake` | 100 | Camera shake from hits and explosions, in percent. 0 = none |
| `FilmGrain` | 1 | The fine noise over the whole picture. 0 = off. Since 0.4.3 |
| `RipperGlow` | 1 | The red edges in Ripper Mode. 0 = off. Since 0.4.3 |
| `BladeModeGlow` | 1 | The blue frame with dots in Blade Mode and slow motion. 0 = off. Since 0.4.3 |
| `FullscreenVSync` | 0 | 0 = the frame limiter paces the game; 1 = V-Sync at the screen's refresh rate |
| `ButtonIcons` | 0 | 0 = Xbox (the game's own), 1 = PlayStation (drawn by HF Blade). A DualSense used directly gets the PlayStation icons either way |
| `Supersample`, `SupersampleFactor` | 0, 225 | Supersampling on/off and its factor (178 or 225). Set them in the launcher |

## [Controller]

For a DualSense used directly, without Steam Input: see [[DualSense]].

| Key | Default | Meaning |
| --- | --- | --- |
| `DualSense` | 1 | 1 = use a DualSense directly when no other controller is in use |
| `AdaptiveTriggers` | 1 | Trigger effects on L2 and R2 |
| `Haptics` | 1 | Detailed haptics, over USB only. 0 = plain rumble |
| `HapticStrength` | 100 | Strength of haptics and rumble on the DualSense, 0 to 200% |
| `BladeModeRumble` | 60 | How much of the game's own rumble to keep in Blade Mode on the DualSense, 0 to 100%. Cuts have their own effect |
| `LogPad` | 0 | Diagnostic: logs every rumble request of the game |
| `PollEmptySlots` | 0 | 1 = asks empty controller slots every frame, as the game does. 0 = once a second, which saves about 0.1 ms per slot and frame |

## [Debris]

| Key | Default | Meaning |
| --- | --- | --- |
| `KeepLastCuts` | 2 | Pieces of your last N cuts stay on the ground, 0 to 16. 0 = original game |
| `KeepCorpses` | 3 | Bodies of the last N killed enemies stay, 0 to 8. Covers the common cyborg soldiers and one other type so far |
| `KeepGekko` | 0 | 1 = keep GEKKO bodies and pieces too. Off by default: they are large and cost fps |
| `LogDebris` | 0 | Diagnostic logging |

"Kill all enemies" objectives complete as soon as the last enemy is dead, even with bodies lying around.
The target of a zandatsu still disappears as in the original game.

## [PhotoMode]

| Key | Default | Meaning |
| --- | --- | --- |
| `Enabled` | 1 | Photo mode on or off |
| `Key` | 121 (F10) | The photo-mode key |
| `Menu` | 1 | Show the menu when photo mode starts |
| `SpeedCmPerSec` | 400 | Camera speed. Shift = x4, Alt = x0.25 |
| `MouseSensitivity` | 100 | Mouse look speed in percent, 10 to 400 |
| `MouseInvertY` | 0 | 1 = moving the mouse up looks down |
| `SlowMotionPercent` | 25 | 5, 10, 25 or 50 |
| `PauseAudio` | 1 | Pause sound effects, voices, ambience and music |
| `Grid`, `Letterbox`, `HintBar` | 0, 0, 1 | Saved from the menu's View page |
| `HideLayers` | (empty) | More HUD layers to hide, hex, comma separated. To find one, hide the HUD in photo mode and press M / N: each press hides one more layer and `hfblade.log` names it |

## [WeaponSwitch]

Experimental and off by default. Since 0.3.4 the game stands still for a moment while the new weapon loads, as in the game's own
menu; before, switching right after a boss-weapon attack could crash the game. `Debug=1` under `[WeaponSwitch]` logs every step.

| Key | Default | Meaning |
| --- | --- | --- |
| `Enabled` | 0 | One button cycles the unique (heavy attack) weapon through the ones you own |
| `PadButton` | 2 | XInput button: 2 = D-pad down, 1 = up, 4 = left, 8 = right, 64 = L3, 128 = R3 |
| `Key` | 0 | Optional keyboard key (virtual-key code). 0 = none |
| `QuietMs`, `SettleMs` | 300, 750 | How long Raiden must be idle before the switch |
| `Freeze` | 1 | Stops the world while the new weapon loads, as the game's menu does. 0 can crash the game: for tests only. Since 0.3.4 |
| `IdleReset` | 1 | Restarts Raiden's idle after the switch, so he does not sink into the floor. Since 0.3.4 |
| `Debug` | 0 | 1 = writes every step of the switch to `hfblade.log` (for bug reports) |

## [Cheats]

All off by default. They apply to the running game within about a second, and stop at once when
turned off. The mod never writes to your save.

| Key | What it does |
| --- | --- |
| `InfiniteHealth` | Health is kept full. Falls and scripted deaths still kill |
| `InfiniteFuelCells` | Fuel cells (Blade Mode and Ripper Mode energy) are kept full |
| `InfiniteRepairItems` | Repair Units and Electrolyte packs are not used up (you need at least one) |

Only tested with Raiden in the main story.

## [Launcher]

| Key | Default | Meaning |
| --- | --- | --- |
| `Theme` | (asked) | 0 = Raiden (electric blue), 1 = Jetstream Sam (red). Missing = the launcher asks on its next start |
| `Intro` | 2 | Opening animation: 0 = off, 1 = single cut, 2 = flurry of cuts |
| `Sound` | 1 | Cut sounds. Put your own `.mp3` or `.wav` files in a `hfblade-sounds` folder to replace the built-in ones |
| `Language` | auto | Launcher language: `auto` follows Windows, or `en`, `tr`, `es`, `pt-BR`, `fr`, `de`, `it`, `ru`, `pl`, `ja`, `zh-CN`. Also the globe button at the top right |

To use your own launcher picture, put `hfblade-launcher-art.jpg` (or `.png`) next to the launcher.
