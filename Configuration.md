# Configuration

Claim My Land uses Forge's configuration system. Config files are generated on first launch in:

```
<instance>/config/claimmyland-server.toml
<instance>/config/claimmyland-client.toml
```

Server config is also stored per-world in `<world>/serverconfig/claimmyland-server.toml`.

---

## Server Configuration

### General

| Option | Type | Default | Description |
|---|---|---|---|
| `opsPermissionLevel` | int | `4` | Minimum server permission level required for `/cml-ops` commands |
| `opsList` | string list | `[]` | Player UUIDs granted CML ops-level permission without server op status |

### Protection

| Option | Type | Default | Description |
|---|---|---|---|
| `enableFarmlandTrampleEvent` | boolean | `true` | Prevent farmland trampling inside protected parcels |
| `enableChorusFruitTeleport` | boolean | `true` | Prevent chorus fruit teleportation into foreign parcels |

### Celebration

| Option | Type | Default | Description |
|---|---|---|---|
| `fireworksEnabled` | boolean | `true` | Launch celebratory fireworks when a parcel is claimed |

### Foundation Stone

| Option | Type | Default | Description |
|---|---|---|---|
| `foundationStoneCentered` | boolean | `true` | Place Foundation Stone at XZ centre of parcel (false = min corner) |

### Deeds as Loot

| Option | Type | Default | Description |
|---|---|---|---|
| `enableDeedLoot` | boolean | `true` | Enable deeds appearing in vanilla and Treasure2 loot tables |

### Backup

| Option | Type | Default | Description |
|---|---|---|---|
| _TODO_ | — | — | Backup interval, retention count, file path — fill from `Config.SERVER.backup` |

### Parcel Limits

| Option | Type | Default | Description |
|---|---|---|---|
| _TODO_ | — | — | Buffer size, min parcel size, max parcels per player — fill from `Config.SERVER.parcel` |

---

## Client Configuration

| Option | Type | Default | Description |
|---|---|---|---|
| _TODO_ | — | — | Border rendering, overlay visibility — fill from `Config.CLIENT` |

---

> **Note:** This page is a work in progress. Config options marked _TODO_ will be filled in from the actual `Config.java` class. If you need a specific config option documented, please open an issue on GitHub.
