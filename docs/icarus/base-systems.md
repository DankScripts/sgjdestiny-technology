---
layout: default
title: Base Systems
parent: Icarus Base
nav_order: 1
---

# Icarus base systems

{: .warning }
In development. Available only in the NeoForge 1.21.1 development builds.

Icarus Base is a prebuilt base in its own **Icarus** dimension (planet P4X-351). It includes a gate room, a computer room, research, medical, quarters, control, a hangar and equipment bay, a mess hall, and a power section below the main floor. Signs throughout the base point the way.

Operators and creative-mode players can travel there with `/sgjdestiny icarus visit`; see [Icarus Base]({{ '/icarus.html' | relative_url }}) for all commands.

## Powering the gate

The Icarus Stargate draws on the planet's naquadria core:

1. Go to the **Power section** (stairs down from the main corridor) and find the **Core Power Tap**.
2. Throw its lever to bring the core supply online.
3. The supply charges the capacitor bank. Right-click an **Icarus Naquadria Capacitor Controller** to see the **Capacitor Bank**, the **Stargate Reserve** and the core supply status (online, interrupted, or not connected to the Icarus core).

The capacitor bank holds 10 TFE and charges at up to 200 GFE per second. Opening the gate to *Destiny* requires 10 TFE by default; server owners can lower this with `ninthChevronEnergyFE`.

## Dialing Destiny

Right-click an **Icarus Dialing Computer** in the base to open **ICARUS BASE / DIALING CONTROL**. The computer only works inside the Icarus dimension.

1. Press **DESTINY** to enter *Destiny*'s eight-symbol address, or select eight symbols yourself. A symbol can't be used twice. **CLEAR** empties the address.
2. Press **DIAL**. The screen shows the dial requirement, the bank and gate energy, and the status: dialing, searching for the ninth lock, then wormhole established.
3. Press **CANCEL** to stop dialing.

If dialing doesn't start, check that all eight symbols are entered, the core supply is online and the gate is idle. **DESTINY** reports when *Destiny*'s gate is not registered yet.

The Icarus gate is outbound only.

## Base blocks

All of these are in the Destiny Technology creative tab.

| | Block | Notes |
|:-:|:--|:--|
| <img src="{{ '/assets/images/icarus/icarus_computer.png' | relative_url }}" alt="Icarus Dialing Computer" width="96" height="96"> | Icarus Dialing Computer | Opens the dialing control (see above). |
| <img src="{{ '/assets/images/icarus/icarus_power_controller.png' | relative_url }}" alt="Icarus Naquadria Capacitor Controller" width="96" height="96"> | Icarus Naquadria Capacitor Controller | Shows capacitor and gate power. |
| <img src="{{ '/assets/images/icarus/icarus_core_tap.png' | relative_url }}" alt="Naquadria Core Extractor" width="96" height="96"> | Naquadria Core Extractor | Core power tap equipment. |
| <img src="{{ '/assets/images/icarus/naquadria_core.png' | relative_url }}" alt="Radioactive Naquadria Core" width="96" height="96"> | Radioactive Naquadria Core | Very hard, glowing source rock (light 5). Standing on it deals 2 damage per second. |
| <img src="{{ '/assets/images/icarus/icarus_booster_left.png' | relative_url }}" alt="Left Icarus Gate Booster" width="96" height="96"> | Icarus Gate Booster (Left) | Gate booster equipment beside the Stargate. |
| <img src="{{ '/assets/images/icarus/icarus_booster_right.png' | relative_url }}" alt="Right Icarus Gate Booster" width="96" height="96"> | Icarus Gate Booster (Right) | Gate booster equipment beside the Stargate. |
| <img src="{{ '/assets/images/icarus/icarus_power_cable.png' | relative_url }}" alt="Icarus Booster Power Cable" width="96" height="96"> | Icarus Booster Power Cable | Connects the boosters. |
| <img src="{{ '/assets/images/icarus/icarus_gate_cover.png' | relative_url }}" alt="Icarus Gate Threshold Cover" width="96" height="96"> | Icarus Gate Threshold Cover | Ramp cover around the gate. |
| <img src="{{ '/assets/images/icarus/icarus_dhd.png' | relative_url }}" alt="Icarus Naquadah DHD" width="96" height="96"> | Icarus Naquadah DHD | Icarus-style DHD; image shows the placed model. |
| <img src="{{ '/assets/images/icarus/icarus_server_rack.png' | relative_url }}" alt="Icarus Server Rack" width="96" height="96"> | Icarus Server Rack | Decorative equipment. |
| <img src="{{ '/assets/images/icarus/icarus_heavy_gun.png' | relative_url }}" alt="Icarus Heavy Defence Gun" width="96" height="96"> | Icarus Heavy Defence Gun | Decorative defence emplacement. |
| <img src="{{ '/assets/images/icarus/icarus_small_gun.png' | relative_url }}" alt="Icarus Light Defence Gun" width="96" height="96"> | Icarus Light Defence Gun | Decorative defence emplacement. |
| <img src="{{ '/assets/images/icarus/icarus_ramp_light.png' | relative_url }}" alt="Icarus Ramp Light" width="96" height="96"> | Icarus Ramp Light | Always-on light (level 15). |
| <img src="{{ '/assets/images/icarus/icarus_walkway.png' | relative_url }}" alt="Icarus Grated Walkway" width="96" height="96"> | Icarus Grated Walkway | Floor grating and ramp. |
| <img src="{{ '/assets/images/icarus/icarus_catwalk.png' | relative_url }}" alt="Icarus Steel Catwalk" width="96" height="96"> | Icarus Steel Catwalk | Floor grating and catwalk. |

Base equipment blocks face you when placed and can be rotated with structures.

## Recipes

These crafting-table recipes are for dev.59 and later development builds using the same recipes. They are shaped unless noted; rows run top to bottom and `.` is an empty slot. Each makes one unless noted. Shaped patterns also work mirrored.

`I` = iron ingot, `C` = copper ingot, `R` = redstone dust, `B` = iron block, `X` = redstone block, `A` = iron bars, `G` = glass pane, `T` = redstone torch, `L` = lever, `P` = piston, `K` = comparator, `W` = glowstone.

| Item | Recipe |
|:--|:--|
| Icarus Gate Booster (Left) | `I T I` / `C X C` / `I R I` |
| Icarus Gate Booster (Right) | `I L I` / `C X C` / `I R I` |
| Icarus Dialing Computer | `I G I` / `C R C` / `I I I` |
| Naquadria Core Extractor | `I P I` / `C X C` / `I B I` |
| Icarus Gate Threshold Cover | `I I I` / `I A I` |
| Icarus Heavy Defence Gun | `I I I` / `I X I` / `I P I` |
| Icarus Light Defence Gun | `I I` / `R I` / `I .` |
| Icarus Naquadria Capacitor Controller | `I C I` / `C X C` / `I K I` |
| Icarus Ramp Light | `. W .` / `I T I` / `. I .` |
| Icarus Server Rack | `I C I` / `I X I` / `I C I` |
| Icarus Grated Walkway | `A A A` / `. I .` |
| Icarus Naquadah DHD | Shapeless: Milky Way DHD (Stargate Journey) + iron ingot |
| Icarus Steel Catwalk (×8) | `I I I` / iron bars ×3, where `I` = iron ingot |
| Icarus Booster Power Cable (×12) | `I I I` / copper ingot ×3 / `I I I` |

{: .note }
The radioactive core has no crafting recipe in dev.59; it is available in the creative tab.
