# pcbmap
<!--<img width="1918" height="1350" alt="image" src="https://github.com/user-attachments/assets/a663509c-4dd4-4dba-a289-203358c1fcce" />-->

An experiment in **human-centred PCB design**: an ESP32-S3 development board that is
pin-compatible with the ESP32-S3-DevKitC-1, but designed around the person using it.

All components sit on the *bottom* of the board, leaving the top side flat and free for
graphics — a clear map of the pins, using a single consistent naming and numbering
scheme so you don't have to cross-reference the datasheet. The BOOT and RESET buttons
are side-mounted so they can be pressed while the board is on a breadboard.

The full story and the reasoning behind each decision is in the article:
👉 [Human Centred PCB design](https://medium.com/design-bootcamp/human-centred-pcb-design-25c5d4676b5d) (Geert Roumen)

## Images

<img width="1100" height="733" alt="image" src="https://github.com/user-attachments/assets/e4b2fae1-79bb-4e43-9d6f-cc9ad24be927" />
A picture with on the left the original ESP-32-Devkit-C1, on the right a redesigned version with exactly the same pinout, same features (basically at similar cost) but where the board is redesigned to make the pin number and description clearly visible.

<img width="1208" height="906" alt="Kapture 2026-08-27 at 16 14 37" src="https://github.com/user-attachments/assets/af33e36e-7424-4c90-854a-8176af5431d1" />
Since the PCB is self explanatory; it can also help with understanding a video (clip); here used to explain [how to use an LED to measure light](https://www.hackster.io/lemio/use-an-led-to-measure-light-9dface)

## Files

### Design — [`esp32-s3/design/`](esp32-s3/design/)
- [Schematic.pdf](esp32-s3/design/Schematic.pdf) — schematic
- [AltiumExport/PCB1_4.pcbdoc](esp32-s3/design/AltiumExport/PCB1_4.pcbdoc) — Altium board file
- [AltiumExport/Schematic1_4/P1.schdoc](esp32-s3/design/AltiumExport/Schematic1_4/P1.schdoc) — Altium schematic file
- [VisualDesign.fig](esp32-s3/design/VisualDesign.fig) — Figma file for the top-side silkscreen artwork

### Manufacturing — [`esp32-s3/manufactoring/`](esp32-s3/manufactoring/)
Gerbers, drill files, colourful silkscreen artwork and flying-probe test data, ready to
send to a fab. See [How-to-order-PCB.txt](esp32-s3/manufactoring/How-to-order-PCB.txt).

## Licence

This work is licensed under a
[Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/)
(CC BY-SA 4.0) — © Geert Roumen. See [LICENSE](LICENSE).
