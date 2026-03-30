This guide is for **end users** of the PermaClicker client mod.

## 1. What PermaClicker is

PermaClicker is a **client-side mod** that can keep mining/click input active while enabled.

It is not a server plugin and does not require server-side installation.

## 2. Requirements

- matching Minecraft version for your loader setup
- Fabric or NeoForge client environment
- Java runtime matching your target Minecraft version (current mapping: Java 21 for `1.21.x`, Java 25 for `26.1`)
- both mod files:
  - `permaclicker`
  - `turtle-lib-mod` (required dependency)

## 3. Installation

1. Put both mod JARs into your client `mods/` folder.
2. Start the game once.
3. Open the PermaClicker in-game configuration screen.

## 4. In-game configuration

PermaClicker lets you configure:

- enabled state
- toggle key
- overlay enabled / overlay color
- runtime mode (`Focused` or `Background`)
- auto-stop timer (`0..9999` minutes)
- movement lock while active
- update check enabled
- update channel (Stable / Beta / Alpha)

### Runtime mode behavior (current)

- **Focused**
  - PermaClicker runs only while the game window is actively focused.
  - Pressing `ESC` while PermaClicker is active stops it and opens the pause menu.
- **Background**
  - PermaClicker may continue while unfocused/minimized (depending on config).
  - While active, pause-opening via `ESC` is blocked to prevent runtime interruption.

### Chat behavior while active

When PermaClicker is enabled, opening chat is intentionally blocked.

If you need chat input, disable PermaClicker first.

## 5. Update behavior

Update checks can be enabled/disabled and use channels:

- **Stable**: release-only
- **Beta**: stable + beta
- **Alpha**: includes alpha builds

Provider metadata is maintained in `update-sources.properties`.

## 6. Troubleshooting

| Symptom | What to check |
| --- | --- |
| Mod not loading | Ensure `turtle-lib-mod` is installed and versions are compatible. |
| No update message | Verify update checks are enabled and channel selection is not too strict. |
| Overlay missing | Check overlay enabled and mode in config screen. |
| Runs while minimized unexpectedly | Verify runtime mode setting in config screen. |
| `ESC` does not open pause menu | Expected while active in **Background** mode. Switch to **Focused** mode or disable PermaClicker first. |
| Chat does not open | Expected while PermaClicker is active. Disable it first, then open chat. |
| Modrinth App shows version `Unknown` | Usually happens with manually copied/local JARs; Modrinth-managed installs are identified more reliably. |

## 7. Safety notice

PermaClicker automates input behavior.

Use it only where this is explicitly allowed. On many servers this can violate rules and may lead to sanctions (kick/ban).
