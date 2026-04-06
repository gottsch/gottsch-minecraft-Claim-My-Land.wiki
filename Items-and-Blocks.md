# Items & Blocks

This page covers every item and block in Claim My Land — what it does, how to get it, and how to use it.

---

## Deeds

Deeds are the core claiming items. Each deed defines a parcel type and size. Using a deed on the ground places a Foundation Stone preview; using it again on the Foundation Stone commits the claim and consumes the deed.

| Deed | Parcel Type | How to Obtain |
|---|---|---|
| **Player Deed** | Player (green border) | Loot chests, `/cml-ops deed new` |
| **Nation Deed** | Nation (blue border) | `/cml-ops deed new` |
| **Zone Deed** | Zone (yellow border) | Created internally when a Nation owner uses a Zoning Tool |
| **Citizen Deed** | Citizen (purple border) | Created internally when a Nation owner uses a Citizen Tool |

**Size encoding:** Every deed stores its parcel dimensions as NBT data — `xSize`, `yUp`, `yDown`, and `zSize`. Operators set these values when issuing deeds. Loot deeds come with pre-set sizes based on their tier (common, uncommon, rare, epic).

**Stacking:** Deeds do not stack. Each deed is a unique item with its own size data.

---

## Foundation Stone

The Foundation Stone is the preview block placed when you first use a deed on the ground.

- Placed automatically at the XZ centre of the planned parcel.
- Displays the parcel border wireframe and buffer zone so you can preview the claim before committing.
- Breaking the Foundation Stone cancels the preview and returns the deed.
- Right-clicking the Foundation Stone with the matching deed commits the claim.
- The Foundation Stone is consumed when the claim is committed — it does not persist in the world after claiming.

**Obtaining:** `/cml give foundation_stone` — though you rarely need one directly, since deeds place them automatically.

---

## Border Stone

Border Stones are decorative/informational blocks placed at the corners of a claimed parcel after the claim is committed.

- They mark the physical boundaries of the parcel in-world.
- They can also be placed manually to preview borders without committing a claim — useful for planning.
- Breaking a Border Stone does **not** remove the parcel — it only removes the visual marker.

**Obtaining:** `/cml give border_stone`

---

## Placement Tools

Placement Tools are special items used by **Nation owners** to subdivide their Nation into Zones and Citizen plots.

### Zoning Tool

Used by the Nation owner to define a **Zone** within their Nation.

1. Right-click the first corner block inside the Nation to place a **Zone Placement Block**.
2. Right-click the opposite corner block to place the second Zone Placement Block.
3. Right-click either Placement Block to confirm and create the Zone.

The Zone's vertical extent is inherited from the Nation (full world height for Nations).

### Citizen Tool

Used by the Nation owner to assign a **Citizen** plot within their Nation. Works identically to the Zoning Tool:

1. Right-click the first corner inside the Nation to place a **Citizen Placement Block**.
2. Right-click the opposite corner to place the second Citizen Placement Block.
3. Right-click either Placement Block to confirm and create the Citizen parcel.

**Obtaining:** `/cml give citizen_tool` or `/cml give zoning_tool`

> **Note:** Placement Tools are only available to Nation owners. They cannot be used outside of a Nation the player owns.

---

## Placement Blocks

Zone Placement Blocks and Citizen Placement Blocks are temporary blocks placed by their respective tools during the two-click subdivision workflow. They display a preview wireframe of the planned Zone or Citizen parcel. Breaking either placement block cancels the operation.

These blocks are not obtainable as items — they exist only during the placement workflow.

---

## Item Summary

| Item | Purpose | Obtainable Via |
|---|---|---|
| Player Deed | Claim a Player parcel | Loot, `/cml-ops deed new` |
| Nation Deed | Claim a Nation parcel | `/cml-ops deed new` |
| Foundation Stone | Preview block for deed placement | `/cml give`, auto-placed by deeds |
| Border Stone | Corner marker for claimed parcels | `/cml give`, auto-placed on claim |
| Zoning Tool | Define Zones within a Nation | `/cml give` |
| Citizen Tool | Define Citizen plots within a Nation | `/cml give` |

<!-- TODO: Add screenshot of all items laid out together (Screenshot #1 from revamp plan) -->
<!-- ![Items Showcase](images/items_showcase.png) -->
