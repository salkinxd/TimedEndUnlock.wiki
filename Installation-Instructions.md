# Installation Instructions

Follow these steps to install **Timed End Unlock** on a dedicated Minecraft server or a single-player/LAN instance.

## 1. Verify Prerequisites

Before installing the mod, make sure your server or launcher profile meets all [Requirements](Requirements):
1. **Minecraft `26.3`** is installed with **Quilt Loader `0.30.2`** or newer.
2. Your server or launcher is running on **Java 25**.
3. **Fabric API `0.165.0+26.3`** is downloaded and placed in your `mods/` directory.

## 2. Download Timed End Unlock

You can get the mod JAR in one of two ways:
- **GitHub Releases:** Download the latest stable release or the rolling `main-latest` prerelease JAR (`timed-end-unlock-<version>.jar`) from the [Releases page](https://github.com/salkinxd/TimedEndUnlock/releases) (do not pick the `-sources.jar` file for server installation).
- **Build from Source:** Follow the [Development Requirements](Development-Requirements) guide and run `./gradlew build` to produce the JAR under `build/libs/`.

## 3. Install the Mod JAR

1. Stop your Minecraft server (or close your game client if installing for single-player/LAN).
2. Copy `timed-end-unlock-<version>.jar` into your server's `mods/` folder:
   ```text
   <server-root>/
   └── mods/
       ├── fabric-api-0.165.0+26.3.jar
       └── timed-end-unlock-1.0.0.jar
   ```
3. Start your server.

## 4. Initial Configuration

On first startup, Timed End Unlock automatically generates its configuration file at:
```text
<server-root>/config/timed_end_unlock.toml
```

1. Open `config/timed_end_unlock.toml` in a text editor and set `unlock_datetime` to your desired server-local date and time (`yyyy-MM-dd HH:mm`), or `"never"` for an indefinite lock.
2. Apply your changes without restarting the server by running:
   ```text
   /endunlock reload
   ```
   *(Alternatively, use `/endunlock lock` or `/endunlock unlock` directly in-game—see [Mod Usage](Mod-Usage) for details.)*

## 5. Verify Installation

Run `/endunlock` in-game or from the server console. You should see one of the status responses:
- **Green:** `The End is already unlocked and open.`
- **Yellow:** `The End is locked and will unlock on <formatted datetime>.`
- **Red:** `The End is locked indefinitely.`
