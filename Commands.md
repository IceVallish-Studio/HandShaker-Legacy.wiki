### New commands (4.0.0)

In 4.0.0 was fully redesigned config system by removing operation modes, blacklist and whitelist, to make mod handling more personalized. Instead was introduced `<status>` which can be `allowed / required / blacklisted`.

- `/handshaker reload` - Reloads config and blacklist.
- `/handshaker add <mod> <status>` - Adds a mod from your client mods to the config with allowance status.
- `/handshaker remove <mod>` - Removes a mod from the config.
- `/handshaker player <player>` (Paper) - Shows a list of user mods in chat in format `mod (status) [A] [R] [B]` where [A] [R] and [B] is buttons to set mods allowance status.
- `/handshaker player <player> <player mod> <status>` (Fabric server) - Due some technical issues fabric server doesn't list player mods in chat like paper server does, but through this command still can see the list of mods and add them to the config with allowance status.
- `/handshaker change <mod> <status>` - Changes the allowance status of the mod.
- `/handshaker list` - Displays a list of mods in config with their statuses. (Paper server offers additionally to remove mods from config)


### Legacy commands (1.0.0-3.0.0)

- `/handshaker reload` — Reloads config and blacklist.
- `/handshaker add <mod to blacklist>` — Adds a mod to the blacklist.
- `/handshaker remove <mod>` — Removes a mod from the blacklist.
- `/handshaker mode whitelist|blacklist` (3.0.0)
- `/handshaker whitelist_update <player>` (3.0.0) - Updates whitelist on based player client mods
- `/handshaker player <player> <mod to blacklist>` (2.0.0+) — shows list of other user mods to blacklist mods easier.