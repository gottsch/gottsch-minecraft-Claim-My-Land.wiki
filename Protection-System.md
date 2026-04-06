# Protection System

Claim My Land protects claimed parcels from unauthorized interaction. This page explains what is protected, how whitelists work, and how to configure access for your parcels.

---

## What Is Protected

When a parcel is claimed, the following actions are **blocked for non-owners** inside the parcel by default:

| Category | Protected Actions |
|---|---|
| **Block placement** | Non-owners cannot place blocks inside the parcel |
| **Block breaking** | Non-owners cannot break blocks inside the parcel |
| **Item usage** | Non-owners cannot use items (e.g., flint and steel, bone meal) inside the parcel |
| **Block interaction** | Non-owners cannot interact with certain blocks (chests, doors, etc.) |
| **Entity spawning** | Hostile mob spawning is controlled — non-whitelisted entities are prevented from spawning |
| **Farmland trampling** | Players and mobs cannot trample farmland inside the parcel |
| **Chorus fruit teleport** | Players cannot use chorus fruit to teleport into a foreign parcel |
| **Fire spread** | Fire spread is blocked inside protected parcels by default |
| **Living entity block destruction** | Mobs like Endermen and Withers cannot destroy blocks inside the parcel |

**The parcel owner** and any players on the estate's **player whitelist** (friends list) have full access — they can place, break, and interact as normal.

**Server operators** (and players on the CML OpsList) can interact with any parcel regardless of ownership.

---

## Whitelists

Whitelists are managed at the **estate** level — not the individual parcel level. All parcels belonging to an estate share the same whitelist settings. This means if you add a friend to your estate's player whitelist, they have access to every parcel in that estate.

### Whitelist Types

CML provides seven whitelist types:

| Type | Purpose | Example |
|---|---|---|
| **Player** | Trusted players who can interact freely | `Steve`, `Alex` |
| **Block** | Specific blocks that anyone can place/break | `minecraft:torch`, `minecraft:crafting_table` |
| **Item** | Specific items that anyone can use | `minecraft:bone_meal`, `minecraft:bucket` |
| **Block Tag** | Categories of blocks (Forge tags) | `minecraft:planks`, `minecraft:buttons` |
| **Item Tag** | Categories of items (Forge tags) | `minecraft:swords`, `minecraft:tools` |
| **Entity** | Specific entity types allowed to spawn | `minecraft:villager`, `minecraft:cat` |
| **Entity Tag** | Categories of entities (Forge tags) | `minecraft:skeletons` |

### How Whitelists Interact

- **Player whitelist** grants full access — a whitelisted player can do everything the owner can do inside the parcel.
- **Block and item whitelists** grant targeted exceptions — non-owners can use only the specific blocks/items listed, nothing else.
- **Tag whitelists** apply to entire categories — adding `minecraft:planks` to the block tag whitelist allows all plank variants (oak, birch, spruce, etc.).
- **Entity whitelists** control mob spawning — only whitelisted entity types can spawn naturally inside the parcel.

### Managing Whitelists

Use the `/cml estate whitelist` commands to add, remove, and list entries. See [Commands Reference](Commands-Reference) for the full command syntax.

**Quick examples:**

```
/cml estate whitelist player add MyBase Steve
/cml estate whitelist block add MyBase minecraft:torch
/cml estate whitelist block_tag add MyBase minecraft:planks
/cml estate whitelist entity add MyBase minecraft:villager
```

### Whitelist Inheritance

**Zone parcels inherit their parent Nation's whitelists.** If a Nation estate has `minecraft:torch` on its block whitelist, all Zones within that Nation also allow torch placement. The Zone owner can add additional whitelist entries on top of the inherited ones, but cannot remove inherited entries.

---

## Protection Events

CML hooks into Forge events to enforce protection. The following events are monitored:

| Event | Protection |
|---|---|
| `BlockEvent.BreakEvent` | Block breaking |
| `BlockEvent.EntityPlaceEvent` | Block placement |
| `PlayerInteractEvent.RightClickBlock` | Block interaction and item use |
| `PlayerInteractEvent.RightClickItem` | Item use |
| `BlockEvent.FarmlandTrampleEvent` | Farmland trampling |
| `EntityTeleportEvent.ChorusFruit` | Chorus fruit teleportation |
| `MobSpawnEvent.FinalizeSpawn` | Natural mob spawning |
| `LivingDestroyBlockEvent` | Mob block destruction (Endermen, Withers) |

Each protection event can be individually toggled in the server configuration. See [Configuration](Configuration) for details.

---

## Edge Cases

- **Neutral mobs** (cows, pigs, chickens, etc.) **can** spawn inside parcels by default. Only hostile mobs are blocked unless the entity whitelist is configured to allow specific hostile types.
- **Parcels are dimension-scoped** — a parcel claimed in the Overworld does not protect the same coordinates in the Nether or End.
- **Abandoned parcels** (owner removed via `/cml parcel abandon`) lose their protection — anyone can interact with the land until a new claim is made.
