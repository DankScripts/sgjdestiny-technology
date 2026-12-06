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

| Block | Notes |
|:--|:--|
| Icarus Dialing Computer | Opens the dialing control (see above). |
| Icarus Naquadria Capacitor Controller | Shows capacitor and gate power. |
| Naquadria Core Extractor | Core power tap equipment. |
| Radioactive Naquadria Core | Very hard, glowing source rock (light 5). Standing on it deals 2 damage per second. |
| Icarus Gate Booster (Left / Right) | Gate booster equipment beside the Stargate. |
| Icarus Booster Power Cable | Connects the boosters. |
| Icarus Gate Threshold Cover | Ramp cover around the gate. |
| Icarus Naquadah DHD | Icarus-style DHD. |
| Icarus Server Rack | Decorative equipment. |
| Icarus Heavy Defence Gun / Icarus Light Defence Gun | Decorative defence emplacements. |
| Icarus Ramp Light | Always-on light (level 15). |
| Icarus Grated Walkway / Icarus Steel Catwalk | Floor grating and catwalk. |

Base equipment blocks face you when placed and can be rotated with structures.

## Recipes

| Item | Recipe |
|:--|:--|
| Icarus Naquadah DHD | Shapeless: Milky Way DHD (Stargate Journey) + iron ingot |
| Icarus Steel Catwalk (×8) | `I I I` / iron bars ×3, where `I` = iron ingot |
| Icarus Booster Power Cable (×12) | `I I I` / copper ingot ×3 / `I I I` |

{: .note }
Recipes for the other Icarus equipment are still being finalized. Use the creative tab or JEI in your installed build.
