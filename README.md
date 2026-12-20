# BLANK

A free VCV Rack 2 module by **NoiZee ToyZ**, part of **[SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK)**.

> **To use it, install SynTHBloK.** This repo shows the module's code, pictures and history. The module itself ships
> in SynTHBloK 2.4.1, the one free plugin with all 31 NoiZee ToyZ modules, so it never shows up twice in your rack.
> In VCV Rack: **Library**, search **SynTHBloK**, **Add**. Or download it from the [SynTHBloK releases](https://github.com/NoiZeeToyZ/SynTHBloK/releases).

<img src="images/Blank.png" height="380" alt="BLANK in VCV Rack">

A blank panel to fill the gaps in your rack. It has no jacks and makes no sound.

## Sizing it

- **Drag the orange dot** on the right edge. It snaps to whole HP, starts at 1 HP and stops at the module next to it.
- **Double-click** the panel and it fills the space up to the next module on its right.
- **Right-click, Width** to pick a size from 1 to 32 HP.

## Right-click menu

- **Look:** BADGE (the logo as a badge), BACKLIT (glows orange, also with Rack's room lights down) or CIRCUIT (the logo as circuit lines)
- **Show the NoiZee ToyZ name:** on or off
- **Light panel:** switches to the light faceplate

## In this repo

Module: **BLANK**. Code as in SynTHBloK 2.4.1:

- [`src/JackRings.hpp`](src/JackRings.hpp)
- [`src/NztGrayKnob.hpp`](src/NztGrayKnob.hpp)
- [`src/SynTHBloKBlank.cpp`](src/SynTHBloKBlank.cpp)
- [`src/plugin.hpp`](src/plugin.hpp)

To build it, build the whole plugin: [NoiZeeToyZ/SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK) (`make`, `make dist`, `make install`).

## History

- [This repo's history](https://github.com/NoiZeeToyZ/SynTHBloK-Blanks/commits): from when BLANK was its own plugin, then these updates from SynTHBloK
- [Every change to `src/SynTHBloKBlank.cpp` in SynTHBloK](https://github.com/NoiZeeToyZ/SynTHBloK/commits/master/src/SynTHBloKBlank.cpp)
- [All SynTHBloK releases](https://github.com/NoiZeeToyZ/SynTHBloK/releases)

## Licence

GPL-3.0-or-later (see `LICENSE.txt`). The SynTHBloK and NoiZee ToyZ names and logos are not covered by the licence.

[NoiZee ToyZ on GitHub](https://github.com/NoiZeeToyZ) · [noizeetoyz.liquidnick.com](https://noizeetoyz.liquidnick.com)
