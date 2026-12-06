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

| Aircraft Tow Tug | F-302 Missile Trolley | Railgun Ammunition Cart |
|:-:|:-:|:-:|
| <img src="{{ '/assets/images/icarus/aircraft_tug.png' | relative_url }}" alt="Aircraft Tow Tug item model" width="128" height="128"> | <img src="{{ '/assets/images/icarus/missile_cart.png' | relative_url }}" alt="F-302 Missile Trolley item model" width="128" height="128"> | <img src="{{ '/assets/images/icarus/ammo_cart.png' | relative_url }}" alt="Railgun Ammunition Cart item model" width="128" height="128"> |

These inventory models are simplified; the placed vehicles show additional details and visible loads.

## Aircraft Tow Tug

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
