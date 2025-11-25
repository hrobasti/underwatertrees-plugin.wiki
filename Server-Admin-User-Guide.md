Everything you need to operate UnderwaterTrees on a Paper 1.21.x server.

## 1. Requirements Checklist
- Paper server (or fork) on **Minecraft 1.21.x**. Spigot/vanilla are unsupported.
- **Java 21** runtime.
- Ability to upload plugins and execute commands in console or in-game (recommended: operator permissions or LuckPerms).

## 2. Installation Flow
1. Download the latest `underwatertrees-paper-<version>.jar` release.
2. Drop the JAR into `plugins/`.
4. Start the server once. Underwater Trees creates:
   - `plugins/UnderwaterTrees/config.yml`
   - `plugins/UnderwaterTrees/lang/<locale>.yml`
   - `plugins/UnderwaterTrees/licenses/` (third-party texts)
3. Edit `config.yml` (saplings, soils, chat prefix, watcher settings).
4. Rund `/underwatertrees reload` after any edits to apply the changes instantly (console or with permission `underwatertrees.admin`).

## 3. Core Configuration
All options live in `plugins/UnderwaterTrees/config.yml`. New default keys are merged automatically whenever the plugin reloads, so you only maintain the values you change.

### General Section
| Key | Default | Purpose |
| --- | --- | --- |
| `language` | `en_US` | Locale loaded from `lang/<code>.yml`. Missing keys fall back to English. |
| `chat-prefix-label` | `UwTrees` | Text rendered inside `<prefix_label>` placeholder. |
| `startup-banner-enabled` | `true` | Shows the MiniMessage banner on enable. |
| `config-watch-enabled` | `true` | Async file watcher that auto-reloads config + locales. |
| `config-watch-interval-seconds` | `5` | Poll interval (minimum 1 second). |
| `update-check.enabled` | `true` | Contacts Modrinth/Hangar for updates. |
| `update-check.sources` | `0` | Source mode: `0` = Modrinth + Hangar, `1` = Modrinth only, `2` = Hangar only. |
| `update-check.interval-hours` | `24` | Poll interval (minimum 1 hour). |
| `update-check.include-prereleases` | `false` | Whether beta/alpha builds qualify as latest. |
| `update-check.filter-by-server-version` | `true` | Prefer provider entries that match the running server version. |
| `update-check.notify-console` / `update-check.notify-op-join` | `true` | Console summary and join hints for ops or players with `underwatertrees.update.notify`. |
| `update-check.notify-console-always-shown` | `false` | When true, always logs provider summaries even when no update is available (legacy behavior). |
| `metrics-enabled` | `true` | Toggle for bStats telemetry. |

### Placement & Protection
| Key | Default | Notes |
| --- | --- | --- |
| `require-water-above` | `false` | Force water directly above the target block. |
| `protect-underwater-saplings` | `true` | Cancels physics/fluid breaks while placement requirements remain valid. |
| `growth-light-override.enabled` | `true` | Keeps saplings alive by bypassing vanilla light rules. |
| `growth-light-override.minimum-level` | `1` | Light level threshold (0–15). Invalid values fall back to 10. |
| `growth-light-override.attempt-period-seconds` | `560` | Interval between growth scans (minimum 1). Raise this to slow the pacing toward vanilla. |
| `growth-light-override.attempt-chance` | `0.25` | Chance per scan (0–1) that each tracked sapling attempts to grow. Lower values ≈ fewer tries per minute. |

### Materials
```
soils:
  DIRT: true
  MUD: true
saplings:
  MANGROVE_PROPAGULE: true
  OAK_SAPLING: true
```
- Boolean maps accept Bukkit `Material` names. Unknown entries are ignored.
- Leave sections empty to fall back to bundled defaults.

## 4. Localization
- Locale files live in `plugins/UnderwaterTrees/lang/<locale>.yml` and use MiniMessage formatting.
- `<prefix>` and `<prefix_label>` are injected automatically, along with placeholders such as `<label>`, `<code>`, `<local>`, `<remote>`.
- Bundled locales: en_US, de_DE, ar_SA, es_ES, fr_FR, it_IT, ja_JP, ko_KR, nl_NL, pl_PL, pt_PT, tr_TR, uk_UA, zh_CN.
- `/underwatertrees reload` refreshes both config and language changes; missing keys fall back to English.

## 5. Commands & Permissions
| Command | Permission | Default | Description |
| --- | --- | --- | --- |
| `/underwatertrees reload` | `underwatertrees.admin` | op | Reloads config, watchers, locales, and logs active materials. |
| *(join notification)* | `underwatertrees.update.notify` | op | Receive chat reminders when updates are available. |

Use LuckPerms (or equivalent) to delegate without giving full operator access.

## 6. Monitoring & Maintenance
- **Update checks:** Configure `update-check.sources`, `update-check.include-prereleases`, and `update-check.filter-by-server-version` to match your policy. Console logs list which provider responded.
- **Config watcher:** Leave `config-watch-enabled` true so external edits auto-merge; after large edits, run `/underwatertrees reload` manually to confirm.
- **Metrics:** `metrics-enabled` toggles participation. Global opt-out remains available in `plugins/bStats/config.yml`.

## 7. Troubleshooting
| Symptom | Resolution |
| --- | --- |
| Saplings still break underwater | Ensure `protect-underwater-saplings` is true, soil entry is enabled, and water/conditions remain valid. |
| Command inaccessible | Grant `underwatertrees.admin` (or use LuckPerms to assign). Confirm the plugin enabled successfully on boot. |
| Config changes ignored | Watcher interval may not have elapsed; run `/underwatertrees reload` or verify YAML syntax. |
| Update reminders missing | Check `update-check.enabled`, `update-check.notify-*`, and ensure the server can reach Modrinth/Hangar. |
| Metrics log warnings | Set `metrics-enabled: false` or fix global bStats configuration. |

## 8. FAQ Snippets
- **Can players plant any custom sapling underwater?** Yes, as long as you add the Bukkit material to `saplings`. Unknown entries simply do nothing.
- **Does the plugin support different settings per world?** Not natively. Combine with a region/flag plugin or separate server profile if you need diverging rules.
- **Will light override cause TPS issues?** The override is lightweight; it only schedules growth attempts for saplings that meet your configured thresholds.
- **How do I audit what changed after reload?** Enable `log-stats`/`log-detail` to print counts and explicit lists of active saplings/soils each time the plugin reloads.
- **Can I run without the watcher?** Yes. Set `config-watch-enabled` to false if you prefer manual reloads. Just remember to run `/underwatertrees reload` after every edit.
- **What happens if bStats is disabled globally?** Underwater Trees respects the global `plugins/bStats/config.yml` opt-out and will log that metrics are turned off.
