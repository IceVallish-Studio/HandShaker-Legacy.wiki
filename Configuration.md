## 5.0.0

`Integrity`:

- `Signed` - Accepts only-signed handshaker copies, preventing using modified handshaker mod.

- `Dev` - Accepts non-signed copy's, Only for personal use or self signed copies (Could be potentially dangerous)

`Behavior`:

- `Strict` - Kick clients with blacklisted mods + Kick non Hand-shaker mod clients.
- `Vanilla` - Kick clients with blacklisted mods but ignoring non Hand-shaker mod clients (Could be dangerous if clients spoofs clients)

`allow_bedrock_players`: (5.2.0+)

- `true` - Allows GeyserMC/Floodgate players to join
- `false` - (Default)

`Default Mode`:

- `allowed` - Unlisted mods are permitted (permissive)
- `blacklisted` - Unlisted mods will cause kick (restrictive)


Per-mod configuration

```"Mods": {
    "mod_example": {
      "mode": "BLACKLISTED",
      "action": "Ban"
```
`mode`:
- `required` - Mod must be present to join the server
- `allowed` - Mod is permitted but not required
- `blacklisted` - Mod will cause kick if detected

`action`:
- `kick`
- `ban`



Example of default `hand-shaker.json` for servers:

```yaml
{
  "config": "v3",
  "Integrity": "Signed",
  "Behavior": "Strict",
  "allow_bedrock_players": false,
  "Invalid signature kick message": "Invalid client signature. Please use the official client.",
  "Kick Message": "You are using a blacklisted mod: {mod}. Please remove it to join this server.",
  "Missing mod message": "To connect to this server please download \u0027Hand-shaker\u0027 mod.",
  "Missing required mod message": "You are missing required mods: {mod}. Please install them to join this server.",
  "Default Mode": "allowed",
  "Ignored Mods": [
    "fabric-api"
  ],
  "Mods": {
    "hand-shaker": {
      "mode": "REQUIRED",
      "action": "kick"
    },
    "xraymod": {
      "mode": "BLACKLISTED",
      "action": "kick"
    },
    "testmod": {
      "mode": "BLACKLISTED",
      "action": "kick"
    },
    "forge": {
      "mode": "BLACKLISTED",
      "action": "kick"
    }
  }
}
```

## Configs (4.X)

Example of default `config.yml` for Paper server:
```yaml

config: v2 #DO NOT CHANGE!!!

Kick Message: "You are using a blacklisted mod: {mod}. Please remove it to join this server."
Missing required mod message: "You are missing required mods: {mod}. Please install them to join this server."
Missing mod message: "To connect to this server please download 'Hand-shaker' mod."
Invalid signature kick message: "Invalid client signature. Please use the official client."

Behavior: Strict

#"Strict" - Kick clients with blacklisted mods + Kick non Hand-shaker mod clients
#"Vanilla" - Kick clients with blacklisted mods but ignoring non Hand-shaker mod clients (Could be dangerous if clients spoofs clients)

Integrity: Signed

#"Signed" - Accepts only-signed handshaker copies, preventing using modified handshaker mod
#"Dev" - Accepts non-signed copys, Only for personal use or self signed copies (Could be potentially dangerous)

#Per-mod configuration system:
#"required" - Mod must be present to join the server
#"allowed" - Mod is permitted but not required
#"blacklisted" - Mod will cause kick if detected
#Mods not in the list will be treated based on Default Mode setting

Default Mode: allowed

#"allowed" - Unlisted mods are permitted (permissive)
#"blacklisted" - Unlisted mods will cause kick (restrictive)

Mods:
  hand-shaker: required
  xraymod: blacklisted
  testmod: blacklisted
  forge: blacklisted
```
Example of default `hand-shaker.json` for Fabric server:
```yaml
{
  "config": "v2",
  "integrity": "SIGNED",
  "behavior": "STRICT",
  "invalid_signature_kick_message": "Invalid client signature. Please use the official client.",
  "kick_message": "You are using a blacklisted mod: {mod}. Please remove it to join this server.",
  "missing_mod_message": "To connect to this server please download 'Hand-shaker' mod.",
  "missing_whitelist_mod_message": "You are missing required mods: {mod}. Please install them to join this server.",
  "default_mode": "ALLOWED",
  "mods": {
    "hand-shaker": "REQUIRED",
    "xraymod": "BLACKLISTED",
    "testmod": "BLACKLISTED",
    "forge": "BLACKLISTED"
  }
}
```

