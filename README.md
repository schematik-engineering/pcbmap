# pcbmap

A human-centred ESP32-S3 development board pin-compatible with the ESP32-S3-DevKitC-1, designed by Geert Roumen ([lemio/pcbmap](https://github.com/lemio/pcbmap)) and mirrored by [Schematik](https://www.schematik.io).

All components mount on the bottom so the top silkscreen acts as a full pin map, with side-mounted BOOT and RESET buttons accessible on a breadboard. Design background: [Human Centred PCB design](https://medium.com/design-bootcamp/human-centred-pcb-design-25c5d4676b5d).

<img width="1100" height="733" alt="ESP32-S3-DevKitC-1 next to pcbmap" src="https://github.com/user-attachments/assets/e4b2fae1-79bb-4e43-9d6f-cc9ad24be927" />

## Usage

- **Inspect or edit the design:** open [`esp32-s3/design/Schematic.pdf`](esp32-s3/design/Schematic.pdf), the Altium files in [`esp32-s3/design/AltiumExport/`](esp32-s3/design/AltiumExport/), or the top-side silkscreen artwork in [`esp32-s3/design/VisualDesign.fig`](esp32-s3/design/VisualDesign.fig).
- **Order boards:** send the Gerbers, drill files, silkscreen layers, and flying-probe test files in [`esp32-s3/manufactoring/`](esp32-s3/manufactoring/) to a fab following [`How-to-order-PCB.txt`](esp32-s3/manufactoring/How-to-order-PCB.txt).

## Links

- [Schematik](https://www.schematik.io)
- [YouTube (@schematik-workshop)](https://www.youtube.com/@schematik-workshop)
- Upstream: [lemio/pcbmap](https://github.com/lemio/pcbmap)
- License: [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) © Geert Roumen ([LICENSE](LICENSE))
