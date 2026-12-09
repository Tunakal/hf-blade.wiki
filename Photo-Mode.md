Press **F10** during gameplay. The world freezes where it is (enemies, sparks and flying pieces
included), game sounds and music pause, and the camera comes loose. Press **F10** again to continue
exactly where you stopped.

## Taking the picture

1. Frame your shot with the menu open.
2. Press **Tab** (controller: **Back**) to hide the menu.
3. Take the picture with **F12** (Steam) or **PrtSc** (ReShade, if installed).

> Hide the menu first. The menu, its hint bar and the grid are drawn on the screen, so Steam and
> ReShade would capture them too. Letterbox bars stay in the picture on purpose: they frame the shot.

## The menu

The menu sits on the left. With it open:
- the mouse moves a pointer, and holding the **right mouse button** lets you look around;
- **arrow keys** or the **D-pad** pick a setting and change it;
- **Enter** or **A** confirms;
- **LB / RB**, or the `[` / `]` keys, switch pages.

### Camera
- Field of view, roll, move speed, mouse speed, invert Y.
- **Orbit** turns the camera around the point the game camera was aiming at when photo mode began,
  usually Raiden. W / S change the distance, A / D circle around, Space / Ctrl raise or lower the centre.
- **Portrait** rolls the camera 90°, for vertical shots.
- **Reset roll and field of view**, and **Back to the start position**.
- **Three camera slots.** Save an angle, try another, then load the first one back.

### Time
- **Step one frame** moves the frozen world forward by 1/60 s. Step through a cut, a parry or a
  lightning flash until the moment is right. Hold the key to keep stepping.
- **Slow motion** lets the world run at 5, 10, 25 or 50% instead of frozen.

  > While slow motion runs, enemies keep acting and you cannot move Raiden. Keep it short in a fight.

### View
- **Game HUD** on or off.
- **Grid:** thirds, golden ratio or centre lines, to help composition. It hides with the menu.
- **Letterbox:** 2.39:1, 1.85:1, 4:5 or 1:1 bars.
- **Hint bar** on or off.

### Keys
A list of every control, inside the game.

## Controls

| Action | Controller | Keyboard + mouse |
| --- | --- | --- |
| Move | Left stick | W A S D |
| Up / down | RT / LT | Space / Ctrl |
| Look | Right stick | Mouse (menu open: hold right button) or arrow keys |
| Roll | LB / RB | Q / E |
| Zoom (FOV) | D-pad up / down | Mouse wheel, Z / X or Page Up / Page Down |
| Step one frame / slow motion | D-pad right / left | F / G |
| Faster / slower | L3 (faster) | Shift (faster) / Alt (slower) |
| Load camera slot 1 to 3 | (menu) | 1 / 2 / 3 |
| Orbit / portrait | (menu) | O / P |
| Reset roll and FOV | Y | R |
| Show / hide game HUD | X | H |
| Show / hide the menu | Back | Tab |
| Exit photo mode | F10 | F10 |

With the menu open, the D-pad and LB / RB work the menu instead of the camera.

Looking slows down as you zoom in, so small adjustments stay precise.

## Settings

The menu saves its settings to `hfblade.ini` when you leave photo mode. See
[Settings: PhotoMode](Settings#photomode) for every key.

## Tips

- **Catching a cut:** enter photo mode during the attack. Then step frame by frame with **F**
  (or D-pad right) until the blade, the sparks or the slice line are where you want them.
- **Clean background:** turn the game HUD off (it is off by default in photo mode). If an element still
  shows, see `HideLayers` on the [[Settings]] page.
- **High resolution and filters:** use ReShade for depth of field, colour and sharpening, and the
  launcher's supersampling for a cleaner image. HF Blade's photo mode works with both.
