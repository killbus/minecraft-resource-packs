# Minecraft resource packs

## Controlify keyboard layouts

Each directory below is a complete resource pack. Copy the selected `controlify_azerty` directory into the Minecraft instance's `resourcepacks` directory, then enable it in the Resource Packs menu.

| Directory | Compatibility |
| --- | --- |
| `controlify_azerty/` | Original layout, unchanged; declares resource pack formats 75–85 and uses Controlify's old `keyboard_layout` path and GLFW key codes. |
| `versions/26.3/controlify_azerty/` | Minecraft 26.3 (resource pack format 97.1), Controlify 4.0.0-beta.1+mc26.3. |

Version-specific packs coexist on the same branch so each can be copied independently. The repository root and `versions/26.3/` are containers, not resource packs.

The 26.3 pack moves the layouts to `assets/controlify/controller/keyboard_layout/`, updates `pack.mcmeta`, and converts Esc, F1–F12, Ctrl and Alt from GLFW key codes to SDL scancodes. Full/simple layout switching, character rows and controller shortcuts are preserved. Despite the historical `controlify_azerty` name, the existing character arrangement is QWERTY; this compatibility update retains it.

Both 26.3 layout files passed Controlify's resource-format codec validation. Actual controller interaction still needs to be checked in game. Backspace event handling is provided by the installed Controlify mod.
