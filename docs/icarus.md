---
layout: default
title: Icarus Base
nav_order: 10
has_children: true
---

# Icarus Base

{: .warning }
**In development.** Icarus Base content is available only in the NeoForge 1.21.1 development builds. Features, recipes and behavior may change before release.

Icarus Base on P4X-351 is the planetary base that launched the expedition to *Destiny*. The development builds add the base itself, its dialing computer and naquadria power systems, a flyable F-302 Interceptor with ground support equipment, hangar lighting, and a fully furnished mess hall.

| Icarus dialing computer | Icarus Naquadah DHD | F-302 Interceptor |
|:-:|:-:|:-:|
| <img src="{{ '/assets/images/icarus/icarus_computer.png' | relative_url }}" alt="Icarus dialing computer model" width="128" height="128"> | <img src="{{ '/assets/images/icarus/icarus_dhd.png' | relative_url }}" alt="Icarus DHD model" width="128" height="128"> | <img src="{{ '/assets/images/icarus/f302.png' | relative_url }}" alt="F-302 item model" width="128" height="128"> |

The equipment pictures on these pages are rendered from the development build's models, not in-game screenshots. Most show inventory models; placed vehicles and multi-block assemblies can look different. The DHD picture shows its placed model. Recipe tables note build-specific changes; check JEI for your installed build.

| Goal | Read this |
|:--|:--|
| Reach Icarus and dial *Destiny* | [Base systems]({{ '/icarus/base-systems.html' | relative_url }}) |
| Build, fly and arm an F-302 | [F-302 Interceptor]({{ '/icarus/f302.html' | relative_url }}) |
| Tow aircraft and reload weapons | [Ground support]({{ '/icarus/ground-support.html' | relative_url }}) |
| Light a hangar | [Hangar lighting]({{ '/icarus/hangar-lights.html' | relative_url }}) |
| Cook, serve and eat | [Mess hall]({{ '/icarus/mess-hall.html' | relative_url }}) |

All Icarus items are in the **Destiny Technology** creative tab and can be found in creative search with **destiny**.

## Commands

| Command | Who | Effect |
|:--|:--|:--|
| `/sgjdestiny icarus status` | Operators (level 2) or creative-mode players | Reports whether Icarus is available. Arrival is at 0 145 77. |
| `/sgjdestiny icarus visit` | Operators (level 2) or creative-mode players | Teleports you to Icarus. |
| `/sgjdestiny icarus reset` | Operators (level 2) | Explains the reset. Follow with `/sgjdestiny icarus reset confirm` to replace **only** Icarus with the bundled base on the next restart. |

{: .warning }
A reset permanently deletes the current Icarus dimension and everything in it; no backup is kept. All players must leave Icarus before the reset can be queued. Other dimensions are not affected.

## Configuration

These options are in the `[icarus]` section of `sgjdestiny_dhd-server.toml` (see [Configuration]({{ '/configuration.html' | relative_url }})).

```toml
[icarus]
# FE required to open Icarus to Destiny. Range 1 to 10 TFE.
ninthChevronEnergyFE = 10000000000000
# Gate family placed in newly installed Icarus bases: SGJ or SGMOBS.
defaultGate = "SGJ"
```

Lowering `ninthChevronEnergyFE` reduces the requirement; the capacitor capacity stays 10 TFE. `defaultGate` only affects newly installed bases; existing gates and DHDs are preserved.
