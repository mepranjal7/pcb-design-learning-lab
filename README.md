<div align="center">
<img src="assets/cover.svg" width="100%" alt="PCB Design Learning Lab — six boards, one design method, KiCad">
</div>

# PCB Design Learning Lab

A record of how I am learning PCB design, one board at a time. Six boards, in order of difficulty. Each board
is chosen for one new idea it teaches: a ground pour, a current path, a regulator, a connector standard.

This repository is the index. Two of the six boards have their own repositories with full documentation:

- [buzzer-alarm-pcb](https://github.com/mepranjal7/buzzer-alarm-pcb) — a transistor switch
- [esp32-sensor-interface-pcb](https://github.com/mepranjal7/esp32-sensor-interface-pcb) — power, regulation,
  connectors

The other four are documented here.

| | |
| :-- | :-- |
| **Tool** | KiCad 8 (in progress) |
| **Boards** | 6, from 20 x 15 mm to 72 x 46 mm |
| **Method** | Net table first, then capture, then layout, then DRC, then Gerbers |
| **Status** | **All six designs are planned and documented. None is captured in KiCad. None is fabricated.** |

> **Honest status, read this first.** I am learning PCB design. What is in this repository is design work and
> documentation: circuits worked out on paper, component values calculated, bills of materials, layout plans
> and drawings. There are **no KiCad project files** and **no Gerber files**, because a hand-written CAD file
> cannot be checked and would not survive a real order. No board here has been made, assembled or measured.
> The roadmap says what comes next, and the README of each board says what has and has not been done.

---

## Table of contents

1. [Why this repository exists](#1-why-this-repository-exists)
2. [The method](#2-the-method)
3. [The six boards](#3-the-six-boards)
4. [Board 1 — LED driver](#4-board-1--led-driver)
5. [Board 2 — Buzzer alarm](#5-board-2--buzzer-alarm)
6. [Board 3 — Sensor interface](#6-board-3--sensor-interface)
7. [Board 4 — 5 V to 3.3 V regulator](#7-board-4--5-v-to-33-v-regulator)
8. [Board 5 — ESP32 breakout](#8-board-5--esp32-breakout)
9. [Board 6 — Breadboard power supply](#9-board-6--breadboard-power-supply)
10. [Design rules](#10-design-rules)
11. [Schematic capture procedure](#11-schematic-capture-procedure)
12. [Gerber export procedure](#12-gerber-export-procedure)
13. [Pre-release checklist](#13-pre-release-checklist)
14. [Cost record](#14-cost-record)
15. [What I have learned](#15-what-i-have-learned)
16. [Limitations](#16-limitations)
17. [Future improvements](#17-future-improvements)
18. [Roadmap and license](#18-roadmap-and-license)

---

## 1. Why this repository exists

Most PCB tutorials show a finished board and a few screenshots. That teaches the result, not the decisions.
This repository keeps the decisions: why 1 kΩ and not 470 Ω, why the ground is poured, why the ECHO line has
a divider, why the board is 46 mm tall and not 50.

It is also a public record of what I have not done yet. That is more useful than a gallery.

## 2. The method

Every board goes through the same seven steps. A board is only "done" when the last step has a recorded
result.

```mermaid
flowchart LR
    A["1. Write the problem<br/>and the spec"] --> B["2. Draw the circuit<br/>on paper"]
    B --> C["3. Work out the<br/>values by hand"]
    C --> D["4. Net table<br/>+ BOM"]
    D --> E["5. Capture in KiCad<br/>+ ERC"]
    E --> F["6. Layout<br/>+ DRC"]
    F --> G["7. Gerbers<br/>+ review"]
    G --> H["8. Fab, assemble,<br/>measure"]
    H -.->|"what failed feeds<br/>the next board"| A
```

| Step | Output | Tool | Status for all six boards |
| :-- | :-- | :-- | :-- |
| 1 Spec | size, current, connectors | text | done |
| 2 Circuit | schematic sketch | paper | done |
| 3 Values | resistor, capacitor maths | calculator | done |
| 4 Net table + BOM | tables | text | done |
| 5 Capture | `.kicad_sch` | KiCad | **not started** |
| 6 Layout | `.kicad_pcb` | KiCad | **not started** |
| 7 Gerbers | zip | KiCad | **not started** |
| 8 Build | a working board | fab, iron | **not started** |

## 3. The six boards

| # | Board | Size | Layers | New idea it teaches | Full docs |
| :-- | :-- | :-- | :-- | :-- | :-- |
| 1 | [LED driver](#4-board-1--led-driver) | 20 x 15 mm | 1 | Current limit, heat in a resistor | here |
| 2 | [Buzzer alarm](#5-board-2--buzzer-alarm) | 30 x 24 mm | 1 | A transistor as a switch | [repo](https://github.com/mepranjal7/buzzer-alarm-pcb) |
| 3 | [Sensor interface](#6-board-3--sensor-interface) | 72 x 46 mm | 2 | Power budget, ground pour, level shift | [repo](https://github.com/mepranjal7/esp32-sensor-interface-pcb) |
| 4 | [5 V to 3.3 V regulator](#7-board-4--5-v-to-33-v-regulator) | 25 x 20 mm | 2 | A linear regulator and its heat | here |
| 5 | [ESP32 breakout](#8-board-5--esp32-breakout) | 60 x 30 mm | 2 | Header pitch and mechanical fit | here |
| 6 | [Breadboard supply](#9-board-6--breadboard-power-supply) | 45 x 25 mm | 2 | Two rails, one connector, safety | here |

Order of work: board 1, then 4, then 2, then 6, then 5, then 3. Start with the simplest that teaches one
thing, and let each board reuse the previous one.

## 4. Board 1 — LED driver

The first board. One LED, one resistor, one connector. The point is not the circuit, it is learning the tool
with a board where nothing can go badly wrong.

**Spec**

| Item | Value |
| :-- | :-- |
| Size | 20 x 15 mm, single layer |
| Input | 5 V, 2 pin header |
| Load | 1 x 5 mm LED, 20 mA |
| Parts | 3 (header, resistor, LED) |

**Values**

A red LED drops about 1.9 V. With a 5 V supply:

```
R = (5.0 − 1.9) / 0.020 = 155 Ω  →  use 150 Ω
P = I² × R = 0.02² × 150 = 60 mW  →  1/4 W part is fine
```

Use 220 Ω instead and you get 14 mA, still bright, and a cooler resistor. Both are correct. The board uses
150 Ω because the value is in the parts box.

**Layout plan**

```mermaid
flowchart LR
    J["J1 5 V"] --> R["R1 150 Ω"] --> D["D1 LED"] --> J2["J1 GND"]
```

- Header on the left edge, LED at the right so the light is not blocked by the connector.
- Silkscreen: `+` at pin 1, an arrow for the LED direction, the resistor value.
- 0.8 mm traces. One layer. No ground pour — it teaches nothing at this size.

**What it teaches:** the tool, the printout, the 100 % scale check, the cost of an order.

**Status:** circuit and layout plan done. Not captured, not made.

## 5. Board 2 — Buzzer alarm

A logic signal drives a 5 V buzzer through an NPN transistor, with a flyback diode.

| Item | Value |
| :-- | :-- |
| Size | 30 x 24 mm, single layer |
| Input | 5 V, control signal 3.3 V or 5 V |
| Load | Buzzer up to 120 mA |
| Parts | 7 |

The full design — circuit, net table, BOM, footprint list, DRC checklist, assembly notes and drawings — is in
[buzzer-alarm-pcb](https://github.com/mepranjal7/buzzer-alarm-pcb).

**What it teaches:** a transistor as a switch, base resistor sizing, why a diode goes across an inductor, and
how a single layer changes routing.

**Status:** design and documentation complete in the other repository. Not captured, not made.

## 6. Board 3 — Sensor interface

The biggest board. 5 V in, a fuse, reverse polarity protection, a 3.3 V regulator, and labelled connectors
for I2C, analog, a servo and an ultrasonic sensor.

| Item | Value |
| :-- | :-- |
| Size | 72 x 46 mm, 2 layers |
| Input | 5 V, 2 A |
| Rails | 5 V pass-through, 3.3 V at 800 mA |
| Parts | 14 electrical, 4 mounting holes |

Full documentation in
[esp32-sensor-interface-pcb](https://github.com/mepranjal7/esp32-sensor-interface-pcb).

**What it teaches:** a power budget, the heat of a linear regulator, a ground pour with stitching, and a
level shift for a 5 V sensor on a 3.3 V pin.

**Status:** design and documentation complete in the other repository. Not captured, not made.

## 7. Board 4 — 5 V to 3.3 V regulator

A standalone regulator board. It exists to make one idea concrete: the heat of a linear regulator, and when
you must stop using one.

**Spec**

| Item | Value |
| :-- | :-- |
| Size | 25 x 20 mm, 2 layers |
| Input | 5 V or 9 V, 2 pin terminal |
| Output | 3.3 V, up to 800 mA |
| Parts | 5 (AMS1117, 2 capacitors, terminal, header) |

**Values**

| Input | Output current | Dissipation | On 1 cm² copper |
| :-- | :-- | :-- | :-- |
| 5 V | 200 mA | 0.34 W | 20 °C rise |
| 5 V | 800 mA | 1.36 W | 82 °C rise — too hot |
| 9 V | 200 mA | 1.14 W | 68 °C rise — too hot |

The 9 V case is the lesson: a 9 V supply and a linear 3.3 V regulator waste 63 % of the power as heat at any
current. **Above 400 mA, or from 9 V at any current, use a buck module instead.** The board carries this
warning in its silkscreen.

**Layout plan**

- Terminal on the left, regulator in the middle with a 10 x 10 mm copper pad under the tab, output header on
  the right.
- Do not put the capacitors at the far edge. They go within 5 mm of the regulator pins.
- Ground pour both sides, stitched at six points.

**Schematic**

```mermaid
flowchart LR
    IN(("5-9 V in")) --> C1["C1 10 µF"] --> U["AMS1117-3.3"] --> C2["C2 10 µF"] --> OUT(("3.3 V out"))
    U --> G(("GND"))
    C1 --> G
    C2 --> G
```

**What it teaches:** thermal resistance, copper as a heatsink, and the honest limit of a linear regulator.

**Status:** circuit, values and layout plan done. Not captured, not made.

## 8. Board 5 — ESP32 breakout

A bare breakout for a 30 pin ESP32 DevKit V1. No sensors, no regulator — just every pin on a labelled,
keyed header, and a place to screw the board to a panel.

**Spec**

| Item | Value |
| :-- | :-- |
| Size | 60 x 30 mm, 2 layers |
| Socket | 2 x 15 pin, 2.54 mm, 38.1 mm long |
| Extras | 3V3 and 5V rails on a 2x4 header, 4 mounting holes |
| Parts | 3 (socket, 2x4 header, 4 holes) |

**Layout plan**

- Socket along the long axis, centred. Leave 1 mm clear on both long sides so a DevKit with a plastic base
  still fits.
- Silkscreen a label for **every** pin: `3V3`, `GND`, `D34`, `D35`, `D32` … A breakout without labels is a
  worse breadboard.
- Put a large `GND` pad and a `3V3` pad at one corner for a scope probe.
- Ground pour both sides. This board is mostly copper, and that is correct: it keeps the return path short
  under the radio.
- **Antenna keep-out:** no copper on either layer under the ESP32 antenna, which sticks out past the module
  on most DevKits. Draw the keep-out on `Edge.Cuts` as a notch, or leave 15 mm of bare board at the antenna
  end.

**What it teaches:** mechanical fit, header pitch, and the antenna keep-out rule that every ESP32 carrier
must follow.

**Status:** spec and layout plan done. Not captured, not made.

## 9. Board 6 — Breadboard power supply

A small board that plugs into the power rails of a breadboard and gives 5 V on one side and 3.3 V on the
other. The board that a student uses every day.

**Spec**

| Item | Value |
| :-- | :-- |
| Size | 45 x 25 mm, 2 layers |
| Input | USB-C, 5 V, 1 A |
| Outputs | 5 V at 800 mA, 3.3 V at 500 mA |
| Parts | 12 |

**Circuit**

```mermaid
flowchart LR
    USB["USB-C 5 V"] --> F["F1 polyfuse 1 A"] --> D["D1 SS14"] --> R5(("5 V rail"))
    R5 --> U["AMS1117-3.3"] --> R3(("3.3 V rail"))
    R5 --> L5["LED 5 V"]
    R3 --> L3["LED 3.3 V"]
```

**Design points**

- **Two separate regulator paths, not one.** The 3.3 V rail comes from a second AMS1117, so a fault on one
  rail does not kill the other.
- **Fuse on the input only.** A fuse per rail sounds safer and is not: the regulator limits its own output.
- **Power LEDs with 1 kΩ.** 3 mA is enough to see and keeps the total current under the fuse rating.
- **USB-C needs two 5.1 kΩ resistors on CC1 and CC2**, or a USB-C charger will not supply 5 V at all. This is
  the most common mistake on a first USB-C board.
- **Polarity:** the breadboard rails are usually red for positive and blue or black for negative. Silkscreen
  the board to match, and put a diode in series so a reversed insertion does nothing.

| Ref | Part | Value | Package |
| :-- | :-- | :-- | :-- |
| J1 | USB-C socket | 16 pin, 2.0 mm | SMD |
| F1 | Polyfuse | 1 A, 6 V | Radial |
| D1 | Schottky | SS14 | SMA |
| U1, U2 | Regulator | AMS1117-3.3 | SOT-223 |
| C1–C4 | Capacitor | 10 µF, 16 V | 0805 |
| R1, R2 | LED resistor | 1 kΩ | 0805 |
| R3, R4 | USB-C CC | 5.1 kΩ | 0805 |
| D2, D3 | LED | 3 mm, red and green | THT |

**What it teaches:** USB-C power, two rails, and a board that gets used.

**Status:** circuit, values and BOM worked out. Not captured, not made. **This is the board with the most
untested assumptions** — the USB-C CC resistors and the SOT-223 heat both need a real build.

## 10. Design rules

The rules I use on every board. They are deliberately looser than any fab's minimum, so a bad etch or a cheap
order does not fail.

| Rule | Value | Why |
| :-- | :-- | :-- |
| Minimum trace | 0.4 mm | 5x the current need on a signal, easy to etch |
| Power trace | 1.0 mm, or a pour | Carries 1 A with a small rise |
| Minimum clearance | 0.3 mm | Twice what a cheap fab needs |
| Annular ring | 0.15 mm minimum | A drill off-centre still leaves copper |
| Copper to edge | 0.3 mm | Routing tolerance |
| Via | 0.6 / 0.3 mm | Standard, cheap |
| Silkscreen | never on a pad | Ink on a pad stops solder |
| Reference designators | every part, 1 mm text | You cannot debug an unlabelled board |
| Pin 1 mark | every IC and every header | The most common assembly fault |
| Ground | pour, both sides, stitched | Short return paths |

Full rules and the checklists per board:

- [Buzzer DRC checklist](https://github.com/mepranjal7/buzzer-alarm-pcb/blob/main/hardware/pcb/drc-checklist.md)
- [Sensor interface DRC checklist](https://github.com/mepranjal7/esp32-sensor-interface-pcb/blob/main/hardware/pcb/drc-checklist.md)

## 11. Schematic capture procedure

The same twelve steps for every board. This is the procedure I will follow for all six.

1. **New project** in KiCad 8, in the board's folder.
2. **Paper first.** Draw the circuit by hand and label every net. A mistake caught on paper costs nothing.
3. **Place symbols** from the standard library. Search by the part number first, by the generic symbol
   second.
4. **Set values** from the BOM, not from memory.
5. **Wire with labels**, not long wires. A schematic that fits on one screen is easier to check.
6. **Add power symbols** for every rail. `+5V`, `+3V3`, `GND` are symbols, not labels.
7. **Add `PWR_FLAG`** to each rail. Without it, ERC fails with "power pin not driven".
8. **ERC.** Zero errors. Read every warning; do not click through them.
9. **Assign footprints** against the real part you will buy. Check the datasheet, not the library name.
10. **Print the layout at 100 %** and put the real parts on the paper. Measure the print with a ruler.
11. **Layout** in this order: connectors, then ICs, then passives, then route, then pour.
12. **DRC.** Zero errors, zero unconnected items.

## 12. Gerber export procedure

1. Pass DRC first. There is no point exporting a board you know has an error.
2. *Edit → Fill All Zones*. A pour that is not filled exports as an outline.
3. *File → Fabrication Outputs → Gerbers*: Gerber X2, 4.6 format, millimetres, Protel extensions on,
   subtract soldermask from silkscreen on.
4. Layers: `F.Cu`, `B.Cu`, `F.SilkS`, `B.SilkS`, `F.Mask`, `B.Mask`, `Edge.Cuts`. Nothing else.
5. Drill files: Excellon, millimetres, PTH and NPTH separate, map file on.
6. **Open the zip in a Gerber viewer before you order.** Check the outline is closed, the drills are all
   there, and nothing sits outside the board.
7. Name the zip with the board and the version.

Full procedure with the review list:
[buzzer](https://github.com/mepranjal7/buzzer-alarm-pcb/blob/main/hardware/gerber/README.md) ·
[sensor interface](https://github.com/mepranjal7/esp32-sensor-interface-pcb/blob/main/hardware/gerber/README.md)

## 13. Pre-release checklist

Print this and tick it for every board. If a line cannot be ticked, the board is not ready.

**Design**

- [ ] ERC passed with zero errors
- [ ] DRC passed with zero errors and zero unconnected items
- [ ] Every reference on the silkscreen
- [ ] Pin 1 marked on every IC and every header
- [ ] Polarity marked on every connector, diode and capacitor that has one
- [ ] Every footprint checked against the real part
- [ ] Layout printed at 100 % and the parts laid on the printout
- [ ] Mounting holes match the enclosure

**Files**

- [ ] Gerbers reviewed in a viewer
- [ ] Outline closed, no gap
- [ ] Drill count matches the part count
- [ ] Zip named with the version
- [ ] BOM matches the schematic
- [ ] No test point or probe left on the board by accident

**Documentation**

- [ ] README says what is done and what is not
- [ ] CHANGELOG has an entry
- [ ] Net table matches the schematic
- [ ] Drawings labelled as concept drawings, not photographs

## 14. Cost record

An empty table on purpose. It gets filled as boards are ordered. Guessed prices are worse than no prices.

| Board | Quantity | Fab | Date | Board cost | Parts cost | Total per board | Result |
| :-- | :-- | :-- | :-- | :-- | :-- | :-- | :-- |
| LED driver | — | — | — | — | — | — | not ordered |
| Buzzer alarm | — | — | — | — | — | — | not ordered |
| Sensor interface | — | — | — | — | — | — | not ordered |
| Regulator | — | — | — | — | — | — | not ordered |
| ESP32 breakout | — | — | — | — | — | — | not ordered |
| Breadboard supply | — | — | — | — | — | — | not ordered |

## 15. What I have learned

Each line is a design decision I can now explain, and the reason it is not obvious.

| Idea | What it means in practice |
| :-- | :-- |
| A trace is a resistor | 1 oz copper, 0.4 mm wide, 50 mm long is about 60 mΩ. At 1 A that is 60 mV and 60 mW. |
| A ground pour is not a shield | It is a return path. It helps because the current takes a short route, not because it blocks anything. |
| A linear regulator is a heater | The current out equals the current in. All the voltage difference becomes heat. |
| A datasheet maximum is not a design target | The 800 mA on an AMS1117 is the part's limit, not what the board can do. |
| The silkscreen is documentation | A board with no labels is a puzzle. Every pin gets a name. |
| Print at 100 % | A footprint that is 0.5 mm wrong looks fine on a screen and fails on the bench. |
| ERC catches wiring, DRC catches geometry | Neither catches a wrong value. That is what the hand calculation is for. |
| The antenna needs bare board | Copper under an ESP32 antenna detunes it. Leave 15 mm clear. |
| USB-C needs CC resistors | Without 5.1 kΩ on CC1 and CC2, a charger supplies nothing. |
| Never order before the printout | One wrong footprint costs a full order and two weeks. |

## 16. Limitations

- **No CAD files.** Not one board has a KiCad project. The designs are checked by reading, not by a tool.
- **No fabricated board.** Not one board has been made. No value in this repository has been measured; every
  number is calculated.
- **One designer, learning.** The design rules are conservative on purpose, and they are not the rules of a
  professional board house.
- **No high-speed or RF work.** Nothing here switches faster than a servo PWM. There is no controlled
  impedance, no differential pair, no EMC plan.
- **No mains work.** Every board runs from 5 V. Nothing here touches 230 V, and nothing here should.
- **Four of six boards are documented only in this README.** They have no BOM file, no net table file and no
  drawing. That is a real gap, not a design choice.

## 17. Future improvements

| Priority | Improvement | Reason |
| :-- | :-- | :-- |
| High | Capture board 1 in KiCad and finish it end to end | One complete board is worth six plans |
| High | Add a net table and BOM file for boards 1, 4, 5, 6 | They only exist in this README today |
| High | Order one board and record the cost and the result | The cost table needs real numbers |
| Medium | Add layout drawings for the four boards without one | The two big boards have them |
| Medium | Build the breadboard supply and use it | It is the board that gets daily use |
| Low | A 4 layer board with a real ground plane | Teaches stackup |
| Low | An SMD-only board with a stencil | Teaches assembly, not design |

## 18. Roadmap and license

**Now**

- [ ] Capture board 1 (LED driver) in KiCad, pass ERC and DRC
- [ ] Order it and assemble it

**Next**

- [ ] Net table and BOM files for boards 1, 4, 5 and 6
- [ ] Capture the regulator board and measure its heat

**Later**

- [ ] Buzzer alarm, sensor interface, ESP32 breakout, breadboard supply
- [ ] One 4 layer board

**Done**

- [x] Six board specifications and circuits
- [x] Component values worked by hand
- [x] Design rules and checklists
- [x] Capture and Gerber procedures

Full roadmap: [ROADMAP.md](ROADMAP.md).

Licensed under MIT — see [LICENSE](LICENSE). The designs, the drawings and the procedures are free to use.

---

<sub>Cover art is an original SVG. No board in this repository has been fabricated. Every performance number
is a calculated figure, not a measurement.</sub>
