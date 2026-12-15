Since version 0.3.0 the mod can use a DualSense directly, without Steam Input or DS4Windows. You get
adaptive triggers, haptics and PlayStation button icons.

## Set it up

1. In Steam, right-click the game > **Properties** > **Controller**, and choose **Disable Steam Input**.
2. Close DS4Windows and similar programs, and disconnect other controllers. If another controller is in use,
   the game keeps using that one.
3. Connect the DualSense, best with a **USB cable**: haptics only work over USB.
4. Start the game. The button prompts now show PlayStation icons, and L2 has a wall.

The launcher's **DualSense** page shows how the controller was connected in the last game. It also warns
you if Steam Input had taken it.

## What you feel

| When | What happens |
| --- | --- |
| L2, before Blade Mode | A wall that gives way as Blade Mode starts. It is softer when no fuel cell is full |
| Cutting in Blade Mode | One sharp snap per cut, and L2 kicks back once |
| Holding Blade Mode with little energy | A slow pulse in L2 (below 20%) |
| R2 | A light resistance, with a running rhythm during ninja run |
| Bullets deflected while running | A short metallic ring, left and right in turn |
| Hits, explosions, zandatsu | Haptics that follow the strength and length of the game's own rumble |

The triggers are loose while the game is in a menu or not in front.

The effects assume the game's default buttons: Blade Mode on L2 and ninja run on R2.

## USB and Bluetooth

| | USB | Bluetooth |
| --- | --- | --- |
| Buttons, sticks, icons | yes | yes |
| Adaptive triggers | yes | yes |
| Vibration | haptics | plain rumble |

## Buttons

| DualSense | In the game (Xbox name) |
| --- | --- |
| cross, circle, square, triangle | A, B, X, Y |
| L1 / R1, L2 / R2, L3 / R3 | LB / RB, LT / RT, LS / RS |
| OPTIONS | START |
| CREATE or the touchpad button | BACK |

## Settings

They are on the launcher's **DualSense** page, or under `[Controller]` in `hfblade.ini`: see
[Settings: Controller](Settings#controller).

## Something is missing

- **Nothing special happens, or the icons are the Xbox ones.** Steam Input or another controller is in use.
  An Xbox controller that is switched on counts too, also one paired over Bluetooth that you are not holding.
  Open the launcher's DualSense page, or look for a line that starts with `DualSense:` in `hfblade.log`.
- **The triggers work, but the vibration is plain.** Use a USB cable. If you already do, Windows must show the
  controller as a sound output device with four channels; `hfblade.log` says so if it does not.
- **The triggers stay stiff after a crash.** Reconnect the controller, or start the game again.

Tested over USB and Bluetooth. Not tested yet: the DualSense Edge and Linux / Proton. If you try one,
[tell me how it went](https://github.com/Tunakal/hf-blade/issues/new/choose) and attach `hfblade.log`.
