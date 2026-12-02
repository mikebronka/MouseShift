# Changelog

Version numbers: fixes raise the last number (0.1.1), feature releases raise the middle number (0.2.0), and 1.0.0 will be the first stable release.

## 0.4.1

- New: `/mouseshift status` opens a report to copy when something does not work: your buttons and what they are bound to right now, the layers, movement protection, loaded addons, the last 40 events (rebuilds, combat, loading screens) and the last 12 presses of your buttons. It flags when another addon has taken over an assigned button or a layer key, and whether a held layer's button is really still held. The last report is kept in MouseShift's saved variables file after `/reload`. A small **Status report** link at the bottom of the settings window opens the same report.

## 0.4.0

- New: **Movement protection**. A button in the settings window opens a list of the keys that move your character, taken from your own key bindings. Tick a key to protect it: it always moves you, and MouseShift never changes what it does. Untick it to reach its Shift, Ctrl and Alt keybinds with MouseShift, for example `Shift-Q` when `Q` strafes. Walking, strafing and turning keys are protected by default, the jump key is free, as in 0.3.3.
- New: tooltips. Point at a field, a button or an option to see what it does. Point at the number of bindings to see which keys a layer uses and which protected keys it skips, and why.
- New: `/mouseshift list` also shows the keys each layer skips.
- Buttons of action bar addons show readable names in tooltips and in `/mouseshift list`, for example "Bartender button 13" instead of "CLICK BT4Button13:Keybind".
- Keybinds with modifiers are written out in tooltips, for example "Shift-Spacebar" instead of "s-Spacebar".

## 0.3.3

- Fixed: since 0.3.2, keybinds on the jump key, such as `Shift-Space` or `Ctrl-Space`, no longer worked with MouseShift. The jump key is available to layers again.
- The fix from 0.3.2 stays: keys that walk, strafe or turn your character are still never taken over, so your character never keeps walking by accident. With the game's default keys these are `W`, `A`, `S`, `D`, `Q`, `E` and the arrow keys. A Shift, Ctrl or Alt keybind on one of them, such as `Shift-Q`, still works with the real modifier key. Version 0.4 will add an option to turn this protection off.

## 0.3.2

- Fixed: pressing the assigned button while walking could leave the character walking after the movement key was released. This happened when a movement key, such as `W`, also had a Shift, Ctrl or Alt keybind (for example `Ctrl-W`): the layer took the key over while it was held, so the game never saw it released for movement.
- Keys that move your character (forward, back, strafe, turn, jump and so on) now keep moving it on every layer. Their Shift, Ctrl and Alt keybinds are still reached with the real modifier keys.

## 0.3.1

- Fixed: with the cursor over a unit frame (your own, party, raid or target frame), holding the assigned mouse button gave the plain keybind instead of the Shift, Ctrl or Alt one. The game's unit frames take mouse buttons 4 and 5 for themselves; MouseShift now tells them to let the assigned mouse buttons pass through, so mouseover casting on frames works.
- This works for the middle button and mouse buttons 4 and 5, with the game's own frames and with unit frame addons. The game allows it only out of combat, so frames created during a fight are updated when it ends.

## 0.3.0

- New minimap button: click it to open the settings window. Drag it to move it around the minimap.
- Show or hide it with the new **Show minimap button** checkbox in the settings window, or with `/mouseshift minimap`.
- When another addon has loaded the LibDBIcon library, the button is made with it, so interfaces that gather minimap buttons into a bar (ElvUI, EllesmereUI and others) include MouseShift too. MouseShift itself still ships without libraries.

## 0.2.1

- MouseShift now shows in the addons list next to the minimap in WoW Forever too, not only in Retail. Click it to open the settings.
- The entry shows a short tooltip when you point at it.
- The entry is registered as soon as the addon loads, so lists built early by the game or by other addons include it.

## 0.2.0

- Any key can now be a modifier, not only a mouse button. This makes MMO mice whose side buttons send keyboard keys (such as the Razer Naga) work with MouseShift.
- New way to assign: click a field, then press the mouse button or key you want. The cursor can be anywhere. Nothing is assigned without clicking the field first, so a stray click cannot change your settings.
- Escape, Enter, movement keys and the real Shift, Ctrl and Alt keys cannot be assigned, so the game stays usable.
- While a field waits, the button or key pressed does not reach the game, so nothing is cast by accident. Left-click or Escape cancels.
- A layer no longer stays on when a mouse button is released while the game window is not focused, for example after Alt-Tab. Out of combat, MouseShift notices the released button and switches the layer off.
- Every layer is switched off after a loading screen, so a key or button released during it cannot leave a layer on.
- The mouse wheel cannot be assigned, because it has no release event.
- The left and right mouse buttons, and any mouse button used for the camera or for turning, can never be assigned or changed, under any name the game uses for them. Saved settings that contain one are removed on login.

## 0.1.0

First release.

- Use any extra mouse button as Shift, Ctrl or Alt.
- Hold two or three assigned buttons together for combined layers such as Ctrl-Shift.
- Assign a button by clicking the field in the settings window with it.
- Mirrors your existing Shift, Ctrl and Alt bindings, including bindings set by action bar addons.
- Works in combat. Settings can be changed out of combat only.
- Movement keys, the left and right mouse buttons and Escape are never taken over.
- Settings window: `/mouseshift`, the addons button next to the minimap, or Options > AddOns > MouseShift.
- Commands: `/mouseshift list`, `/mouseshift reset`, `/mouseshift help`.
