# Contributing Guidelines

Thank you for your interest in contributing to **Timed End Unlock**! Please review these guidelines before opening an issue or submitting a pull request.

---

## Reporting Issues & Suggesting Features

When opening an issue on [GitHub Issues](https://github.com/salkinxd/TimedEndUnlock/issues):
- **Bug Reports:** Include the exact mod version, Quilt Loader version, Fabric API version, `config/timed_end_unlock.toml` contents, steps to reproduce, and relevant server log output (`logs/latest.log`).
- **Feature Requests:** Clearly describe the server administration or gameplay use case and explain why it fits into the core scope of Timed End Unlock.

---

## Pull Request Workflow

1. **Fork & Branch:** Fork the repository and create a focused branch off `main` (e.g., `fix/portal-eviction` or `feat/custom-sound`).
2. **Keep Changes Surgical:**
   - Focus each pull request on a single bug fix or feature.
   - Avoid unrelated formatting changes, speculative abstractions, or extra external dependencies unless strictly necessary.
3. **Verify the Build:** Ensure your code compiles cleanly without deprecation warnings under Java 25:
   ```bash
   ./gradlew build
   ```
4. **In-Game Verification:** Before submitting a PR that touches runtime behavior, verify in `./gradlew runServer` (or `./gradlew runClient`):
   - Eye of Ender blocking and portal entry blocking while locked.
   - Fire Resistance application when stepping into a locked portal.
   - `/endunlock`, `/endunlock reload`, `/endunlock lock`, and `/endunlock unlock` round-trip persistence to `config/timed_end_unlock.toml`.
   - Player eviction from `minecraft:the_end` back to recorded entry points (`config/timed_end_unlock_entries.dat`) or Overworld spawn.
   - Bypass permission behavior (`timed_end_unlock:bypass` and live revocation).

---

## Coding Standards & Architecture Rules

- **Java 25 & UTF-8:** All source files must compile with `--release 25`, UTF-8 encoding, and `-Xlint:deprecation` enabled.
- **No-Remap Minecraft 26.3 API:** Use official Minecraft `26.3` classes and methods directly (e.g., `net.minecraft.resources.Identifier`, `Player.sendSystemMessage`, `ServerLevel.players()`, `TeleportTransition`).
- **Fail-Open Design:** Configuration or I/O errors must be logged clearly via `TimedEndUnlock.LOGGER` and fail open rather than crashing the server or trapping players inside The End.
- **Minimal Footprint:** Keep configuration parsing, persistence, and Mixin hooks lightweight and dependency-free beyond Quilt Loader and Fabric API.

---

## License & Attribution

By contributing to Timed End Unlock, you agree that your contributions will be licensed under the **[Timed End Unlock Noncommercial License 1.0](https://github.com/salkinxd/TimedEndUnlock/blob/main/LICENSE.md)**:
- **Noncommercial Use Only:** The software and derivatives may not be sold, included in paid modpacks/paywalls, or used on monetized servers without prior written consent from the copyright holder (`salkin`).
- **Attribution & Share-Alike:** Modified versions must credit the original author (`salkin`), state that modifications were made, and be distributed under the exact same license terms.
