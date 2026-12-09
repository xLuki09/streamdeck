# Streamdeck MacroPad

A custom macro pad, controlled by a Seeed Studio XIAO ESP32-C3. It currently has 9 push buttons and a rotary encoder with push function.

I wanted to make a selfmade input device to open apps and make often used shortcuts more accessible. The repo contains all the files to built it yourself.

## Design

The first idea was to rebuilt a Streamdeck because ordering one was way to expensive for me and by taking this way I could customize everything just how I wanted it to be. The first idea was with 12 switches and a screen but I quickly threw that away because it was just too complicated for a beginner project.

I designed everything in KiCad and did all the researching and wiring myself.

## Current status

- **PCB design:** finished but one last check is necessary.

- **Manufacturing:** not ordered yet.

- **Gerbers:** included in [`PCB/MacroBoardv3gerber.zip`](PCB/MacroBoardv3gerber.zip) for anyone who wants to built it themselves.

- **Enclosure:** close to being finished, still has to be tested with the original board (3D print a prototype)

- **Firmware:** not available yet.


## Board images

### 3D board view

![3D view of the nine-key MacroPad PCB with XIAO ESP32-C3 and rotary encoder](IMAGE/board-3d.png)

### PCB layout

![KiCad PCB layout showing the nine switches, controller, and rotary encoder](IMAGE/board-layout.png)

## Bill of Materials (BOM)

| Part | Quantity | Unit price (EUR) | Line total (EUR) | Supplier / link |

|---|---:|---:|---:|---|

| Seeed Studio XIAO ESP32-C3 | 1 | €6.53 | €6.53 | [TME](https://www.tme.eu/de/details/seeed-113991054/sets-zur-datenuebertragung/seeed-studio/xiao-esp32c3/) |

| 1N4148 DO-35 diode | 9 | €0.09 | €0.81 | [Farnell](https://de.farnell.com/multicomp-pro/1n4148-do-35/kleinsignal-schaltdiode-100v-do/dp/2675146) |

| CHERRY MX Red key switch | 9 | €0.45 | €4.05 | [Reichelt](https://www.reichelt.com/de/de/shop/produkt/cherry_mx_red_-_tastenmodul_-_schnappbefestigung-401643) |

| Same Sky RIC11-31S20D5S-TH rotary encoder with push switch | 1 | €2.46 | €2.46 | [Mouser](https://www.mouser.at/de/ProductDetail/Same-Sky/RIC11-31S20D5S-TH?qs=HoCaDK9Nz5eSYaSXLeou6g%3D%3D)] |

| Custom PCB prototype | 1 | €5.00 | €5.00 | [PCBWay](https://www.pcbway.com/orderonline.aspx) |

| **total** | | | **€18.85** | Excludes shipping |

The full parts list is available as [BOM.md](BOM.md), amd also as a .csv in [BOM.csv](BOM.csv).

## Building the PCB

1. Open [`PCB/MacroBoard.kicad_sch`](PCB/MacroBoard.kicad_sch) or [`PCB/MacroBoard.kicad_pcb`](PCB/MacroBoard.kicad_pcb) in KiCad.

2. Use the Gerber and drill files in [`PCB/MacroBoardv3gerber.zip`](PCB/MacroBoardv3gerber.zip) to order the PCB.

3. Order the components and assemble them.

## What I learned

I learned the first basics of PCB manufacturing in KiCad, how to use Footprints, built PCB's and test if there are functional. Also that the first project should't be the biggest right away, because you still have to leran a lot.

## Repository files

- [`PCB/MacroBoard.kicad_sch`](PCB/MacroBoard.kicad_sch) - schematic

- [`PCB/MacroBoard.kicad_pcb`](PCB/MacroBoard.kicad_pcb) - PCB layout

- [`PCB/MacroBoardv3gerber.zip`](PCB/MacroBoardv3gerber.zip) - Gerber and drill files

- [`BOM.csv`](BOM.csv) - spreadsheet-friendly parts list

- [`BOM.md`](BOM.md) - formatted parts list

- [`JOURNAL.md`](JOURNAL.md) - project development journal
