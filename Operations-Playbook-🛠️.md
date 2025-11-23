Keep UnderwaterTrees healthy across dev, staging, and production with these bite-sized tips.

## 🔄 Routine Care
- **Reload window:** Use `/underwatertrees reload` during maintenance to pick up config or language edits without rebooting the server.
- **Watcher strategy:** Leave `config_watch_enabled` on for day-to-day tweaks; switch it off temporarily when performing bulk edits or syncing files via git to avoid mid-edit reloads.
- **Logs as signals:** With `log-stats: true`, startup and reload banners summarize how many soils/saplings are active. Spikes hint at config merge issues.

## 🚀 Rollouts
1. Copy the new JAR into a staging server.
2. Review the generated `config.yml` diff (new defaults append automatically).
3. Verify underwater placement with a couple of popular saplings.
4. Promote the same JAR + config to production.

## 📡 Update Checker
- Runs automatically every `update-interval-hours` (default 24).
- Honors `filter-by-server-version` to avoid incompatible builds.
- Delivers notifications to console and ops (`underwatertrees.update`).
- Set `include-prereleases: true` if you want to test beta builds early.

## 🧪 Troubleshooting Cheatsheet
| Symptom | Quick Checks |
| --- | --- |
| Saplings still pop off | Ensure soil + water rules match your config; toggle `protect-underwater-saplings`. |
| Nothing happens when placing | Confirm the material names are uppercase Bukkit IDs and that they are set to `true`. |
| Config keys missing after update | Restart or reload once so the watcher merges new defaults into your file. |
| Command missing | Check Paper logs for earlier load errors (usually wrong server version). |

## ⚙️ Performance Notes
- The plugin listens to placement + physics events only for the enabled materials, so large `soils` / `saplings` maps are safe.
- Lowering `config_watch_interval_seconds` increases file I/O. Keep it ≥5 if you run on slow disks.
- Metrics are asynchronous via bStats—only disable them if policy requires.