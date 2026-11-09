# Timed End Unlock Wiki

**The End doesn't open on its own — it opens when *you* say it does.**

Welcome to the official documentation for **Timed End Unlock** (`timed_end_unlock`), a server-side Minecraft mod for Quilt Loader and Fabric API that lets server administrators gate, schedule, and revoke player access to The End dimension.

---

## Wiki Navigation

- **[Requirements](Requirements)** — Minecraft, Java, Quilt Loader, and Fabric API version requirements.
- **[Installation Instructions](Installation-Instructions)** — How to download, install, and initialize the mod on a dedicated server or single-player/LAN world.
- **[Mod Usage](Mod-Usage)** — Complete guide to `config/timed_end_unlock.toml`, `/endunlock` commands, LuckPerms/vanilla permissions, and dimension gating mechanics.
- **[Development Requirements](Development-Requirements)** — JDK 25 setup, Gradle/Quilt Loom No-Remap build environment, project layout, and local run tasks.
- **[Contributing Guidelines](Contributing-Guidelines)** — Coding standards, pull request workflow, testing expectations, and license terms.

---

## Core Features at a Glance

- **Scheduled Unlock** — Configure an `unlock_datetime` in `config/timed_end_unlock.toml`; Eyes of Ender cannot be placed into End Portal Frames and activated portals block Overworld→End travel until that time arrives.
- **Indefinite Lock Mode** — Set `unlock_datetime = "never"` (or run `/endunlock lock`) to keep The End closed until an administrator manually opens or schedules it.
- **Live Admin Commands** — Lock or unlock The End immediately or schedule a future unlock in-game via `/endunlock lock [datetime]` and `/endunlock unlock [datetime]`. Changes are persisted back to `config/timed_end_unlock.toml`.
- **Grand Opening Announcement** — When a scheduled unlock time arrives, every online player receives a full-screen title announcement paired with the End Portal spawn sound.
- **Eviction & Entry Persistence** — Locking The End mid-session immediately evicts all non-bypass players currently in The End back to the exact coordinates and rotation where they entered (stored across restarts in `config/timed_end_unlock_entries.dat`), falling back to Overworld respawn data.
- **Stronghold Lava Safety Net** — Players blocked while stepping into an open End Portal receive refreshed Fire Resistance (60 seconds) so falling into the stronghold lava pool underneath is survivable.
- **First-Class Permissions** — Uses Fabric Permission API v1 (`timed_end_unlock:reload`, `timed_end_unlock:manage`, `timed_end_unlock:bypass`), bridging automatically with LuckPerms and falling back to vanilla operator level `GAMEMASTERS`.
