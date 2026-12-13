# Astryx Client

**Your game, your way.**

Astryx is a free, custom Minecraft: Java Edition client with its own standalone Windows launcher. Built for everything from competitive Bed Wars to survival SMPs, Astryx brings multiplayer utilities, visual customisation, quality-of-life modules and cosmetics together in one client.

[**Download Astryx**](https://github.com/AstryxClient/Astryx-Releases/releases/tag/launcher) · [Report a bug or suggest a feature](https://github.com/AstryxClient/Astryx-Releases/issues)

## Supported Minecraft versions

| Minecraft version | Mod support | Ideal for |
| --- | --- | --- |
| **1.8.9** | Forge | Classic PvP and Bed Wars |
| **1.12.2** | Forge | Legacy modded Minecraft and multiplayer |
| **1.21.11** | Forge + compatible Fabric mods | Modern survival, SMPs and modded gameplay |

### Forge and Fabric together on 1.21.11

Astryx 1.21.11 includes a compatibility layer that allows compatible Fabric mods to run alongside Forge mods in the same game instance. You don't need to switch between separate Forge and Fabric profiles just to use compatible mods from both ecosystems.

The built-in launcher mod browser brings Forge and Fabric results together for 1.21.11, including when searching for mods through Modrinth. Not every Fabric mod is guaranteed to work through a compatibility layer; individual dependencies and mod conflicts can still affect compatibility.

## Featured modules

### Multiplayer and player information

| Module or feature | What it does |
| --- | --- |
| **Cheat Detector** | Flags suspicious player behaviour, including combat and movement patterns. Configurable speed and flight checks extend its usefulness beyond PvP servers to SMPs. Alerts are indicators, not proof of cheating. |
| **Nick Detection** | Flags suspected nicked players in supported matches and displays a NICK indicator in TAB. |
| **Automated TAB Stats** | Displays supported player statistics directly in the player list. |
| **Urchin Integration** | Look up player statistics and tags using `/stats <player>` and `/tag <player>`. Enter your own Urchin API key in the relevant settings. |
| **Level Head** | Displays supported player levels above players in games. |
| **Notifier** | Configurable multiplayer notifications. |
| **AutoGG / AutoGL** | Automatically sends configured good-game and good-luck messages in supported games. |
| **Team** | Helps identify teammates in supported multiplayer modes. |

### Survival, Bed Wars and quality of life

| Module or feature | What it does |
| --- | --- |
| **Item Labels** | Groups nearby identical dropped items into readable labels with quantities, especially useful around resource generators. |
| **Resource Tracker** | Tracks Bed Wars resources in a customisable HUD, with an icon-only option. |
| **Item Tracker** | Keeps track of selected items through a dedicated display. |
| **Health Markers** | Displays entity health above players and mobs. |
| **Block Info** | Shows information about the targeted block, including the appropriate harvesting tool. |
| **Minimap** | Provides an overview of the surrounding terrain. |
| **Waypoints** | Marks important locations and helps you navigate back to them. |
| **TNT Timer** | Displays remaining TNT fuse time. |
| **Hotkey utilities** | Configurable shortcuts for common in-game actions. |
| **Food and saturation indicators** | Provides additional food-related information around the vanilla HUD. |

### HUD and visual customisation

- **HUD editor:** Move, resize and customise individual elements, including FPS, CPS, keystrokes, ping, armour, potion effects, coordinates, scoreboard and TAB.
- **Zoom and custom crosshairs:** Personalise your view and aiming reticle.
- **Block outlines and item physics:** Change how targeted blocks and dropped items are displayed.
- **3D skins and animation controls:** Customise character rendering and visual animations.
- **Sky and cloud settings:** Adjust the appearance of the world.
- **Resource pack browser:** Find and manage packs with search and previews.

Astryx also includes a custom module browser, main menu, multiplayer menu and configurable profiles. The client aims to provide a consistent experience across supported versions; individual module behaviour and availability can vary by Minecraft version and server.

## Cosmetics — completely free

Personalise your character with animated wings, cloaks, halos, mini-mes, wristbands and other accessories. Supported equipped cosmetics can be seen by other Astryx users.

There are no premium tiers, subscriptions, paid cosmetics or modules locked behind a paywall. All you need is a valid Minecraft: Java Edition account.

## Friends, messaging and Discord

- Add friends and exchange messages through both the client and launcher.
- Receive friend-message notifications without leaving your game.
- Discord Rich Presence displays supported servers, gamemodes, maps and menu activity.

## Astryx Launcher

The standalone Windows launcher handles game installation, client updates and mod management in one place.

- Install and switch between supported Astryx versions.
- Browse compatible mods through Modrinth or import your own.
- Browse Forge and Fabric mods together on Astryx 1.21.11.
- Manage game profiles and memory allocation.
- Sign in using your Microsoft account.
- Receive client and launcher updates.

Regular Forge profiles are separate from Astryx and do not automatically include its features.

## Download and installation

1. Open the [current Windows launcher release](https://github.com/AstryxClient/Astryx-Releases/releases/tag/launcher).
2. Download [`AstryxClient.exe`](https://github.com/AstryxClient/Astryx-Releases/releases/download/launcher/AstryxClient.exe).
3. Open the executable and sign in with your Microsoft account.
4. Select your preferred Astryx Minecraft version and launch the game.

`AstryxClient.exe` is the full standalone Windows launcher, not an installer. Astryx has Minecraft Services approval and supports Microsoft account sign-in. An internet connection is required to download the game and its dependencies.

## Multiplayer compatibility

Some features depend on server support, external services and available player data. Stat checking and nick detection are designed for supported matches rather than lobby-wide scanning. Cheat detection and player lookups can produce inaccurate results. Always check the rules of the server you're playing on before enabling multiplayer modules.

## Feedback and support

Astryx is actively developed. Found a bug, have a module suggestion or encountered a mod compatibility issue? [Open an issue](https://github.com/AstryxClient/Astryx-Releases/issues).

Include your Minecraft version, a description of the issue and relevant logs where possible. Remove personal information, API keys and account tokens before sharing logs.

Astryx is an independent project and is not affiliated with Mojang, Microsoft, Hypixel, Modrinth or Urchin.
