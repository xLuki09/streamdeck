# Streamdeck MacroPad

A custom macro pad, controlled by a Seeed Studio XIAO ESP32-C3. It currently has 9 push buttons and a rotary encoder with push function.

I wanted to make a selfmade input device to open apps and make often used shortcuts more accessible. The repo contains all the files to built it yourself.

## Design

The first idea was to rebuilt a Streamdeck because ordering one was way to expensive for me and by taking this way I could customize everything just how I wanted it to be. The first idea was with 12 switches and a screen but I quickly threw that away because it was just too complicated for a beginner project.

I designed everything in KiCad and did all the researching and wiring myself.

## Current status

- **PCB design:** finished but one last check is necessary.

- **Manufacturing:** not ordered yet.

- **Gerbers:** included in [`PCB/MacroBoardv4gerber.zip`](PCB/MacroBoardv4gerber.zip) for anyone who wants to built it themselves.

- **Enclosure:** close to being finished, still has to be tested with the original board (3D print a prototype)

- **Firmware:** the first version v1 is available under [`Firmware/v1`](Firmware/v1) but it only writes in the serial monitor of the Arduino IDE and you need the exact pinout like shown in the KiCad files.


## Board images

### 3D board view

![3D view of the nine-key MacroPad PCB with XIAO ESP32-C3 and rotary encoder](IMAGE/board-3d.png)

### PCB layout

![KiCad PCB layout showing the nine switches, controller, and rotary encoder](IMAGE/board-layout2.png)

## Bill of Materials (BOM)

| Part | Qty. | Unit Price | Total Price | Website |
|:---|:---:|---:|---:|:---:|
| Seeed Studio XIAO ESP32-C3 | 1 | €6.53 | €6.53 | [TME](https://www.tme.eu/de/details/seeed-113991054/sets-zur-datenuebertragung/seeed-studio/xiao-esp32c3/) |
| 1N4148 DO-35 Diode | 9 | €0.09 | €0.81 | [Farnell](https://de.farnell.com/multicomp-pro/1n4148-do-35/kleinsignal-schaltdiode-100v-do/dp/2675146) |
| CHERRY MX Red Switch | 9 | €0.45 | €4.05 | [Reichelt](https://www.reichelt.com/de/de/shop/produkt/cherry_mx_red_-_tastenmodul_-_schnappbefestigung-401643) |
| Same Sky RIC11-31S20D5S-TH Rotary Encoder | 1 | €2.46 | €2.46 | [Mouser](https://www.mouser.at/de/ProductDetail/Same-Sky/RIC11-31S20D5S-TH?qs=HoCaDK9Nz5eSYaSXLeou6g%3D%3D) |
| Custom PCB Prototype | 1 | €5.00 | €5.00 | [PCBWay](https://www.pcbway.com/orderonline.aspx) |
| **Total** | | | **€18.85** | |

*Prices exclude shipping costs.*

The complete parts list is also available as:
- [BOM.md](https://github.com/xLuki09/streamdeck/blob/main/BOM.md)
- [BOM.csv](https://github.com/xLuki09/streamdeck/blob/main/BOM.csv)

## Building the PCB

1. Open [`PCB/MacroBoard.kicad_sch`](PCB/MacroBoard.kicad_sch) or [`PCB/MacroBoard.kicad_pcb`](PCB/MacroBoard.kicad_pcb) in KiCad.

2. Use the Gerber and drill files in [`PCB/MacroBoardv4gerber.zip`](PCB/MacroBoardv4gerber.zip) to order the PCB.

3. Order the components and assemble them.

## What I learned

I learned the first basics of PCB manufacturing in KiCad, how to use Footprints, built PCB's and test if there are functional. Also that the first project should't be the biggest right away, because you still have to leran a lot.

## Repository files

- [`PCB/MacroBoard.kicad_sch`](PCB/MacroBoard.kicad_sch) - schematic

- [`PCB/MacroBoard.kicad_pcb`](PCB/MacroBoard.kicad_pcb) - PCB layout

- [`PCB/MacroBoardv3gerber.zip`](PCB/MacroBoardv4gerber.zip) - Gerber and drill files

- [`BOM.csv`](BOM.csv) - spreadsheet-friendly parts list

- [`JOURNAL.md`](JOURNAL.md) - project development journal
