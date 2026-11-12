# Developer Guide

This guide targets contributors who build, extend, or review PermaClicker.

## 1. Repository layout

```text
permaclicker-mod/
├─ common/      # loader-neutral logic, config model/store, facades (no Minecraft classes)
├─ client/      # shared Minecraft-dependent runtime (executors, accessor mixins), bundled into both loader jars
├─ fabric/      # Fabric entrypoint + UI + runtime bindings
├─ neoforge/    # NeoForge entrypoint + UI + runtime bindings
├─ config/      # matrix-targets.json (versions SSOT), mod.properties (mod id/name/group)
├─ gradle/      # wrapper + shared build scripts (matrix defaults, Java conventions, mod info, TurtleLib dependency)
├─ settings.gradle, build.gradle, gradlew   # standalone build + repo-level tasks
├─ version.properties                       # mod version + required TurtleLib version
├─ update-sources.properties
└─ README.md
```

PermaClicker depends on [TurtleLib](https://github.com/hrobasti/turtle-lib-mod). It compiles against the TurtleLib core jar attached to the TurtleLib GitHub release, whose version is `turtlelib_dependency_version` in `version.properties`. The same value is the minimum TurtleLib version in the mod metadata. Players install TurtleLib as its own mod; PermaClicker jars do not bundle it.

## 2. Tooling requirements

- A JDK 17+ to start Gradle. The compile toolchain (the `java` value of the selected matrix target, currently Java 25) is detected automatically or downloaded.
- Source of truth for versions: `config/matrix-targets.json`. Builds without parameters use the first target.
- Use this repository's own wrapper: `./gradlew`. It is a standalone build.

## 3. Build and test

Use **test tasks** for normal validation/debugging:

- `./gradlew testPermaClicker`

Code formatting:

- Java formatting is enforced with Spotless (Eclipse JDT formatter, settings in `config/spotless-eclipse-formatter.properties`). `spotlessCheck` runs with `build`, `testPermaClicker` and `releasePermaClicker` and fails on unformatted code; `./gradlew spotlessApply` fixes it.
- Null safety is checked with JSpecify: every package is `@NullMarked` (`package-info.java`), and values that may be null are marked `@Nullable`. `nullCheck` runs the Eclipse compiler with the rules in `config/jdt_null_analysis.prefs` (the same ones VS Code uses) on every source set; it runs with `check`, `build` and `testPermaClicker` and fails on any null warning.
- All text files use LF line endings, only `*.bat` uses CRLF (`.gitattributes`, `.editorconfig`).

To develop PermaClicker and TurtleLib together, clone TurtleLib next to this repository (`../turtle-lib-mod`) and add `-PuseLocalTurtleLib=true`. The build then uses the local TurtleLib sources instead of the release jar. Inside the hrobasti-mods workspace this is the default.

## 4. Architecture rule (important)

TurtleLib is used only through `UpdateFacade` in `common`; feature, UI and entrypoint code never import TurtleLib. Add a facade only when PermaClicker starts using another TurtleLib part. Translations use Minecraft's lang files (`assets/permaclicker/lang/*.json`), not TurtleLib.

## 5. Config model notes

The config model includes:

- runtime toggles (enabled, overlay, runtime mode); the hotkeys live in Minecraft's controls (`options.txt`), not in this config
- click mode (`ClickMode`: `MINING` / `MOB_ATTACK`), `attackBufferTicks` (`0..20`, default `2`) and `hitArmorStands` (default `true`)
- safety controls (auto-stop, movement lock)
- update controls (`updateCheckEnabled`, `UpdateChannel`)

Runtime mode is represented by the `runInBackground` flag in config.

New config fields are additive: missing values in an existing file fall back to their defaults, so no `configVersion` bump is needed. An unreadable file is moved to `permaclicker.json.broken` and defaults are used; saving writes a temporary file first and then replaces the config.

Mob-attack hit timing lives in the loader-neutral, unit-tested `AttackCadence` (`common`); `MobAttackExecutor` (`client`) only feeds it the crosshair target and attack cooldown and triggers vanilla `startAttack()`. Targets are living `Mob`s and, with `hitArmorStands`, non-marker armor stands outside Creative mode; for armor stands `AttackCadence` enforces `ARMOR_STAND_MIN_HIT_GAP_TICKS` since the previous hit, because vanilla breaks a stand hit twice within 5 ticks.

Private Minecraft members are reached through compile-checked accessor mixins in `client` (`permaclicker.client.mixins.json`, registered by both loaders), never through reflection by name.

Mining advances at most once per client tick: executors stop after the first advancing call, and `MinecraftContinueAttackGuardMixin` skips vanilla's own `continueAttack` for the rest of a tick once PermaClicker already advanced (`MiningTickGuard`). Do not add extra destroy calls per tick; servers flag faster-than-vanilla mining.

### Client structure and mixins

`PermaClickClient` (`client`) is the whole client runtime: config, update check, tick handling, key handling and the context checks the mixins use. The loader modules only call `PermaClickClient.init(...)`, register the two key mappings and forward their tick and disconnect events; the config screen `PermaClickConfigScreen` is shared as well (Fabric via Mod Menu, NeoForge via `IConfigScreenFactory`).

All mixins live in `client` (`permaclicker.client.mixins.json`, registered by both loaders):

- `ChatOpenBlockMixin` — cancels `Gui.openChatScreen` / `openChatAndAddText` while the chat-block context is active.
- `PauseScreenSetScreenMixin` — intercepts `Minecraft.setScreenAndShow` to block pause/config screens per runtime mode.
- `PauseEscKeyMixin` — blocks ESC-opening the pause menu while active (focused mode stops PermaClicker instead).
- `KeyMappingAccessor` — reads the key the attack mapping is bound to, so PermaClicker clicks the player's own binding.
- `MinecraftAttackInvoker` / `MultiPlayerGameModeAccessor` — compile-checked access to private attack/destroy members.
- `MinecraftContinueAttackGuardMixin` — cancels vanilla `continueAttack` for the rest of a tick once PermaClicker's own mining tick already advanced (`MiningTickGuard`). It also stops vanilla's `continueAttack(false)` → `stopDestroyBlock()` from resetting progress while the mouse is not grabbed (background mode).

Key mappings and config screens are wired without reflection: `PermaClickKeyMappings` (`client`) defines both keys and the `permaclicker:permaclicker` category (lang key `key.category.permaclicker.permaclicker`). Fabric registers them via `KeyMapping.Category.register` + `KeyMappingHelper.registerKeyMapping`, NeoForge via `RegisterKeyMappingsEvent.registerCategory` / `register`. The toggle key is read with `consumeClick()`, so no press is lost while a screen is open. In Mining mode an attack only starts when the crosshair is on a block (`MiningTarget`), and the remembered destroy target is dropped as soon as the crosshair leaves it.

## 6. Runtime UX contract (important)

Current expected interaction behavior (Fabric + NeoForge):

- Chat opening is blocked while PermaClicker is enabled.
- In background contexts (unfocused/minimized active mode), pause opening is blocked.
- In focused-only mode, pressing `ESC` while active stops PermaClicker and allows pause menu.

If this behavior changes, update both:

- mixin logic (`ChatOpenBlockMixin`, `PauseScreenSetScreenMixin`, `PauseEscKeyMixin`)
- user-facing docs (`README.md`, the GitHub wiki's User Guide page)

## 7. Update source metadata pipeline

Update provider metadata is maintained in `update-sources.properties` (flat key/value).

During `common:processResources`, it is copied into resources as:

- `permaclicker-update-sources.properties`

`PermaClickUpdateService` loads this bundled resource via `java.util.Properties`.

## 8. Release/documentation workflow

Before publishing to GitHub/Modrinth/CurseForge:

1. run all relevant `test` tasks
2. build loader artifacts (clean-first):
    - `./gradlew releasePermaClicker`
3. verify generated jars in `dist` and loader `build/libs` outputs
4. confirm `common` classes are bundled in PermaClicker loader jars when validating release contents
5. confirm README and wiki reflect current behavior
6. verify update channel semantics (Stable/Beta/Alpha) and defaults

## 9. Contribution checklist

- keep code changes loader-safe and minimal
- run `./gradlew spotlessApply` before committing
- add/update tests for behavior changes
- keep user-facing text in docs and locale keys aligned

## 10. Locale key naming convention (i18n)

Locale keys must be grouped by feature/setting and use dot-separated segments.

### 10.1 Base pattern

- **Labels / fixed texts**: `permaclicker.<area>.<setting>[.<detail>]`
- **State values** (shared): `permaclicker.config.value.on|off`
- **Tooltips**: `permaclicker.<area>.<setting>.tooltip.<variant>.<kind>`

Where:

- `<area>` is typically `config` or `update`
- `<setting>` is the exact setting path (e.g. `runtime_mode`, `overlay.enabled`, `update.channel`)
- `<variant>` identifies option/state (e.g. `focused`, `background`, `on`, `off`, `stable`, `any`)
- `<kind>` is usually `desc` (description) or `label`

### 10.2 Examples

- `permaclicker.config.runtime_mode` (setting label)
- `permaclicker.config.runtime_mode.tooltip.focused.desc`
- `permaclicker.config.auto_stop_minutes.tooltip.range.desc`
- `permaclicker.config.overlay.color.tooltip.any.label`
- `permaclicker.config.update.channel.tooltip.beta.desc`

### 10.3 Rules for new keys

- Keep language files structurally identical and in the same order.
- Place keys in thematic blocks: base strings first, then one block per setting (label + values + tooltips).
- Do not introduce underscore-based pseudo-groups for new tooltip keys (e.g. avoid `tooltip.overlay_enabled.*`); use setting-path segments instead (`overlay.enabled.tooltip.*`).

For translation file naming, language-code mapping, and contribution workflow, see:

- the GitHub wiki's Translations page
