# Compatibility & Known Issues

---

## ⚠️ Chat Plus — Required Configuration

If you use [Chat Plus](https://www.curseforge.com/minecraft/mc-mods/chat-plus), you **must** change the following setting:

```json
"movableChatEnabled": false
```

**Why:** Chat Plus's movable chat mode intercepts mouse click events before Claim My Land can process them. This prevents CML's interactive chat icon buttons (rename, demolish, whitelist management, etc.) from working.

**Where to change it:** The Chat Plus config file is located at:

```
<instance>/config/chatplus.json
```

Open the file in a text editor, find `"movableChatEnabled"`, and set it to `false`. Chat Plus's other features (scrollable chat, search, etc.) work normally with this setting disabled.

---

## Compatible Mods

| Mod | Status | Notes |
|---|---|---|
| **JourneyMap** | Fully supported | Parcel polygon overlays on map. See [JourneyMap Integration](JourneyMap-Integration). |
| **Chat Plus** | Compatible with config change | See warning above — `movableChatEnabled` must be `false`. |
| **Treasure2** | Fully supported | CML deeds appear in Treasure2 loot chests (uncommon through mythical tiers). |
| **Macaw's Furniture** | Tag support included | CML includes Forge tag definitions for Macaw's Furniture blocks. |
| **GottschCore** | Required dependency | Must be installed. Version 2.6.0 or later required for CML v2.5. |

---

## Known Issues

### Parcels and Dimensions

Parcels are dimension-scoped. A parcel claimed in the Overworld protects only the Overworld coordinates — the same coordinates in the Nether or End are not protected. This is by design, not a bug.

### Foundation Stone Preview and Foreign Parcels

When placing a Foundation Stone for a preview, the owner can break their own Foundation Stone even if it lands inside another player's parcel. This is intentional — the Foundation Stone is a preview block, not a permanent claim, and the placing player must be able to cancel their preview.

### Nation Demolish Cascades

Demolishing a Nation **destroys all Zones and Citizens within it**. Citizen holders are not warned before this happens (notification on demolish is a backlog item). If you are a Citizen within someone else's Nation, be aware that your Citizen parcel exists at the Nation owner's pleasure.

### Parcel Registry and Server Restarts

CML saves parcel data to NBT on the Overworld's `DimensionDataStorage`, regardless of which dimension the parcel is in. This is because `ParcelRegistry` is a global singleton. The data persists correctly across server restarts and dimension changes.

### Rolling Backup Timing

The rolling JSON backup system writes to disk at configurable intervals. If the server crashes between backup intervals, parcels claimed since the last backup may not be in the backup file. The primary NBT save (which writes on every world save) is the authoritative data — the rolling JSON backup is a secondary safety net.

---

## Reporting Bugs

If you encounter a bug, please report it on the [GitHub Issues](https://github.com/gottsch/gottsch-minecraft-Claim-My-Land/issues) page. Include:

1. Minecraft version and Forge version
2. CML version and GottschCore version
3. Steps to reproduce the issue
4. Server log (`logs/latest.log`) if applicable
5. Whether JourneyMap and/or Chat Plus are installed
