# Reload Everything

A client-side Fabric mod that adds a ⟳ button to three screens, so you can reload things with one click.

| Where | What it does |
| --- | --- |
| Title screen | Restarts the game process: launches a new instance with the current process's real argv (including -Xmx and other JVM arguments), then exits the old one |
| Pause menu (singleplayer only) | Saves the current world and loads it again, waiting for the save to finish before reloading |
| Resource pack screen | Reloads resource packs and returns you to the screen you came from |

Translations: English, 简体中文, 繁體中文, 日本語, 한국어, Русский, Deutsch, Français, Español, Português (Brasil).

The settings screen is opened from [Mod Menu](https://modrinth.com/mod/modmenu): every button can be toggled, the confirmation prompt can be turned off, and restart mode can be switched between process restart and soft reload.

## Requirements

- Minecraft 26.4.x (built against 26.4.1)
- Fabric Loader 0.20.1
- Fabric API 0.170.1+26.4.1
- Cloth Config API 26.4.173
- Mod Menu 22.0.0-rc.3 (optional, needed to open the settings screen)
- Java 25

## Building

Windows: `gradlew.bat build` — other platforms: `./gradlew build`

The jar is written to `build/libs/`.

## Notes

- Process-level restart is skipped in a development environment (Fabric dev run); only a soft reload is performed.

## Source

https://github.com/EX-ist/reload-everything

## License

MIT
