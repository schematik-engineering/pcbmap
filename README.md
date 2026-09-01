# pcbmap

An experiment in **human-centred PCB design**: an ESP32-S3 development board that is
pin-compatible with the ESP32-S3-DevKitC-1, but designed around the person using it.

All components sit on the *bottom* of the board, leaving the top side flat and free for
graphics — a clear map of the pins, using a single consistent naming and numbering
scheme so you don't have to cross-reference the datasheet. The BOOT and RESET buttons
are side-mounted so they can be pressed while the board is on a breadboard.

The full story and the reasoning behind each decision is in the article:
👉 [Human Centred PCB design](https://medium.com/design-bootcamp/human-centred-pcb-design-25c5d4676b5d) (Geert Roumen)

## Images

_(screenshots / GIFs of the board to be added)_

## Files

### Design — [`esp32-s3/design/`](esp32-s3/design/)
- [Schematic.pdf](esp32-s3/design/Schematic.pdf) — schematic
- [AltiumExport/PCB1_4.pcbdoc](esp32-s3/design/AltiumExport/PCB1_4.pcbdoc) — Altium board file
- [AltiumExport/Schematic1_4/P1.schdoc](esp32-s3/design/AltiumExport/Schematic1_4/P1.schdoc) — Altium schematic file
- [VisualDesign.fig](esp32-s3/design/VisualDesign.fig) — Figma file for the top-side silkscreen artwork

### Manufacturing — [`esp32-s3/manufactoring/`](esp32-s3/manufactoring/)
Gerbers, drill files, colourful silkscreen artwork and flying-probe test data, ready to
send to a fab. See [How-to-order-PCB.txt](esp32-s3/manufactoring/How-to-order-PCB.txt).
