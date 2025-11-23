# Getting Started 🌊

A handy checklist to get UnderwaterTrees running on your Paper server in just a few minutes.

## 1️⃣ Check Requirements
- Paper 1.21.x server build (Spigot/Vanilla are not supported).
- JDK 21 for compiling or running Gradle tasks locally.
- `plugins` folder write access so configs and language files can be generated.

## 2️⃣ Install the Plugin
1. Download the latest `UnderwaterTrees-<version>.jar` from your release source.
2. Drop the JAR into `plugins/` on your Paper server.
3. Start the server once. The plugin creates `plugins/UnderwaterTrees/config.yml` plus the `lang/` folder automatically.

## 3️⃣ Configure It Your Way
- Open `plugins/UnderwaterTrees/config.yml`.
- Flip any sapling/soil entries to `true` that you want players to use underwater.
- Pick your language file (default `en_US`).
- Decide whether auto reloads (`config_watch_enabled`) and anonymous metrics should be active.
- Save the file and run `/underwatertrees reload` (console or in-game) to apply changes instantly.

## 4️⃣ Verify In-Game
- Try planting a configured sapling on an allowed soil block underwater.
- Toggle `require-water-above` to force or relax the water column requirement.
- Watch the console: startup logs report how many saplings/soils are active (enable `log-detail` for full lists).

## 5️⃣ Keep It Fresh
- Leave `config_watch_enabled: true` for automatic merges of new default options after updates.
- Check update notifications (`notify-console` / `notify-op-join`) to grab new builds early.
- Opt into bStats metrics (`metrics-enabled`) if you want to share anonymous usage stats with the maintainer.

## 6️⃣ Quick Troubleshooting
- **"Command not found"** → ensure the plugin loaded (look for errors on boot) and you have `underwatertrees.reload` permission.
- **"Sapling breaks instantly"** → enable `protect-underwater-saplings` or confirm the soil block + water above meet your configured rules.
- **"Config did not change"** → run `/underwatertrees reload` after editing or temporarily disable the watcher while making large edits.

Happy planting! 🌱
