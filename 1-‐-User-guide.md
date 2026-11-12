# User Guide

This guide is for **end users** of the PermaClicker client mod.

## 1. What PermaClicker is

PermaClicker is a **client-side mod** that can keep mining/click input active while enabled.

It is not a server plugin and does not require server-side installation. If it ends up on a dedicated server anyway (for example in a copied modpack), Fabric and NeoForge servers skip it and start normally.

## 2. Requirements

- matching Minecraft version for your loader setup
- Fabric or NeoForge client environment
- Java runtime for the current target baseline (Java 25 for `26.3`)
- both mod files:
    - `permaclicker`
    - `turtle-lib-mod` (required dependency): PermaClicker 2.0.0 and newer need TurtleLib **2.0.0 or newer**; PermaClicker up to 1.4.0 needs TurtleLib 1.x. Always update both together.

## 3. Installation

1. Put both mod JARs into your client `mods/` folder.
2. Start the game once.
3. Open the PermaClicker in-game configuration screen.

## 4. In-game configuration

PermaClicker lets you configure:

- enabled state
- toggle key and settings key (in Minecraft's controls, section "PermaClicker")
- overlay enabled / overlay color
- runtime mode (`Focused` or `Background`)
- click mode (`Mining` or `Mobs & Animals`)
- attack buffer (`0..20` ticks, default `2`) — only used in `Mobs & Animals` mode
- hit armor stands (on by default) — only used in `Mobs & Animals` mode
- auto-stop timer (`0..9999` minutes) — counts down only on successful mining ticks (in `Mobs & Animals` mode: on every active tick, including ticks spent waiting for the cooldown or a target), not wall-clock time. If PermaClicker is currently suppressed (e.g. Focused mode while the window is unfocused), the on-screen countdown freezes instead of continuing to elapse.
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
    - Opening PermaClicker's own config screen (`u`) is also blocked while Background mode is active — this holds even if the game window currently has focus. Disable PermaClicker (`F7`) first if you need to change settings.

### Click mode behavior

- **Mining** (default)
    - Keeps the attack key held so the targeted block is mined continuously (e.g. cobblestone farms).
    - Only blocks are attacked: if a mob, animal or player stands in front of the block, nothing happens until it moves away.
- **Mobs & Animals**
    - Hits the mob or animal in your crosshair once per fully charged attack cooldown, so every hit lands at full strength (including sweep attacks with swords).
    - After the cooldown is full, PermaClicker waits the configured **attack buffer** (`0..20` ticks, 20 ticks = 1 second) as a safety margin against server lag. Raise it if hits do not land at full strength.
    - The cooldown adapts automatically to the held weapon and effects such as Haste or Mining Fatigue.
    - Any mob or animal can be hit (hostile mobs, farm animals, villagers, pets), but never players. Other entities such as item frames, boats or minecarts are ignored.
    - **Hit armor stands** (on by default) also hits armor stands, e.g. the one in a mob farm's killing chamber, whose hit sweeps all mobs around it with a Sweeping Edge sword. PermaClicker leaves at least 10 ticks between two hits on an armor stand, so it only wobbles and never breaks (vanilla breaks it after two hits within 5 ticks). In Creative mode armor stands are never hit, because a single hit would destroy them. Turn the option off to leave decorative armor stands alone.
    - If no mob or animal is targeted, nothing happens: no blocks are mined and no swings into the air. A mob or animal that walks into an already charged crosshair is hit immediately.
    - These are full-strength hits, **not** jump critical hits; PermaClicker never jumps for you.
    - The status overlay shows the active click mode (`Mining` / `Mobs & Animals`).

### Chat behavior while active

When PermaClicker is enabled, opening chat is intentionally blocked.

If you need chat input, disable PermaClicker first.

## 5. Update check & privacy

When the game starts, PermaClicker checks once in the background whether a newer version exists, and shows a chat message with links after you join a world. The check is on by default; turn it off with **Update check** in the settings. The channel (**Stable**: releases only, **Beta**: releases and betas, **Alpha**: everything) decides which versions count.

- **Queried services** (only platforms where PermaClicker is published): `api.modrinth.com` (Modrinth, official API) and `api.cfwidget.com` (CFWidget, an unofficial third-party service that mirrors CurseForge data; it publishes no privacy policy and states that it stores no identifiable information).
- **Transmitted data:** your IP address (part of every web request), the mod name and version (user agent), the Minecraft version, the loader (Fabric or NeoForge) and the project ID. No account, player or world data.
- Modrinth's handling of request data: [Modrinth privacy policy](https://modrinth.com/legal/privacy).
- With Mod Menu installed (Fabric), Mod Menu additionally checks your installed mods on Modrinth; that check is configured in Mod Menu's own settings.

Update project IDs are maintained in `update-sources.properties`.

## 6. Troubleshooting

| Symptom                              | What to check                                                                                            |
| ------------------------------------ | -------------------------------------------------------------------------------------------------------- |
| Mod not loading                      | Ensure `turtle-lib-mod` is installed and versions are compatible.                                        |
| No update message                    | Verify update checks are enabled and channel selection is not too strict.                                |
| Overlay missing                      | Check overlay enabled and mode in config screen.                                                         |
| Mobs & Animals hits feel weak        | Increase the attack buffer in the config screen (e.g. to `4`) to compensate for server lag.              |
| Mobs & Animals does nothing          | Make sure the mob or animal is directly in your crosshair and within reach. Players are never attacked.  |
| Runs while minimized unexpectedly    | Verify runtime mode setting in config screen.                                                            |
| `ESC` does not open pause menu       | Expected while active in **Background** mode. Switch to **Focused** mode or disable PermaClicker first.  |
| Chat does not open                   | Expected while PermaClicker is active. Disable it first, then open chat.                                 |
| Modrinth App shows version `Unknown` | Usually happens with manually copied/local JARs; Modrinth-managed installs are identified more reliably. |

## 7. Safety notice

PermaClicker automates input behavior.

Use it only where this is explicitly allowed. On many servers this can violate rules and may lead to sanctions (kick/ban).
