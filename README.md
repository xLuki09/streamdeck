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

| Part | Type | Quantity | Unit price (EUR) | Line total (EUR) | Link | Vendor | Funding | Notes |
|:---|:---:|---:|---:|---:|:---:|:---|:---|:---|
| XIAO ESP32C3 | Part | 1 | 8.40 | 8.40 | [link](https://www.reichelt.de/de/de/shop/produkt/xiao_esp32s3_dual-core_wifi_bt5_0_ohne_header-358354?search=xiao%2520esp32s3&) | tme.eu | Grant | |
| 1N4148 (DO-35) | Part | 50 | 0.08 | 2.70 | [link](https://de.farnell.com/multicomp-pro/1n4148-do-35/kleinsignal-schaltdiode-100v-do/dp/2675146?srsltid=AU7gw4UPcVl8WvtlSA1KH94823s6lBjgauUH7XigGZefbHUOd1VGjU0r) | farnell.com | Grant | |
| PCB | PCB | 1 | 1.00 | 5.00 | [link](https://www.pcbway.com/orderonline.aspx) | PCBway | Grant | |
| CHERRY MX Red key switch | Part | 9 | 0.49 | 4.41 | [link](https://www.reichelt.com/de/de/shop/produkt/cherry_mx_red_-*tastenmodul*-_schnappbefestigung-401643) | Reichelt | Already own | |
| Same Sky RIC11-31S20D5S-TH rotary encoder with push switch | Part | 1 | 2.50 | 2.50 | [link](https://www.reichelt.de/de/de/shop/produkt/entwicklerboards_-_kodierter_drehschalter-239260) | reichelt | Grant | |
| Estimated total shipping | Shipping | 1 | 10.00 | 10.00 |  |  | Grant | |
| **Total** |  |  |  | **33.01** |  |  |  |  |
| **Grant total** |  |  |  | **28.60** |  |  |  |  |

Source: [BOM.csv](BOM.csv).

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
