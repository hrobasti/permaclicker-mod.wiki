This guide targets contributors who build, extend, or review PermaClicker.

## 1. Repository layout

```text
mods/permaclicker-mod/
├─ common/      # loader-neutral logic, config model/store, facades
├─ fabric/      # Fabric entrypoint + UI + runtime bindings
├─ neoforge/    # NeoForge entrypoint + UI + runtime bindings
├─ update-sources.properties
└─ README.md
```

PermaClicker depends on `mods/turtle-lib-mod`.

## 2. Tooling requirements

- JDK depends on target Minecraft/matrix (`java_language_version`)
- current mapping: Java 21 for `1.21.x`, Java 25 for `26.1`
- source of truth: `config/matrix-targets.json` (`java` field)
- loader-local Gradle wrappers: `fabric/gradlew` / `fabric/gradlew.bat`, `neoforge/gradlew` / `neoforge/gradlew.bat`

## 3. Build and test

Use **test tasks** for normal validation/debugging:

- `fabric/gradlew test`
- `neoforge/gradlew test`

If you are inside a monorepo workspace with a root orchestrator, equivalent `-p` root commands are still valid.

## 4. Architecture rule (important)

Direct turtle-lib usage is restricted to facades in `common`:

- `LocaleFacade`
- `MessageFacade`
- `UpdateFacade`
- `VersionFacade`

Feature/UI/entrypoint code must not import turtle-lib helpers directly.

## 5. Config model notes

The config model includes:

- runtime toggles (enabled, keybind, overlay, runtime mode)
- safety controls (auto-stop, movement lock)
- update controls (`updateCheckEnabled`, `UpdateChannel`)

Runtime mode is represented by `runWhenUnfocused` / `runWhenMinimized` flags in config.

## 6. Runtime UX contract (important)

Current expected interaction behavior (Fabric + NeoForge):

- Chat opening is blocked while PermaClicker is enabled.
- In background contexts (unfocused/minimized active mode), pause opening is blocked.
- In focused-only mode, pressing `ESC` while active stops PermaClicker and allows pause menu.

If this behavior changes, update both:

- mixin logic (`*PauseScreenSetScreenMixin`, `*PauseEscKeyMixin`)
- user-facing docs (`README.md`, `wiki/user-guide.md`)

## 7. Update source metadata pipeline

Update provider metadata is maintained in `update-sources.properties` (flat key/value).

During `common:processResources`, it is copied into resources as:

- `permaclicker-update-sources.properties`

`PermaClickUpdateService` loads this bundled resource via `java.util.Properties`.

## 8. Release/documentation workflow

Before publishing to GitHub/Modrinth/CurseForge:

1. run all relevant `test` tasks
2. build loader artifacts (clean-first):
   - `fabric/gradlew clean build`
   - `neoforge/gradlew clean build`
3. verify generated jars in `dist` and loader `build/libs` outputs
4. confirm `common` classes are bundled in PermaClicker loader jars when validating release contents
5. confirm README and wiki reflect current behavior
6. verify update channel semantics (Stable/Beta/Alpha) and defaults

## 9. Contribution checklist

- keep code changes loader-safe and minimal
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

- `wiki/translations.md`
