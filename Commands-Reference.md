# Commands Reference

Claim My Land provides two command trees: `/cml` for regular players and `/cml-ops` for operators (or players on the CML OpsList).

Minecraft's built-in tab-completion guides you through each command's arguments as you type.

> **Tip:** If you have [Chat Plus](https://www.curseforge.com/minecraft/mc-mods/chat-plus) installed, command output that would normally scroll off-screen can be reviewed by scrolling back. See [Compatibility](Compatibility-and-Known-Issues) for required Chat Plus configuration.

---

## Player Commands — `/cml`

These commands are available to all players.

### General

| Command | Description |
|---|---|
| `/cml claimed_by` | Shows detailed claim info for the block you are standing on |
| `/cml claimed_by <x> <y> <z>` | Shows claim info for a specific block position |
| `/cml give <item>` | Gives yourself a CML item (Foundation Stone, Border Stone, Citizen Tool, Zoning Tool) |

### Parcel Management

| Command | Description |
|---|---|
| `/cml parcel list` | Lists all parcels you own |
| `/cml parcel abandon <estate_name>` | Abandons a parcel (removes your ownership) |
| `/cml parcel demolish <estate_name>` | Demolishes a parcel and returns a deed to your inventory |
| `/cml parcel rename <estate_name> <new_name>` | Renames one of your parcels |
| `/cml parcel border_type <estate_name> <type>` | Changes the border display type of a Nation parcel |

### Estate Management

| Command | Description |
|---|---|
| `/cml estate list` | Lists all your estates |
| `/cml estate details <estate_name>` | Shows detailed info for an estate (includes interactive chat buttons) |

### Whitelist Management

All whitelist commands follow the pattern:

```
/cml estate whitelist <whitelist_type> <action> <estate_name> <entry>
```

#### Whitelist Types

| Type | What It Controls | Example Entry |
|---|---|---|
| `player` | Which players can interact inside your parcel | `Steve` |
| `block` | Which blocks can be placed/broken by non-owners | `minecraft:torch` |
| `item` | Which items can be used by non-owners | `minecraft:bone_meal` |
| `block_tag` | Block categories (Forge tags) | `minecraft:planks` |
| `item_tag` | Item categories (Forge tags) | `minecraft:swords` |
| `entity` | Which entities are whitelisted | `minecraft:villager` |
| `entity_tag` | Entity categories (Forge tags) | `minecraft:skeletons` |

#### Whitelist Actions

| Action | Command |
|---|---|
| **Add** | `/cml estate whitelist <type> add <estate_name> <entry>` |
| **Remove** | `/cml estate whitelist <type> remove <estate_name> <entry>` |
| **List** | `/cml estate whitelist <type> list <estate_name>` |

**Examples:**

```
/cml estate whitelist player add MyBase Steve
/cml estate whitelist block add MyBase minecraft:torch
/cml estate whitelist block_tag add MyBase minecraft:planks
/cml estate whitelist item remove MyBase minecraft:bone_meal
/cml estate whitelist player list MyBase
```

---

## Operator Commands — `/cml-ops`

These commands require server operator status **or** being listed in the `opsList` config entry.

### Deed Commands

| Command | Description |
|---|---|
| `/cml-ops deed new <player> <type> <xSize> <yUp> <yDown> <zSize>` | Generates a new deed and gives it to the player |
| `/cml-ops deed new <player> nation <xSize> <yUp> <yDown> <zSize> <estate_name>` | Generates a Nation deed (requires an estate name) |

**Parcel types for `<type>`:** `player`, `nation`

**Size parameters:**
- `xSize` — width in the X direction
- `yUp` — blocks above the placement point
- `yDown` — blocks below the placement point
- `zSize` — width in the Z direction

**Example:**

```
/cml-ops deed new Steve player 16 5 5 16
```

This gives Steve a Player deed for a 16×10×16 parcel (5 blocks up + 5 blocks down = 10 height).

### Parcel Commands

| Command | Description |
|---|---|
| `/cml-ops parcel list` | Lists all parcels on the server |
| `/cml-ops parcel list <player>` | Lists all parcels owned by a specific player |
| `/cml-ops parcel abandon <player> <estate_name>` | Abandons a player's parcel |
| `/cml-ops parcel demolish <player> <estate_name>` | Demolishes a player's parcel and returns a deed |
| `/cml-ops parcel rename <player> <estate_name> <new_name>` | Renames a player's parcel |
| `/cml-ops parcel remove <player> <estate_name>` | Removes a parcel from the registry (no deed returned) |
| `/cml-ops parcel border_type <player> <estate_name> <type>` | Changes a Nation parcel's border type |
| `/cml-ops parcel clear` | **Removes ALL parcels from the registry** — use with extreme caution |
| `/cml-ops parcel backup` | Writes the current parcel registry to a JSON backup file |

### Estate Commands

| Command | Description |
|---|---|
| `/cml-ops estate list` | Lists all estates on the server |
| `/cml-ops estate list <player>` | Lists all estates owned by a specific player |
| `/cml-ops estate details <player> <estate_name>` | Shows detailed estate info |
| `/cml-ops estate rename <player> <estate_name> <new_name>` | Renames a player's estate |
| `/cml-ops estate access_type <player> <estate_name> <type>` | Changes the access type of an estate |

### Whitelist Commands (Ops)

Ops whitelist commands follow the same pattern as player commands but include a `<player>` argument:

```
/cml-ops estate whitelist <type> add <player> <estate_name> <entry>
/cml-ops estate whitelist <type> remove <player> <estate_name> <entry>
/cml-ops estate whitelist <type> list <player> <estate_name>
```

---

## Interactive Chat Buttons

When you view estate details (via `/cml estate details` or `/cml parcel list`), the chat output includes clickable icon buttons for common actions:

- **Rename** — opens a rename prompt
- **Demolish** — demolishes the parcel (with confirmation)
- **Whitelist** — quick access to whitelist management

These buttons require a compatible chat mod. If using Chat Plus, see [Compatibility](Compatibility-and-Known-Issues) for the required configuration.
