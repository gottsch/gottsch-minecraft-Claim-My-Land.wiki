# Nation / Zone / Citizen

Claim My Land uses a tiered parcel hierarchy that lets server communities organize territory beyond simple personal claims. This page explains how the hierarchy works and how each tier relates to the others.

---

## Overview

There are four parcel types in CML, arranged in a hierarchy:

```
Nation (blue)
├── Zone (yellow)       — subdivisions managed by the Nation owner
├── Citizen (purple)    — individual plots assigned to other players
└── (unzoned space)     — still owned by the Nation, still protected
```

**Player** parcels (green) exist outside this hierarchy entirely — they are standalone personal claims with no parent/child relationship to Nations.

---

## Nation

A Nation is a large territory claim, typically issued by a server operator. Nations span the full world height (bedrock to build limit) regardless of the deed's Y values.

**Key properties:**

- **Border color:** Blue
- **Full world height:** Nations always extend from `minBuildHeight` (-64) to `maxBuildHeight` (319)
- **Contains Zones and Citizens:** The Nation owner can subdivide their territory using Zoning Tools and Citizen Tools
- **Protection:** All blocks within the Nation are protected. The Nation owner controls access via the estate whitelist.
- **Buffer zone:** Nations have a configurable buffer zone that prevents other parcels (except same-owner siblings) from being placed too close

**Creating a Nation:**

Nations are created with a Nation Deed, typically issued by an operator:

```
/cml-ops deed new <player> nation <xSize> <yUp> <yDown> <zSize> <estate_name>
```

The player then uses the deed like any other — right-click to place Foundation Stone, right-click again to commit.

---

## Zone

A Zone is a subdivision within a Nation, created by the Nation owner using a **Zoning Tool**.

**Key properties:**

- **Border color:** Yellow
- **Must be entirely inside a Nation** — the Zone cannot extend beyond the Nation's borders
- **Inherits the Nation's whitelists** — Zone parcels inherit their parent Nation's whitelist values
- **Separate estate** — Zones have their own estate, so the Nation owner can add additional whitelist entries specific to that Zone
- **Owned by the Nation owner** — Zones cannot be transferred to other players

**Creating a Zone:**

1. The Nation owner holds a Zoning Tool
2. Right-clicks the first corner block inside their Nation
3. Right-clicks the opposite corner block
4. Right-clicks either Placement Block to confirm

---

## Citizen

A Citizen parcel is an individual plot within a Nation, assigned to another player by the Nation owner using a **Citizen Tool**.

**Key properties:**

- **Border color:** Purple
- **Must be entirely inside a Nation** — Citizens cannot extend beyond the Nation's borders
- **Owned by the assigned player** — the Citizen holder manages their own estate whitelist
- **Social contract model** — Citizen ownership exists at the pleasure of the Nation owner. If the Nation is demolished, all Citizen parcels within it are also destroyed. Citizens accept this risk by claiming within a Nation.
- **No conversion on demolish** — if a Nation is demolished, Citizen parcels are removed, not converted to Player parcels. This prevents an exploit where a Nation owner could issue unlimited Citizens and then demolish to give everyone free Player parcels.

**Creating a Citizen parcel:**

1. The Nation owner holds a Citizen Tool
2. Right-clicks the first corner block inside their Nation
3. Right-clicks the opposite corner block
4. Right-clicks either Placement Block to confirm
5. The resulting Citizen parcel can then be assigned to a player via the transfer command

---

## Player

Player parcels are standalone personal claims that exist outside the Nation hierarchy.

**Key properties:**

- **Border color:** Green
- **No parent/child relationship** — Player parcels cannot contain or be contained by Nations (by design)
- **Cannot be placed in a Nation's buffer zone** — even if the Player parcel is owned by the same player who owns the Nation, because Player parcels have no hierarchical relationship with Nations
- **Most common parcel type** — this is what most players will use for their personal builds

---

## Hierarchy Rules

These rules govern how parcel types interact:

| Rule | Description |
|---|---|
| **Zones must be inside a Nation** | A Zone cannot exist outside a Nation's borders |
| **Citizens must be inside a Nation** | A Citizen parcel cannot exist outside a Nation's borders |
| **Player parcels are standalone** | Player parcels cannot be inside a Nation and cannot contain other parcels |
| **Same-owner siblings don't conflict** | Two parcels of the same type owned by the same player can be placed adjacent to each other without buffer violations |
| **Buffer zones are bidirectional** | Both the existing parcel's buffer and the proposed parcel's buffer are checked for overlap |
| **Nation demolish cascades** | Demolishing a Nation destroys all Zones and Citizens within it |

---

## Type Compatibility Summary

| Parent → | Can Contain |
|---|---|
| **Nation** | Zone, Citizen |
| **Zone** | (nothing — leaf node) |
| **Citizen** | (nothing — leaf node) |
| **Player** | (nothing — standalone) |

| Child → | Allowed Inside |
|---|---|
| **Zone** | Nation only |
| **Citizen** | Nation only |
| **Player** | Nothing (wilderness only) |
| **Nation** | Nothing (wilderness only) |
