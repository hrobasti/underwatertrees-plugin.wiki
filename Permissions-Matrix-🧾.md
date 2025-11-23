| Node | Default | What it grants |
| --- | --- | --- |
| `underwatertrees.reload` | `op` | Allows running `/underwatertrees reload` via chat or console. Reloads config + language files instantly. |
| `underwatertrees.update` | `op` | Receives join-time update reminders when the checker finds a newer version. |

## Notes
- Console always bypasses these checks.
- Combine with your favorite permission plugin (LuckPerms, EssentialsX, etc.) to grant reload access to trusted staff without full operator powers.
- Update notifications respect `notify-op-join`. Disable the config flag if you want to keep the node assigned but silence reminders.
