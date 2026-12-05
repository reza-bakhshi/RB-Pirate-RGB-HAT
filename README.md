<div align="center">

# RB-Pirate RGB & Button HAT

**Optional RGB lighting and physical-button expansion for RB-Pirate**

[![RGB LEDs: 14× SK6812](https://img.shields.io/badge/RGB%20LEDs-14%C3%97%20SK6812-c51a4a?style=flat-square)](#hardware-features)
[![PCB: 2 layers](https://img.shields.io/badge/PCB-2%20layers-2f855a?style=flat-square)](#hardware-features)
[![Designed with KiCad 10](https://img.shields.io/badge/KiCad-10-314cb0?style=flat-square)](https://www.kicad.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-f5c518?style=flat-square)](LICENSE)

</div>

RB-Pirate RGB & Button HAT adds programmable RGB visual feedback and a physical
user button to the [RB-Pirate](https://github.com/reza-bakhshi/RB-Pirate)
hardware debugging tool. It enables status lighting, animations, button-based
mode control, and scriptable user input through the RB-Pirate firmware.

The HAT is completely optional. RB-Pirate remains fully functional without it,
so the expansion can be installed only when visual feedback or a physical
button is useful.

## Start here

This repository contains the KiCad hardware design. Open [RB-Pirate-RGB-HAT.kicad_pro](RB-Pirate-RGB-HAT.kicad_pro) to inspect the schematic and PCB together.

| Resource | Contents |
|---|---|
| [RB-Pirate-RGB-HAT.kicad_sch](RB-Pirate-RGB-HAT.kicad_sch) | Schematic entry point |
| [RB-Pirate-RGB-HAT.kicad_pcb](RB-Pirate-RGB-HAT.kicad_pcb) | PCB layout |
| [img](img) | Board renders |
| [RB-Pirate hardware](https://github.com/reza-bakhshi/RB-Pirate) | Base board and hardware connections |
| [RB-Pirate firmware](https://github.com/reza-bakhshi/RB-Pirate-Firmware) | HAT control and integration |

Open the base-board and HAT schematics together before connecting the boards. Firmware controls which animations and button actions are available.

## PCB gallery

<table>
  <tr>
    <th width="50%">Top (component side)</th>
    <th width="50%">Bottom (mounting side)</th>
  </tr>
  <tr>
    <td><img src="img/top.png" alt="Top of the revised PCB with the central button and four M2 mounting holes"></td>
    <td><img src="img/bottom.png" alt="Bottom of the revised PCB showing 14 side-facing RGB LEDs and four plated M2 mounting pads"></td>
  </tr>
</table>

## Hardware features

- 14 individually addressable SK6812 RGB LEDs arranged around the board
- Side-facing LEDs for perimeter lighting and visual effects
- One 100 nF local decoupling capacitor for each RGB LED
- Large central momentary push button
- Dedicated RGB data and button signals
- Four plated 2.2 mm holes for M2 screws that secure the HAT and carry its electrical connections
- Two-layer, 1.6 mm PCB
- KiCad 10 schematic and PCB design files

## Firmware features

When used with the
[custom RB-Pirate firmware](https://github.com/reza-bakhshi/RB-Pirate-Firmware),
the HAT provides:

- RGB status indication
- Startup and activity animations
- Introduction and party-mode effects
- Physical escape and mode-control input
- Scriptable button input for automation and custom workflows

## Mounting connections

The four M2 mounting pads replace the J1 connector and carry the signals between the HAT and RB-Pirate.

| Mounting pad | Signal | Description |
|:---:|---|---|
| H1 | RGB_IN | Serial data input for the SK6812 LED chain |
| H2 | BUTTON | User-button signal to RB-Pirate |
| H3 | GND | Ground |
| H4 | VDD | Power input for the HAT |

> [!NOTE]
> Power off RB-Pirate before installing or removing the HAT. Match each mounting
> pad to its corresponding signal on the base board before applying power.

## Related projects

- [RB-Pirate hardware](https://github.com/reza-bakhshi/RB-Pirate)
- [RB-Pirate firmware](https://github.com/reza-bakhshi/RB-Pirate-Firmware)

## License

This project is released under the [MIT License](LICENSE).

Third-party symbols, footprints, models, and other bundled resources remain
subject to their respective licenses.

---

<div align="center">
  <sub>Optional light and button control for the RB-Pirate ecosystem.</sub>
</div>
