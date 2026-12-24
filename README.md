# RailSteam for Paper

## [⬇ Download RailSteam.jar](https://github.com/Airomis/RailSteam-Releases/releases/latest/download/RailSteam.jar)

## [⬇ Download the RailSteam texture pack for players](https://github.com/Airomis/RailSteam-Releases/raw/refs/heads/main/RailSteam-Pack.zip)

If the automatic download fails, save **RailSteam-Pack.zip** and leave it zipped. In Minecraft Java Edition, open **Options → Resource Packs → Open Pack Folder**, copy the ZIP into that folder and enable it. Replace any older manual copy. This link stays the same when the pack is updated.

GitHub’s green **Code → Download ZIP** button downloads the repository files instead.

### Fresh install

Stop Paper, put **RailSteam.jar** in the **plugins** folder and start Paper. The plugin creates its configuration and data files as needed. The optional resource pack is inside the JAR.

### Upgrade without resetting settings

Back up the worlds and **plugins/RailSteam/**. Run `/rsteam update check` to see the latest version or `/rsteam update` to verify and stage the new JAR. Restart Paper normally to apply it. For a manual upgrade, stop Paper and replace only **plugins/RailSteam.jar**. Keep the existing **plugins/RailSteam/** folder and do not install duplicate copies.

[Release notes](https://github.com/Airomis/RailSteam-Releases/releases/latest) · [Download Civs-Air](https://github.com/Airomis/Civs-Air-Releases/releases/latest/download/civs-1.11.6.jar)

Use Paper 26.4.1 and Java 25. The bundled resource pack provides locomotive assets.

The server checks public releases at startup and logs available updates. Run /rsteam update check to inspect the latest version or /rsteam update as a server operator to verify and stage a new JAR. Restart Paper to apply it. A GitHub account or CLI is unnecessary.
### Startup validation
RailSteam creates its default configuration automatically and validates its data files and bundled resource pack. If a required file is missing or invalid, it logs an error and disables itself. Players can still decline the pack.