## Legacy Configs

### 3.0.0

Example of default `config.yml` for Paper server:
```yaml
Behavior: Strict

#"Strict" - Kick clients with blacklisted mods + Kick non Hand-shaker mod clients
#"Vanilla" - Kick clients with blacklisted mods but ignoring non Hand-shaker mod clients (Could be dangerous if clients spoofs clients)

Integrity: Signed

#"Signed" - Accepts only-signed handshaker copies, preventing using modified handshaker mod
#"Dev" - Accepts non-signed copy's, Only for personal use or self signed copies (Could be potentially dangerous)

Operation Mode: blacklist

#"blacklist" - Blocks join requests with blacklisted mods
#"whitelist" - Accepts ONLY allowed mods, any non-whitelisted mod will cause kick. Set only after running /handshake whitelist_update to whitelist all mods from current client instance, otherwise you newer could join unless manually setting Operation Mode: blacklist

Kick Message: "You are using a blacklisted mod: {mod}. Please remove it to join this server."

Missing mod message: "To connect to this server please download 'Hand-shaker' mod."

whitelisted Mods:
- handshaker
Blacklisted Mods:
- xraymod
- testmod
- forge
```
Example of default `hand-shaker.json` for Fabric server:
```json
{ "integrity": "SIGNED",
  "operation_mode: "BLACKLIST",
  "behavior": "STRICT",
  "kick_message": "You are using a blacklisted mod: {mod}. Please remove it to join this server.",
  "missing_mod_message": "To connect to this server please download \u0027Hand-shaker\u0027 mod.",
  "blacklisted_mods": [],
  "whitelisted_mods": []
}
```

- `{mod}` in `Kick Message` will be replaced with the actual mod(s) found.

### 2.0.0

Example of default `config.yml` for Paper server:
```yaml
Behavior: Strict

#"Strict" - Kick clients with blacklisted mods + Kick non Hand-shaker mod clients
#"Vanilla" - Kick clients with blacklisted mods but ignoring non Hand-shaker mod clients (Could be dangerous if clients spoofs clients)

Kick Message: "You are using a blacklisted mod: {mod}. Please remove it to join this server."

Missing mod message: "To connect to this server please download 'Hand-shaker' mod."

Blacklisted Mods:
- xraymod
- testmod
- forge
```
Example of default `hand-shaker.json` for Fabric server:
```json
{ "behavior": "STRICT",
  "kick_message": "You are using a blacklisted mod: {mod}. Please remove it to join this server.",
  "missing_mod_message": "To connect to this server please download \u0027Hand-shaker\u0027 mod.",
  "blacklisted_mods": []
}
```

### 1.0.0

Example of default `config.yml` for Paper server:
```yaml
kick mode: Fabric

#"All" - Kick clients with blacklisted mods + Kick non Hand-shaker mod clients
#"Fabric" - Kick clients with blacklisted mods but ignoring non Hand-shaker mod clients (Could be dangerous if clients spoofs clients)

Kick Message: "You are using a blacklisted mod: {mod}. Please remove it to join this server."

Missing mod message: "To connect to this server please download 'Hand-shaker' mod."

Blacklisted Mods:
- xraymod
- testmod
- forge
```
Example of default `hand-shaker.json` for Fabric server:
```json
{ "kick mode": "Fabric",
  "kick_message": "You are using a blacklisted mod: {mod}. Please remove it to join this server.",
  "missing_mod_message": "To connect to this server please download \u0027Hand-shaker\u0027 mod.",
  "blacklisted_mods": []
}
```