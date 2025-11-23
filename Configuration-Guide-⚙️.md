All options saved in `plugins/UnderwaterTrees/config.yml`. They can be edited while the server runs and reloaded with `/underwatertrees reload`.

## 🌐 Language & Logging
| Key | Default | What it does |
| --- | --- | --- |
| `language` | `en_US` | Picks the YAML file inside `plugins/UnderwaterTrees/lang/`. Missing keys fall back to English silently. |
| `log-stats` | `true` | Prints counts of enabled soils/saplings on startup and reload. |
| `log-detail` | `false` | Lists every enabled material. Handy when debugging typos. |

## 🔁 Config Watcher
| Key | Default | Notes |
| --- | --- | --- |
| `config_watch_enabled` | `true` | Watches `config.yml` for external edits and merges new defaults about every 5 seconds. |
| `config_watch_interval_seconds` | `5` | Polling interval. Minimum 1 second; increase for noisy disks. |

## 🌱 Placement Rules
| Key | Default | Notes |
| --- | --- | --- |
| `require-water-above` | `false` | If `true`, saplings only place when a water block sits directly above the target block. |
| `protect-underwater-saplings` | `true` | Cancels physics + fluid events while placement requirements stay valid, reducing accidental breaks. |

## 📊 Metrics
| Key | Default | Notes |
| --- | --- | --- |
| `metrics-enabled` | `true` | Opts into anonymous [bStats](https://bstats.org) reporting (plugin ID 28005). Respect server privacy rules and set to `false` if needed. |

## 🔔 Update Checker
| Key | Default | Notes |
| --- | --- | --- |
| `update-check` | `true` | Global on/off switch. If disabled, none of the other update fields matter. |
| `update-interval-hours` | `24` | Minimum 1 hour. Checks Modrinth/Hangar on this schedule. |
| `include-prereleases` | `false` | When `true`, beta/alpha/rc builds are considered newer than the current stable version. |
| `filter-by-server-version` | `true` | Prefers builds tagged for the server's Minecraft version. Set `false` to see every release. |
| `notify-console` | `true` | Writes a one-line hint whenever the checker finds a newer build. |
| `notify-op-join` | `true` | Sends ops (or anyone with `underwatertrees.update`) a chat reminder when they join. |
| `update-sources` | `0` | `0` = Modrinth + Hangar, `1` = Modrinth only, `2` = Hangar only. |

## 🧱 Materials Maps
Two boolean maps decide which saplings and soils are allowed underwater.

```yaml
soils:
  DIRT: true
  MUD: true
  CLAY: false

saplings:
  OAK_SAPLING: true
  MANGROVE_PROPAGULE: true
  PALE_OAK_SAPLING: false
```

- Keys must match Bukkit `Material` names (uppercase, underscores).
- Unknown entries are ignored safely, making it fine to share configs across Minecraft versions.
- Leave both sections empty to fall back to the built-in defaults.

## ✅ Reload Flow
1. Edit `config.yml` (or other configuration files) with your changes.
2. Run `/underwatertrees reload` or wait for the watcher if it is enabled.
3. Watch the console output — it confirms merges and reports typos when `log-detail` is `true`.
