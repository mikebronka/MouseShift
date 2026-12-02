# Troubleshooting

[Documentation](README.md) › Troubleshooting

## It works, then stops until /reload

Type `/mouseshift status` the moment it stops, before `/reload`, and send the report (see [Still stuck?](#still-stuck)). The report shows whether another addon took over your button and what happened just before.

## Holding the button does nothing

- Check that the button is assigned: `/mouseshift` should show it in the field.
- Check that you have keybinds on that layer. The number next to the field, for example *24 bindings*, shows how many. `/mouseshift list` shows every key.
- Keybinds with Shift are needed for the Shift layer. If you have none, set them in the game's key bindings menu: hold the real Shift and press the key.

## Over a unit frame I get the plain keybind

Unit frames (your own, party, raid and target frames) take mouse buttons 4 and 5 for themselves, so the button never reached MouseShift while the cursor was over a frame. Since version 0.3.1 MouseShift lets the assigned mouse buttons pass through unit frames. Update to the latest version.

- This works for the middle button and mouse buttons 4 and 5. The game cannot pass higher mouse buttons through frames; use one of these three, or a keyboard key, as the modifier.
- Keyboard keys used as modifiers were never affected.
- The game allows this only out of combat. Frames created during a fight, for example when someone joins the group, are updated as soon as combat ends.

## My character keeps walking after I release W

Fixed in version 0.3.2. It happened when a movement key also had a Shift, Ctrl or Alt keybind, such as `Ctrl-W`, and you pressed the MouseShift button while walking. Update to the latest version. Walking keys now always move your character, and their modifier keybinds are reached with the real modifier key.

## Shift-Q, Ctrl-E or another keybind on a movement key does nothing

The key is a protected movement key: it always moves your character, and its Shift, Ctrl and Alt keybinds work with the real modifier key. With the game's default keys these are `W`, `A`, `S`, `D`, `Q`, `E` and the arrow keys. Point at the number of bindings next to a field to see which keys a layer skips.

![Tooltip with the keys of the Shift layer and the skipped key A](images/layer-tooltip.png)

To use such a keybind with MouseShift, open **Movement protection** in the settings window and untick the key. See [How it works](how-it-works.md#movement-protection) for what that changes.

## Shift-Space or Ctrl-Space stopped working in 0.3.2

Version 0.3.2 also kept the jump key out of every layer, which was not needed. Fixed in version 0.3.3: update to the latest version.

## Quick Keybind Mode saves the plain key

When you set keybinds in Quick Keybind Mode (or the key bindings menu), the game reads the real Shift, Ctrl and Alt keys. Holding the MouseShift button there gives the plain key. Hold the real modifier on the keyboard while you set the keybind. After that, the MouseShift button reaches it as usual.

## A macro with `[mod:shift]` does not react

Macro conditions check the real Shift key, which MouseShift does not press. Move the alternative to its own Shift keybind. See [How it works](how-it-works.md#what-is-not-possible).

## Shift-click on raid frames does not work

Click-casting needs the real Shift key. MouseShift works with keys, including mouseover healing. See [Healers](healers.md).

## A key keeps doing its Shift action after I released the button

This can happen when a keyboard key used as a modifier is released while the game window is not focused, for example after Alt-Tab. Press that key once and it is fixed. Mouse buttons are fixed automatically within a second out of combat.

## The window refuses a key or button

| Message | Reason |
| --- | --- |
| *cannot be used as a modifier* | Escape, Enter, Print Screen, the mouse wheel, or the left or right mouse button. These keep the game usable. |
| *is used for movement* | The key moves your character, or the mouse button turns the camera. |
| *Shift, Ctrl and Alt themselves cannot be used* | The real modifier keys cannot be modifiers for themselves. |
| *Settings cannot be changed in combat* | Leave combat first. The game blocks keybind changes from addons in combat. |

## My mouse button did something else before

The window tells you what was bound to the button when you assign it. MouseShift covers that keybind while the button is assigned. Click **Clear** and the old keybind is back.

## My side buttons send numbers or the numpad

See [MMO mice](mmo-mice.md), including the Shift and numpad trap in Windows.

## The left mouse button only turns the camera now

That is how the game works: the left button turns the camera, the right button turns the character. If a right click moves your character to where you clicked, the game's **Click-to-Move** option is on (Options › Controls). MouseShift never changes game options, and it can never take over the left or right mouse button.

## I cannot find the minimap button

- It may be hidden. Open the settings with `/mouseshift` and tick **Show minimap button**, or type `/mouseshift minimap`.
- Your interface may gather minimap buttons into a bar or a menu (ElvUI, EllesmereUI and others). Look for MouseShift there.
- The settings are also in the game's list of addons behind the addons button next to the minimap, and in Options › AddOns › MouseShift.

## How do I remove everything?

Type `/mouseshift reset`, or click **Clear** on every field. To remove the addon completely, disable or delete it. Your keybinds were never changed, so nothing else needs undoing.

## Still stuck?

Type `/mouseshift status`, or click **Status report** at the bottom of the settings window, while the problem is happening, before `/reload`. A window opens with a report: press Ctrl+C to copy it. Paste it into an [issue on GitHub](https://github.com/mikebronka/MouseShift/issues/new/choose), together with any Lua error, or into a message on [Discord](https://discord.gg/hmWdSxngaS).

The report shows your buttons and what they are bound to right now, the layers, the movement keys, your addons and the last events. If another addon has taken over one of your buttons, it says so. After `/reload` the last report is also in `WTF\Account\<your account>\SavedVariables\MouseShift.lua`.
