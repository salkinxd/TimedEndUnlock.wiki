# Development Requirements

This page documents the toolchain, build system, and workspace setup required to build, run, and debug **Timed End Unlock** from source.

---

## Toolchain & SDK Versions

| Tool / Dependency | Version | Configuration Source |
|---|---|---|
| **Java Development Kit (JDK)** | **Java 25** (`JavaLanguageVersion.of(25)`) | `build.gradle.kts` (`options.release.set(25)`, `UTF-8`) |
| **Gradle** | **Gradle Wrapper** (Kotlin DSL) | `./gradlew` / `./gradlew.bat` |
| **Quilt Loom (No-Remap)** | `1.15.1` (`org.quiltmc.loom.no_remap`) | `gradle/libs.versions.toml` |
| **Minecraft** | `26.3` (`com.mojang:minecraft:26.3`) | `gradle/libs.versions.toml` |
| **Quilt Loader** | `0.30.2` (`org.quiltmc:quilt-loader:0.30.2`) | `gradle/libs.versions.toml` |
| **Fabric API** | `0.165.0+26.3` (`net.fabricmc.fabric-api:fabric-api`) | `gradle/libs.versions.toml` |
| **SpongePowered Mixin** | `0.8` (`compatibilityLevel: JAVA_25`) | `src/main/resources/timed_end_unlock.mixins.json` |

> **No-Remap Mode:** This project uses `org.quiltmc.loom.no_remap` targeting Minecraft `26.3` with official runtime names. Mixin targets use official method/class names directly without a refmap, and Loom run configurations automatically pass `-Dloader.disableEnvironmentStrip=true`.

---

## Setting Up a Development Environment

### 1. Install JDK 25
Install a Java 25 distribution (such as [Eclipse Temurin 25](https://adoptium.net/)) and ensure `JAVA_HOME` points to it, or allow Gradle Toolchain auto-provisioning to locate your installed JDK 25:

```bash
java -version
# Expected: openjdk version "25..."
```

### 2. Clone the Repository

```bash
git clone https://github.com/salkinxd/TimedEndUnlock.git
cd TimedEndUnlock
```

### 3. Build the Project

Use the included Gradle Wrapper (never rely on a system-installed Gradle version):

```bash
# Linux / macOS
./gradlew build

# Windows (PowerShell / CMD)
.\gradlew.bat build
```

Compiled artifacts are generated in `build/libs/`:
- `timed-end-unlock-<version>.jar` — Distributable mod JAR.
- `timed-end-unlock-<version>-sources.jar` — Sources JAR.

### 4. Running in Development

Quilt Loom provides run tasks pre-configured with `-Dloader.disableEnvironmentStrip=true` and `-Xmx4G`:

```bash
# Launch a local development dedicated server (run/ directory)
./gradlew runServer

# Launch a local development Minecraft client
./gradlew runClient
```

---

## Project Structure

```text
TimedEndUnlock/
├── .github/workflows/
│   └── build-release.yml                        # CI build + rolling main-latest prerelease
├── gradle/
│   └── libs.versions.toml                       # Central version catalog
├── src/main/
│   ├── java/at/salkin/timedendunlock/
│   │   ├── TimedEndUnlock.java                  # ModInitializer entrypoint, tick & block hooks, eviction
│   │   ├── Config.java                          # TOML config loader/writer (config/timed_end_unlock.toml)
│   │   ├── ModCommands.java                     # /endunlock commands & Fabric Permission API nodes
│   │   └── mixin/
│   │       └── EndPortalBlockMixin.java         # EndPortalBlock.entityInside injection & lava protection
│   └── resources/
│       ├── quilt.mod.json                       # Quilt mod metadata & entrypoint descriptor
│       └── timed_end_unlock.mixins.json         # Mixin configuration (JAVA_25)
├── build.gradle.kts                             # Gradle Kotlin DSL build script
├── gradle.properties                            # Mod version, group, archive name, JVM memory flags
└── settings.gradle.kts                          # Quilt, Fabric, and Gradle plugin repositories
```
