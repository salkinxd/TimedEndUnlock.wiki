# Requirements

Timed End Unlock is a **server-side** (and single-player/LAN compatible) mod built on Quilt Loader using Fabric API in no-remap mode. Clients connecting to a dedicated server do **not** need the mod installed locally.

## Runtime Requirements

| Component | Required Version | Notes |
|---|---|---|
| **Minecraft** | `26.3` | Exact target version (`com.mojang:minecraft:26.3`). |
| **Java Runtime** | `Java 25` (`>= 25`) | Compiled with `--release 25` and Mixin compatibility level `JAVA_25`. |
| **Quilt Loader** | `>= 0.30.2` | Executes the mod entrypoint (`quilt.mod.json`) and Mixin configuration (`timed_end_unlock.mixins.json`). |
| **Fabric API** | `0.165.0+26.3` (`>= 0.165.0`) | Required in the `mods/` directory alongside Timed End Unlock. Provides lifecycle events, block interaction callbacks, command registration, and Fabric Permission API v1. |

## Optional Integrations

| Integration | Purpose |
|---|---|
| **LuckPerms** (or any Fabric Permission API v1 provider) | Automatically bridges the mod's permission nodes (`timed_end_unlock:reload`, `timed_end_unlock:manage`, `timed_end_unlock:bypass`). No hard dependency is required—if no permission plugin is installed, the mod falls back to vanilla operator permission level `GAMEMASTERS`. |

## Environment Compatibility

- **Dedicated Server:** Install on the server only. Vanilla, Fabric, or Quilt clients can join without installing Timed End Unlock.
- **Single-Player / Open-to-LAN:** Install in your client instance's `mods/` folder with Quilt Loader and Fabric API to enforce End gating in local or LAN worlds.
