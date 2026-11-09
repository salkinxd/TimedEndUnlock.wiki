# Mod Usage

This guide covers all configuration options, in-game commands, permission nodes, and runtime mechanics of **Timed End Unlock**.

---

## Configuration (`config/timed_end_unlock.toml`)

On first launch, the mod generates `config/timed_end_unlock.toml` with the following default contents:

```toml
# End unlock date and time (server-local), format: yyyy-MM-dd HH:mm, or "never" to keep it locked indefinitely.
unlock_datetime = "2026-12-31 20:00"

# Message sent to a player who uses an eye of ender on an end portal frame too early.
# {datetime} is replaced with the formatted unlock date and time.
unlock_message = "The End is not open yet. It will open on {datetime}."

# Message sent instead when the End is locked indefinitely (unlock_datetime = "never").
lock_message_indefinite = "The End is closed indefinitely. An administrator will announce when it reopens."

# Pattern for {datetime}: y = year, M = month, d = day, H = 24-hour, m = minute, s = second
datetime_format = "dd/MM/yyyy HH:mm"

# Big title shown in the center of every player's screen when the End opens,
# together with the end portal sound.
title_message = "The End has been opened!"
```

### Configuration Keys

| Key | Default | Description |
|---|---|---|
| `unlock_datetime` | `"2026-12-31 20:00"` | Server-local unlock timestamp in `yyyy-MM-dd HH:mm` format, or `"never"` (case-insensitive) to lock The End indefinitely. |
| `unlock_message` | `"The End is not open yet. It will open on {datetime}."` | Chat message shown when a player tries to place an Eye of Ender in an End Portal Frame or enter an End Portal while a scheduled lock is active. `{datetime}` is replaced with `unlock_datetime` formatted via `datetime_format`. |
| `lock_message_indefinite` | `"The End is closed indefinitely. An administrator will announce when it reopens."` | Chat message shown instead of `unlock_message` when `unlock_datetime = "never"`. |
| `datetime_format` | `"dd/MM/yyyy HH:mm"` | Java `DateTimeFormatter` pattern used to format `{datetime}` in `unlock_message` and `/endunlock` status output. Falls back to `"dd/MM/yyyy HH:mm"` if an invalid pattern is configured. |
| `title_message` | `"The End has been opened!"` | Center-screen title displayed to all online players when a scheduled countdown reaches zero. |

> **Fail-Open Safety:** If `config/timed_end_unlock.toml` cannot be read or contains an invalid `unlock_datetime`, the mod logs an error and fails open (leaving The End unlocked) rather than unexpectedly locking players out.

---

## Commands

| Command | Permission Node | Op Fallback | Description |
|---|---|---|---|
| `/endunlock` | *None (everyone)* | *All players* | Displays current status: open (green), locked until `{datetime}` (yellow), or locked indefinitely (red). |
| `/endunlock reload` | `timed_end_unlock:reload` | `GAMEMASTERS` | Reloads `config/timed_end_unlock.toml`, re-arms the unlock announcement if scheduled in the future, and evicts non-bypass players from The End if now locked. |
| `/endunlock unlock` | `timed_end_unlock:manage` | `GAMEMASTERS` | Unlocks The End immediately by writing the current server timestamp to `unlock_datetime` in the config file. |
| `/endunlock unlock <yyyy-MM-dd HH:mm>` | `timed_end_unlock:manage` | `GAMEMASTERS` | Schedules The End to unlock at the given future date/time, updates the config file, and evicts non-bypass players currently in The End. |
| `/endunlock lock` | `timed_end_unlock:manage` | `GAMEMASTERS` | Locks The End indefinitely (`unlock_datetime = "never"`), updates the config file, and evicts all non-bypass players from The End. |
| `/endunlock lock <yyyy-MM-dd HH:mm>` | `timed_end_unlock:manage` | `GAMEMASTERS` | Locks The End until the specified future date/time, updates the config file, and evicts non-bypass players from The End. |

### Command Examples

```text
# Check when The End will open (usable by any player)
/endunlock

# Lock The End indefinitely right now
/endunlock lock

# Lock The End until November 15, 2026 at 18:00 server time (quotes optional)
/endunlock lock 2026-11-15 18:00
/endunlock lock "2026-11-15 18:00"

# Open The End immediately
/endunlock unlock

# Reload manual edits made to config/timed_end_unlock.toml
/endunlock reload
```

