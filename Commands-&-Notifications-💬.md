UnderwaterTrees keeps the surface small on purpose—there is only one administrative command plus the optional update reminder.

| Command | Permission | Default | Description |
| --- | --- | --- | --- |
| `/underwatertrees reload` | `underwatertrees.reload` | op | Reloads `config.yml`, `lang/`, listeners, and merges new defaults without restarting the server. |

## Update Notifications 🔔
- **Console log:** enabled via `notify-console: true` (default). Appears after each update check.
- **Operator join message:** gated by `underwatertrees.update`. Ops see a toast-style chat hint the first time they join after an update is found.

## Tips
- Use command blocks or scripts to run `/underwatertrees reload` after copying configs between servers.
- Combine with [LuckPerms](https://luckperms.net/) (or your favorite manager) to grant reload or update permissions to trusted staff without giving them full operator status.
