# Getting Started

This page walks you through installing Claim My Land, obtaining your first deed, and claiming your first parcel of land.

---

## Installation

1. Install [Minecraft Forge](https://files.minecraftforge.net/) for Minecraft 1.20.1 (47.2.0 or later).
2. Download and install [GottschCore](https://www.curseforge.com/minecraft/mc-mods/gottschcore) — this is a required dependency.
3. Download [Claim My Land](https://www.curseforge.com/minecraft/mc-mods/claim-my-land) and place the `.jar` file in your `mods/` folder.
4. (Optional) Install [JourneyMap](https://www.curseforge.com/minecraft/mc-mods/journeymap) for parcel overlays on your map.
5. (Optional) Install [Chat Plus](https://www.curseforge.com/minecraft/mc-mods/chat-plus) for scrollable chat output — **see [Compatibility](Compatibility-and-Known-Issues) for a required config change**.
6. Launch the game. CML will generate its config files on first run.

---

## Obtaining Deeds

Deeds are the items you use to claim land. There are several ways to get them:

### From Loot Chests

As of v2.5, deeds appear naturally in vanilla dungeon loot chests. Four tiers of deed are available (common, uncommon, rare, epic), each with different parcel sizes. If you have [Treasure2](https://www.curseforge.com/minecraft/mc-mods/treasure2) installed, deeds also appear in Treasure2 chests from uncommon through mythical tiers.

Loot deeds can be toggled off by a server admin via the `enableDeedLoot` config flag.

### From a Server Operator

An operator can issue deeds directly using the `/cml-ops` command:

```
/cml-ops deed new <player> <type> <xSize> <yUp> <yDown> <zSize>
```

For example, to give a player named Steve a 16×10×16 Player deed:

```
/cml-ops deed new Steve player 16 5 5 16
```

The `yUp` and `yDown` values define how many blocks above and below the placement point the parcel extends.

### From the Give Command

Players can give themselves CML items (in creative mode or with cheats enabled):

```
/cml give <item>
```

This gives you Foundation Stones, Border Stones, and Placement Tools — but not deeds. Deeds must come from loot or from an operator.

---

## Claiming Your First Parcel

### Step 1 — Place the Deed

With a deed in hand, right-click on the ground in an unclaimed area. This places a **Foundation Stone** at the centre of where your parcel will be. The parcel's border wireframe and buffer zone will appear around the Foundation Stone so you can preview the claim area.

- **Green wireframe** = your parcel border (Player type)
- **White wireframe** = buffer zone (minimum distance from other parcels)
- **Red wireframe** = conflict — your parcel overlaps another parcel or its buffer

### Step 2 — Check for Conflicts

Look at the border colors. If everything is green and white, you're clear to claim. If any borders are red, you'll need to pick up the Foundation Stone and try a different location.

To cancel the preview, simply break the Foundation Stone — your deed will be returned to your inventory.

### Step 3 — Commit the Claim

Right-click the Foundation Stone with the same deed to confirm the claim. The Foundation Stone is consumed, **Border Stones** appear at the corners of your parcel, and fireworks celebrate your new claim. The deed is consumed in the process.

Your parcel is now protected. Other players cannot break blocks, place blocks, or use items inside your parcel unless you add them to your whitelist.

---

## After Claiming

Once you have a parcel, you can:

- **View your parcels** — `/cml parcel list`
- **Rename a parcel** — `/cml parcel rename <estate_name> <new_name>`
- **Add friends** — `/cml estate whitelist player add <estate_name> <player_name>`
- **Demolish a parcel** — `/cml parcel demolish <estate_name>` (returns a deed to your inventory)
- **View estate details** — click the details icon in chat output, or use `/cml estate details <estate_name>`

For the full command reference, see [Commands Reference](Commands-Reference).

---

## Parcel Types

CML has four parcel types, each with a different purpose and border color:

| Type | Border Color | Purpose |
|---|---|---|
| **Player** | Green | Personal land claim — the most common type |
| **Nation** | Blue | Large territory that can contain Zones and Citizens |
| **Zone** | Yellow | Subdivision within a Nation (placed by the Nation owner using a Zoning Tool) |
| **Citizen** | Purple | Individual plot within a Nation (placed by the Nation owner using a Citizen Tool) |

For a full explanation of the hierarchy, see [Nation / Zone / Citizen](Nation-Zone-Citizen).

---

## Next Steps

- Learn about [Items & Blocks](Items-and-Blocks) — all the items and blocks in CML
- Understand the [Protection System](Protection-System) — what is protected and how to manage whitelists
- Set up [JourneyMap Integration](JourneyMap-Integration) — see your parcels on the map
