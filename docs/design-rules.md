# Design rules — PCB Design Learning Lab

One rule set for all six boards. The values are chosen to survive a cheap fab and a home etch, not to be the
tightest possible.

## Why these values

| Rule | Chosen value | Fab minimum | Home etch minimum |
| :-- | :-- | :-- | :-- |
| Trace width | 0.4 mm | 0.1 mm | 0.3 mm |
| Clearance | 0.3 mm | 0.1 mm | 0.3 mm |
| Annular ring | 0.15 mm | 0.05 mm | 0.1 mm |
| Via | 0.6 / 0.3 mm | 0.3 / 0.15 mm | not possible |
| Copper to edge | 0.3 mm | 0.2 mm | 0.5 mm |
| Silkscreen text | 1.0 mm | — | — |

Every value is at or above the limit of a toner-transfer etch, so one design can be made either way. A via is
the one thing that cannot be done at home, which is why the simplest boards are single layer with no vias.

## Trace width by current

1 oz copper is 35 µm thick. A 10 °C rise is the usual target.

| Current | Minimum width, 10 °C rise | What this lab uses |
| :-- | :-- | :-- |
| 100 mA | 0.15 mm | 0.4 mm |
| 500 mA | 0.45 mm | 0.8 mm |
| 1 A | 0.75 mm | 1.0 mm |
| 2 A | 1.30 mm | 1.2 mm plus a pour |

The lab uses wider traces than the table needs because the boards have the space, and a wide trace is harder
to break during an etch or a rework.

## Clearance by net

| Net kind | Clearance | Reason |
| :-- | :-- | :-- |
| Default | 0.3 mm | Etch tolerance |
| Power | 0.4 mm | A short across a rail is worse than a short on a signal |
| Analog | 0.4 mm, and no parallel run with a switching net | Reduces coupling |
| Mains | not used in this lab | — |

## Placement order

This order never changes, because each step constrains the next.

1. **Connectors** at the board edge, with the cable route in mind. A connector that needs the cable to bend
   inside the box is a bad placement.
2. **Mounting holes** next, at the corners, 3 mm from the edge for an M3 screw head.
3. **Tall parts** next: regulators, terminal blocks, electrolytic capacitors. Tall parts must not block a
   screwdriver.
4. **ICs**, close to what they serve. A regulator goes near its input connector, not near its output.
5. **Passives**, next to their IC pin. A decoupling capacitor 10 mm away does nothing.
6. **Silkscreen** last, and read it at 100 % on a printout.

## Ground

| Board size | Ground method |
| :-- | :-- |
| Under 30 x 30 mm, single layer | A wide trace along the edge is enough |
| 2 layer, any size | Pour on both layers, stitched with vias |
| Any board with an antenna | Pour, with a keep-out under the antenna |

Stitching vias go every 5 mm along the pour edge, plus four near any connector that carries more than
300 mA.

**A pour is a return path, not magic.** If a signal's return current has to cross a gap in the pour, the
signal is worse off than with a plain trace.

## Thermal

| Part | Dissipation | Needs |
| :-- | :-- | :-- |
| 0805 resistor | under 0.1 W | nothing |
| SOT-223 regulator | under 0.5 W | 1 cm² copper on the tab |
| SOT-223 regulator | 0.5–1.0 W | 2 cm² copper, and expect 60 °C rise |
| TO-92 transistor | under 0.1 W | nothing |

A linear regulator is the only part in this lab that gets hot. Every board with one carries a copper pad
under the tab, and every README states the current at which it stops being a good idea.

## Silkscreen rules

- Every reference designator, 1.0 mm text, not on a pad.
- Pin 1 marked on every IC and every header, with a dot, a square pad or a bar.
- Every connector pin labelled with its function, not just its number: `SDA`, `5V`, `GND`.
- Polarity on every diode, LED, electrolytic capacitor and connector that has one.
- The board name and the version, so a board on a bench can be identified.
- No joke text. It costs area and it dates the board.

## What not to do

| Bad habit | Why it hurts |
| :-- | :-- |
| Autorouter on a first board | It makes routes that pass DRC and fail on a bench |
| 0.15 mm traces because the fab allows it | One etch error and the trace is gone |
| Silkscreen on a pad | The pad does not take solder |
| A via in a pad | Solder wicks through and leaves a void |
| Copper under an antenna | The radio range drops and nobody knows why |
| A footprint from a library without checking the datasheet | The single most expensive mistake |
| Ordering before printing at 100 % | Same cost, two weeks lost |

## Per-board rules

| Board | Extra rule |
| :-- | :-- |
| LED driver | Put the LED at the board edge so the light is not blocked |
| Buzzer alarm | Buzzer current path 1.0 mm; flyback diode within 10 mm of the buzzer |
| Sensor interface | Servo ground returns to the input connector, not through the DevKit |
| Regulator | 1 cm² copper under the tab; capacitors within 5 mm of the pins |
| ESP32 breakout | 15 mm antenna keep-out, no copper on either layer |
| Breadboard supply | 5.1 kΩ on USB-C CC1 and CC2; power LEDs at 3 mA |