> **Note:** Datetime arguments passed to `/endunlock lock` or `/endunlock unlock` must use `yyyy-MM-dd HH:mm` (minute precision) and must be in the future. Tab completion suggests a sample timestamp 7 days in the future.

---

## Permissions

Permissions are registered through **Fabric Permission API v1** and bridge automatically to **LuckPerms** (or any compatible permission manager). Without a permission plugin, subcommands and bypass checks fall back to vanilla operator level `GAMEMASTERS`.

| Permission Node | Description |
|---|---|
| `timed_end_unlock:reload` | Allows executing `/endunlock reload`. |
| `timed_end_unlock:manage` | Allows executing `/endunlock lock` and `/endunlock unlock`. |
| `timed_end_unlock:bypass` | Exempts the player from Eye of Ender blocking, End Portal blocking, and End eviction when locked. |

### LuckPerms Examples

```text
# Allow moderators to reload the configuration
/lp group moderator permission set timed_end_unlock:reload true

# Allow admins to lock and unlock The End
/lp group admin permission set timed_end_unlock:manage true

# Allow staff to enter and stay in The End while locked
/lp group staff permission set timed_end_unlock:bypass true
```

---

## Gameplay & Enforcement Mechanics

### 1. Eye of Ender Frame Gating
While The End is locked, using an `ENDER_EYE` on an `END_PORTAL_FRAME` is cancelled for players without `timed_end_unlock:bypass`. The player receives the configured lock message in Red (throttled to once every 3 seconds per player to prevent chat spam).

### 2. Portal Travel Interception & Lava Protection
If an End Portal is already open (e.g. from a previous unlock window or admin activation) while The End is locked:
- **Overworld → End Blocked:** Stepping into an End Portal block in any non-End dimension cancels the teleportation for non-bypass players and sends the throttled lock message.
- **Stronghold Lava Safety Net:** Blocked players inside the portal block are granted **Fire Resistance** (60 seconds, refreshed while in the portal) so falling through an inactive-acting portal into the 3×3 lava pool beneath a stronghold frame is never fatal.
- **End → Overworld Always Open:** The exit portal inside The End dimension is never blocked.

### 3. Entry Recording & Eviction on Lock
- Every time a player enters an End Portal to travel to The End, their exact origin (`dimension`, `x`, `y`, `z`, `yaw`, `pitch`) is saved to `config/timed_end_unlock_entries.dat`.
- When The End becomes locked (via `/endunlock lock`, `/endunlock unlock <future>`, or `/endunlock reload`), all non-bypass players currently in `minecraft:the_end` are immediately teleported back to their recorded entry coordinates (or the Overworld respawn point if no entry record exists).
- **Live Permission Revocation:** Every 20 server ticks (1 second) while The End is locked, the server re-verifies `timed_end_unlock:bypass` for all players inside The End. If a player's bypass permission is revoked in LuckPerms while they are inside The End, they are evicted within 1 second.

### 4. Grand Opening Announcement
- If `unlock_datetime` is in the future when the server loads (or when updated via command/reload), the unlock announcement is **armed**.
- On the exact server tick when `LocalDateTime.now()` passes `unlock_datetime`, every online player sees the center-screen `title_message` (fade-in 10 ticks, stay 70 ticks, fade-out 20 ticks) and hears `SoundEvents.END_PORTAL_SPAWN`.
- Running `/endunlock unlock` with no arguments opens The End immediately without firing the scheduled countdown fanfare.

---

## Known Limitations

- **Server-Local Timezone:** `unlock_datetime` uses the server JVM's local clock (`LocalDateTime.now()`); daylight-saving shifts affect the local clock directly.
- **Plain-Text Messages:** `unlock_message`, `lock_message_indefinite`, and `title_message` are rendered as literal strings (no formatting codes or MiniMessage/JSON components).
- **Minute-Precision Commands:** Command datetime arguments accept `yyyy-MM-dd HH:mm` (without seconds).
- **Player-Only Eviction:** Locking evicts non-bypass players from The End; non-player entities, mobs, and dropped items in The End are unaffected.
