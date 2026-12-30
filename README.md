# Napoleon Unit Control

Modern unit control for the battles of **Napoleon: Total War** (Steam): rotate units in place and drag them to a new
position with a live preview, in the style of later Total War games. This is the Napoleon version of
[Empire Unit Control](https://github.com/drexack/EmpireUnitControl).

Status: first version, tested on one machine in land battles on the unmodded game. Sea battles, sieges and multiplayer
are untested.

Known limitation: group rotation turns around the selection's centre, not the grabbed unit.

## Controls (battle)

| Input | Effect |
|---|---|
| **Ctrl + right-drag** | Rotate the selected unit(s) in place. The facing follows the drag direction; the position and frontage stay the same. Several units turn as one block around the selection's centre. |
| **Ctrl + Alt + left-drag** (from empty ground) | The same rotate, on the left mouse button. |
| **Alt + left-drag on a unit** | Move it: the preview ("ghost") follows the pointer and the unit goes where you release. An unselected unit is selected first and moved alone; a selected unit moves together with the rest of the selection, keeping their formation. |
| **…then hold Ctrl** (during an Alt-drag) | The position freezes and the pointer is held in place; move the mouse left to turn counter-clockwise, right to turn clockwise. Release Ctrl to keep moving with the new facing. |
| **W A S D** | Keep moving the camera during all of these drags. |

Everything else, including the plain right-drag and Alt+left-drag on empty ground (box select), behaves as in the
unmodded game.

In deployment, the game refuses a unit whose new line would leave the deployment zone. Units often start right on the
front edge of the zone: pull them back a little before turning them.

## Campaign: election crash fix (untested)

In Empire, the game crashes at the end of the turn when a government loses an election and has no minister candidates
left. Napoleon contains the same code, so the fix is included here too. It has not been tested in a Napoleon campaign.

The slow turn fix of Empire Unit Control is **not** part of this mod.

## Install

1. Take `dinput8.dll` from a [release](https://github.com/drexack/NapoleonUnitControl/releases) or build it (see
   *Building*).
2. Copy `dinput8.dll` into the game folder, next to `Napoleon.exe`.
3. Start the game. `ntw_unitcontrol.log` appears next to `Napoleon.exe` and lists which parts are active.

**Uninstall:** delete `dinput8.dll` from the game folder.

## What a proxy DLL is, and why you should be careful

Napoleon.exe loads the Windows library `dinput8.dll` (DirectInput) at start, and Windows looks in the game folder
first. A **proxy DLL** with that name in the game folder is loaded instead of the real one. It forwards DirectInput to
the real `dinput8.dll` in Windows and, running inside the game, changes the game's code in memory. The game files on
disk are never modified.

**A proxy DLL runs with all the rights of your Windows account.** A malicious one could read or delete your files or
install malware while the game still starts normally. Only use one from a source you trust, compare the checksum
published with a release, or read the source and build it yourself. Only one `dinput8.dll` can be installed at a time.

## Compatibility

- Only for the current Steam version of `Napoleon.exe` (the main menu shows v1.3.0, build 2081). The mod checks the
  exact game code it changes before patching it. On any other version, those parts stay off and the log says so.
- Not for Empire: Total War. Use [Empire Unit Control](https://github.com/drexack/EmpireUnitControl) there.

## Building

You need Visual Studio 2019/2022 or the Build Tools, with the C++ workload. Run:

```powershell
powershell -File build.ps1
```

This produces `build\dinput8.dll` and `dist\NapoleonUnitControl.zip`.

## License

[MIT](LICENSE).

## Disclaimer

A fan-made mod, not affiliated with or endorsed by Creative Assembly or SEGA. *Napoleon: Total War* is a trademark of
its owners. Use at your own risk, and keep backups of your saves.
