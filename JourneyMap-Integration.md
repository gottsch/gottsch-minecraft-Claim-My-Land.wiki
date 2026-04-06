# JourneyMap Integration

Claim My Land integrates with [JourneyMap](https://www.curseforge.com/minecraft/mc-mods/journeymap) to display parcel boundaries as polygon overlays on both the full-screen map and the minimap.

---

## Requirements

- **JourneyMap** 5.10 or later for Minecraft 1.20.1
- CML detects JourneyMap automatically — no additional configuration is needed

JourneyMap is an **optional** dependency. CML works fully without it — you just won't see parcel overlays on the map.

---

## How It Works

When JourneyMap is loaded, CML registers an overlay plugin that draws colored polygons for every parcel synced to your client. The overlays update automatically as parcels are claimed, demolished, or modified.

### Overlay Colors

Each parcel type has a distinct overlay color matching its in-world border color:

| Parcel Type | Overlay Color |
|---|---|
| **Player** | Green |
| **Nation** | Blue |
| **Zone** | Yellow |
| **Citizen** | Purple |
| **Conflict (preview)** | Orange |

When placing a Foundation Stone, conflicting parcels are highlighted in **orange** on the JourneyMap overlay so you can see at a glance which existing parcels your proposed claim conflicts with.

### Overlay Labels

Each overlay displays the parcel name (or estate name) as a label on the map. This makes it easy to identify which parcel is which, especially when viewing a large area with many claims.

---

## Overlay Behavior

- **Additive blending** — CML uses near-zero alpha fills for outer layers so that overlays don't obscure the underlying map. Inner layers (smaller parcels like Zones and Citizens) render on top of outer layers (Nations).
- **Dimension-aware** — overlays only appear for parcels in the currently viewed dimension. Switching to the Nether view hides Overworld parcel overlays.
- **Relog handling** — overlays are rebuilt on login. The client parcel registry is cleared and repopulated from the server, and JourneyMap overlays are regenerated to match.

---

## Troubleshooting

**Overlays not appearing after relog:**
This is typically caused by a timing issue where the overlay data arrives before the client registry is populated. CML includes a 1-tick delay on parcel sync to avoid this. If overlays still don't appear, try opening and closing the full-screen map, or reconnecting to the server.

**Phantom overlays (overlays for demolished parcels):**
If you see overlays for parcels that no longer exist, this is a cache issue. CML clears JourneyMap's overlay cache during the sync-all-parcels process on login. If phantom overlays persist, disconnecting and reconnecting should resolve it.

**Overlays showing wrong color:**
Conflict overlays (orange) should only appear during Foundation Stone placement previews. If parcels appear orange during normal gameplay, this may indicate a conflict state that wasn't cleared. Report this as a bug.

<!-- TODO: Add screenshot of JourneyMap full-screen with parcel overlays (Screenshot #3 from revamp plan) -->
<!-- ![JourneyMap Overlay](images/journeymap_overlay.png) -->
