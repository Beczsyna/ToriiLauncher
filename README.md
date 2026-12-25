# Torii Launcher

**Your gate to the game.**

**Torii Launcher** is a fast, lightweight, open-source desktop launcher for **Minecraft: Java Edition**, written entirely in **Rust** with a native **Dioxus** interface. Designed primarily for Windows 10/11 with cross-platform support for Linux and macOS, it focuses on speed, clean design, and effortless mod management without Electron or web-wrapper overhead.

## Key Features
- **Official Microsoft Authentication:** Uses Microsoft Entra ID OAuth 2.0 Device Code Flow (`XboxLive.signin offline_access`) and Xbox Live / XSTS authentication to verify game ownership.
- **Automatic Java & Version Management:** Fetches official manifests directly from Mojang (`piston-meta.mojang.com`) with full support for year-based versions (e.g., `26.4.1`) as well as legacy releases, automatically downloading the required Java runtime (such as Java 25 for 26.1+) with SHA-1 verification.
- **Isolated Game Instances:** Create, duplicate, rename, and manage separate profiles for **Vanilla** and **Fabric** (`meta.fabricmc.net`) with shared libraries and assets.
- **Built-in Modrinth Integration:** Browse, install, update, and manage Fabric mods and required dependencies directly from Modrinth with SHA-512 integrity checks.
- **One-Click FPS Boost:** Optional per-instance toggle that automatically fetches compatible open-source performance mods (Sodium, Lithium, FerriteCore, ImmediatelyFast, EntityCulling, Dynamic FPS) from Modrinth.
- **Client Quality-of-Life Toggles:** Modular, fair-play Fabric mod toggles (Zoom, HUD overlays, Waypoints/Minimap, Fullbright, Voice Chat) sourced strictly from Modrinth—with zero cheats or unfair advantages.
- **Direct Server Status & Quick Join:** Native Minecraft Server List Ping (including DNS SRV lookup) with live player counts, MOTD preview, and one-click server joining.
- **Bilingual UI:** Full support for English and Polish.

## Tech Stack
- **Language:** Rust
- **UI Framework:** Dioxus Desktop (0.7.x) + pure CSS
- **Networking & Async:** `tokio`, `reqwest`, `serde`, `hickory-resolver`
- **Security:** OS native credential manager via `keyring`

## Security & Privacy
- Authentication is handled exclusively through official Microsoft and Minecraft endpoints (`login.microsoftonline.com`, `xboxlive.com`, `xboxlive.com`, `api.minecraftservices.com`).
- **Torii Launcher never asks for, collects, or stores user passwords.**
- OAuth refresh tokens are encrypted and stored locally in the operating system's native keychain (e.g., Windows Credential Manager) and are automatically scrubbed from diagnostic logs.
- Only legitimate accounts owning a valid Minecraft: Java Edition entitlement can launch full gameplay.

## Legal & Disclaimer
Torii Launcher is an independent third-party project and is **not** affiliated with, endorsed by, or associated with Mojang Studios or Microsoft.  
Minecraft is a trademark of Mojang Synergies AB. All game assets, libraries, and runtimes are downloaded directly from official Mojang and Modrinth servers.

## Project Status
Currently in active development (building core UI, instance manager, and official Microsoft OAuth integration).
