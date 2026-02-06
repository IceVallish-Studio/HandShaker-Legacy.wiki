### 6.0.0 Commands

New: `config` `manage` `mode` - updated command structure

- `/handshaker config <allow_bedrock | behavior | integrity | playerdb_enabled | whietlist> <value>` - Allows to edit config.yml with commands
- `/handshaker info (all_mods | configured_mods | mod)` - Shows general info, Info about all/single mods (required playerdb to be on) 
- `/handshaker manage <add | change | ignore | player | remove> ...` - Mod related management, categorized old commands
- `/handshaker mode <mods_blacklisted | mods_required | mods_whitelisted> <on | off>` - Allows to disable/enable lists 

### 5.0.0 Commands

Added `/handshaker info`, `/handshaker info <mod>`, `/handshaker ignore add|list|remove <mod> (kick|ban)`
Updated `/handshaker player <player>` to show mods added date (when server first time seen that mod on a client)

- `/handshaker info` - Lists all mods with player count next to them.
- `/handshaker info <mod>` Lists all players seen with that mod.
- `/handshaker ignore add|list|remove <mod>` - Add/removes to ignore list to hide them from appearing for commands which displays all mods. 
- `/handshaker add <mod> <mode> kick|ban` - Added `kick|ban` for `blacklisted` mode

### 4.0.0 commands

In 4.0.0 was fully redesigned config system by removing operation modes, blacklist and whitelist, to make mod handling more personalized. Instead was introduced `<status>` which can be `allowed / required / blacklisted`.

- `/handshaker reload` - Reloads config and blacklist.
- `/handshaker add <mod> <status>` - Adds a mod from your client mods to the config with allowance status.
- `/handshaker remove <mod>` - Removes a mod from the config.
- `/handshaker player <player>` (Paper) - Shows a list of user mods in chat in format `mod (status) [A] [R] [B]` where [A] [R] and [B] is buttons to set mods allowance status.
- `/handshaker player <player> <player mod> <status>`- list all of player mods to could be added them to the config with allowance status.
- `/handshaker change <mod> <status>` - Changes the allowance status of the mod.
- `/handshaker list` - Displays a list of mods in config with their statuses. (Paper server offers additionally to remove mods from config)


### Legacy commands (1.0.0-3.0.0)

- `/handshaker reload` — Reloads config and blacklist.
- `/handshaker add <mod to blacklist>` — Adds a mod to the blacklist.
- `/handshaker remove <mod>` — Removes a mod from the blacklist.
- `/handshaker mode whitelist|blacklist` (3.0.0)
- `/handshaker whitelist_update <player>` (3.0.0) - Updates whitelist on based player client mods
- `/handshaker player <player> <mod to blacklist>` (2.0.0+) — shows list of other user mods to blacklist mods easier.