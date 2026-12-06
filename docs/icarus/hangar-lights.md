---
layout: default
title: Hangar Lighting
parent: Icarus Base
nav_order: 4
---

# Hangar lighting

{: .warning }
In development. Available only in the NeoForge 1.21.1 development builds.

The **Hanging Linear Hangar Light** and **Hangar Wall Floodlight** are always on and give the maximum block light, 15. They are in the Destiny Technology creative tab and the vanilla Functional Blocks tab.

| Hanging Linear Hangar Light | Hangar Wall Floodlight |
|:-:|:-:|
| <img src="{{ '/assets/images/icarus/hangar_high_bay.png' | relative_url }}" alt="Hanging Linear Hangar Light item model" width="128" height="128"> | <img src="{{ '/assets/images/icarus/hangar_wall_floodlight.png' | relative_url }}" alt="Hangar Wall Floodlight item model" width="128" height="128"> |

The hanging-light item preview shows the fixture; the installed assembly includes the ceiling mount and poles.

## Hanging Linear Hangar Light

Place it against the underside of a solid ceiling. One item installs a ceiling mount, five pole sections and a lamp seven blocks below the ceiling, plus two invisible, non-colliding light sources below the lamp.

- The eight spaces below the mount must be empty, and the visible parts must be clear of entities.
- It never overwrites blocks or fluids.
- Breaking the fixture or removing its ceiling support removes the whole assembly.

## Hangar Wall Floodlight

Place it against a solid vertical wall. Wall lights fill floor and side shadows around parked aircraft.

## Tips

Use rows of hanging fixtures plus wall floodlights around aircraft parking and work areas. Minecraft light drops by one per block and does not add up, so more fixtures improve coverage but don't make any spot brighter than its nearest light.

## Recipes

`N` = iron nugget, `_` = empty.

| Item | Recipe |
|:--|:--|
| Hanging Linear Hangar Light (×2) | `_ N _` / `N iron-ingot N` / glowstone dust ×3 |
| Hangar Wall Floodlight (×2) | `N N N` / `N glowstone-dust N` / `_ N _` |
