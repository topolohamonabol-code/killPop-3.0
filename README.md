# KillPop 3.0.0

**Client-side Fabric mod for Minecraft Java 1.21.11**  
Author: **Vpa__**  
Mod ID: `killpop`  
Java: **21**

KillPop displays a configurable HUD image/GIF and plays a sound when the local player receives kill credit.

## Features in this source

- Press **K** to open the two-page settings screen.
- Independent **Player Kills** and **Mob Kills** switches.
- Independent sound and visual-effect switches.
- Bundled KillPop logo at `assets/killpop/icon.png`.
- Bundled default silhouette effect at `textures/gui/default_kill.png`.
- Default sound: vanilla Minecraft experience-orb pickup.
- Import a custom **PNG, JPG, or animated GIF**.
- Import a custom **OGG** sound.
- Image size, X/Y position, animation preset, speed, and duration controls.
- Drag the preview in the settings screen to adjust effect position (wide GUI layouts).
- Test Player Kill, Test Mob Kill, and Test Kill Sound controls.
- Settings saved to `.minecraft/config/killpop.json`.

## Custom media

Open settings with **K**. The image picker copies the selected image into `.minecraft/config/killpop/media/`. Empty image path means the bundled default image is used.

The OGG picker creates `.minecraft/resourcepacks/KillPopCustomAudio`. Enable **KillPop Custom Audio** in Options → Resource Packs, then press **F3+T** if the pack was already enabled. The custom audio pack metadata targets resource-pack format 75.0 for Minecraft 1.21.11. The vanilla XP pickup sound remains the default until a custom OGG is selected.

## Build

Minecraft 1.21.11 is obfuscated, so this project uses the remapping Loom plugin ID `net.fabricmc.fabric-loom-remap`. Fabric Loom 1.14 requires Gradle 9.2 or newer. The GitHub Actions workflow installs Gradle 9.2.1 and Java 21, then runs `gradle --no-daemon clean build`.

1. Push the project contents (including `.github`) to the `main` branch.
2. Open the repository's **Actions** tab.
3. Wait for **Build KillPop** to finish successfully.
4. Download the `KillPop-dev-jar` artifact and put the main JAR in `.minecraft/mods`.
5. Install Fabric Loader and Fabric API for Minecraft 1.21.11.

## Known limitations / verification status

- Kill attribution supports direct attackers and projectile owners. Some indirect damage, pets, and server-specific kill-credit rules may still not be attributed to the local player.
- Custom video/MP4 playback is not implemented.
- Custom audio import supports OGG only; MP3/WAV are not accepted by the picker.
- The custom resource pack must be enabled by the player.
- GIF frames are loaded as image frames; complex GIF disposal/compositing and per-frame timing may not be reproduced exactly.
- This source has been reviewed and updated, but it has **not** been compiled in this environment or tested in a live Minecraft client. A successful GitHub Actions build and in-game test are still required before calling the JAR verified.

## License

MIT
