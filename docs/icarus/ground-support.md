---
layout: default
title: Ground Support
parent: Icarus Base
nav_order: 3
---

# Ground support equipment

{: .warning }
In development. Available only in the NeoForge 1.21.1 development builds.

Air Force ground equipment moves F-302s around the hangar and re-arms them. Place each vehicle by using its item on the top of a block. Middle-clicking (pick block) a vehicle in creative keeps its stored ammunition.

The vehicle previews below show the placed models, not the simplified inventory icons.

## Aircraft Tow Tug

<img src="{{ '/assets/images/icarus/aircraft_tug_placed.png' | relative_url }}" alt="Placed Aircraft Tow Tug" width="192" height="192">

Right-click the tug to drive it.

| Key | Controller | Action |
|:--|:--|:--|
| W / S | Left stick | Forward / reverse |
| A / D | Left stick | Steer |
| C | Y | Hitch or unhitch the towbar |
| Space | LT | Brake |
| Shift | LB | Exit |

You can also sneak-right-click the tug to hitch or unhitch without boarding.

**To tow an F-302:**

1. The aircraft must be stopped, engine off and gear fully down.
2. Stop either end of the tug within 7 blocks of the F-302's nose gear, with a clear path for the towbar.
3. Hitch. The message tells you whether the front or rear coupling attached.
4. Reverse slowly; tight jackknifes stop the tug.

Stop the tug before disconnecting. Disconnect the towbar before starting the aircraft's engine.

## Re-arming carts

| Cart | Empty | Fully loaded |
|:--|:-:|:-:|
| F-302 Missile Trolley | <img src="{{ '/assets/images/icarus/missile_cart_empty.png' | relative_url }}" alt="Empty placed F-302 Missile Trolley" width="192" height="192"> | <img src="{{ '/assets/images/icarus/missile_cart_placed.png' | relative_url }}" alt="F-302 Missile Trolley carrying four missiles" width="192" height="192"> |
| Railgun Ammunition Cart | <img src="{{ '/assets/images/icarus/ammo_cart_empty.png' | relative_url }}" alt="Empty placed Railgun Ammunition Cart" width="192" height="192"> | <img src="{{ '/assets/images/icarus/ammo_cart_placed.png' | relative_url }}" alt="Railgun Ammunition Cart carrying eight ammunition boxes" width="192" height="192"> |

Ordinary cart items start empty; picked vehicles can retain their stock.

| F-302 Reload Missile | Railgun Ammunition Box |
|:-:|:-:|
| <img src="{{ '/assets/images/icarus/f302_reload_missile.png' | relative_url }}" alt="Single F-302 Reload Missile" width="128" height="128"> | <img src="{{ '/assets/images/icarus/f302_ammo_box_dev61.png' | relative_url }}" alt="Railgun Ammunition Box item model in dev.61" width="128" height="128"> |

The ammunition box item matches the cart's visible load in dev.61. Older builds use a different item model.

| Cart | Load with | Capacity |
|:--|:--|:--|
| F-302 Missile Trolley | F-302 Reload Missiles (1 each) | 4 missiles |
| Railgun Ammunition Cart | Railgun Ammunition Boxes (200 rounds each) | 1,600 rounds |

1. Right-click the cart with its ammunition to load it.
2. Sneak-right-click to push the cart (W/S and A/D or the left stick; Shift or LB to let go).
3. Park the cart beside an F-302, within 14 blocks of its center with a clear line between them.
4. Right-click the stopped cart with an empty hand to re-arm the aircraft.

Re-arming fails if the aircraft is full, moving, hitched or has its engine running.

## Recipes

`I` = iron ingot, `N` = iron nugget, `_` = empty.

| Item | Recipe |
|:--|:--|
| Aircraft Tow Tug | `I I I` / `I redstone I` / `N iron-block N` |
| F-302 Missile Trolley | `I _ I` / `I I I` / `N _ N` |
| Railgun Ammunition Cart | `I I I` / `I chest I` / `N _ N` |
