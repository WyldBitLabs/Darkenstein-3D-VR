# Darkenstein 3D VR

**[Download DarkensteinVR-0.1.2.zip](https://github.com/WyldBitLabs/Darkenstein-3D-VR/releases/download/v0.1.2/DarkensteinVR-0.1.2.zip)** · [Release notes](https://github.com/WyldBitLabs/Darkenstein-3D-VR/releases/tag/v0.1.2) · [Deutsche Anleitung](README.de.md)

Look around a corner while keeping your pistol trained on the door. This free, unofficial PC VR mod adds stereo rendering, tracked hands and independent right-hand aiming to [Darkenstein 3D](https://store.steampowered.com/app/2195910/). Menus and videos appear on a virtual screen.

| Aim with your right hand | Switch to the MP40 | Adjust weapon vibration |
|:---:|:---:|:---:|
| [![Pistol and tracked hands](handgun.png)](handgun.png) | [![MP40 pickup and weapon switch hint](mp40.png)](mp40.png) | [![VR Settings with vibration set to 70%](vr-settings.png)](vr-settings.png) |

*Single-eye captures from development builds 0.1.1 and 0.1.2 using simulated controller poses. The pistol scene uses extra lighting.*

## Start playing

You need the Steam game on **Windows x64**, Direct3D 11, an active OpenXR runtime and two motion controllers. This public beta targets Steam build **26164582**. A Quest connects through a VR-ready PC, for example via Virtual Desktop with VDXR.

1. Close the game. In your Steam library, right-click **Darkenstein 3D → Manage → Browse local files**.
2. Extract **all contents** of the [mod ZIP](https://github.com/WyldBitLabs/Darkenstein-3D-VR/releases/download/v0.1.2/DarkensteinVR-0.1.2.zip) next to `Darkenstein3D.exe`. You should see `BepInEx`, `dotnet`, `doorstop_config.ini` and `winhttp.dll` beside it. The loader is included. If another mod uses these files, back up your installation and use a clean game folder.
3. Connect the headset and select **Play** in Steam. Allow extra time and internet access on first launch while BepInEx prepares the game libraries.
4. Look straight ahead and **click both sticks together** to recenter. Point with your right hand and press and release the right trigger to select a menu entry. Release the controls when returning to gameplay.

## Quest controls

| Control | Action |
|---|---|
| Left stick | Move relative to your view |
| Right stick left / right | Turn in 30° steps by default |
| Right stick up / down | Next / previous weapon. Let the stick return to center before switching again. |
| Right trigger | Fire or select and drag in menus |
| Right grip | Open doors, use switches or start a conversation |
| A | Kick, confirm or advance dialogue |
| B | Crouch, skip the intro, close a note, decline or go back |
| X / Y | Reload / toggle the light |
| Left trigger | Use the selected item |
| Click left / right stick separately | Cycle items / activate a power-up |
| Left grip | Pause or resume |
| Y while paused | Open **VR Settings** |

**Found the MP40?** Let the pickup animation finish. Flick the right stick vertically without clicking it. Holding the stick switches only once. In menus, the same stick scrolls through lists.

## VR settings

Pause with the left grip and press **Y**. Use the right trigger to change values, hold **X** to preview the scene or **Y** to preview the screen, and press **B** to return.

- **View & weapons → Weapon vibration** sets the right controller's pulse per shot from 0 to 100% in 10% steps. The default is **60%**. Each change above zero sends a test pulse on supported runtimes. Set it to 0% to turn it off.
- **Movement** switches between snap and smooth turning. **Video** adjusts resolution, HUD size, height and world scale. **Pointer → Aim pitch** adjusts your aiming angle.

Settings are saved automatically in `BepInEx/config/at.wyldbitlabs.darkensteinvr.cfg`.

## Beta notes and troubleshooting

Tests covered the first two levels with simulated OpenXR input, including notes, the M9, the MP40 and pause/resume. Haptic commands were verified in simulation. Pulse strength on hardware, later weapons and special sequences still need player testing. The layout is right-handed. Reloading uses a button and your free hand does not lock onto long guns.

- **Only the monitor shows the game?** Check the OpenXR connection and press **F9** to retry. During VR, F9 returns to the monitor. **F8** recenters the view and **F4** toggles the virtual screen.
- **Removing the mod** — Close the game and move `BepInEx/plugins/DarkensteinVR` outside the game folder. Keep shared loader files and your settings.
- **[Report a problem](https://github.com/WyldBitLabs/Darkenstein-3D-VR/issues)** with your headset, runtime, mod version, level and steps to reproduce it. Remove personal paths from any excerpts of `BepInEx/LogOutput.log`.

## Credits and distribution

Thanks to King-EJ for the [Unity VR Mod Kit](https://github.com/King-EJ/UNITY-VR-MOD-KIT) and Astien for the OpenXR bridge. The ZIP includes [BepInEx](https://github.com/BepInEx/BepInEx) and Unity Doorstop. The bridge permits free, non-commercial use and redistribution only, excluding monetized content. Keep the included licenses, notices and third-party sources with the package. See `BepInEx/plugins/DarkensteinVR/THIRD_PARTY.md`. The game is separate.
