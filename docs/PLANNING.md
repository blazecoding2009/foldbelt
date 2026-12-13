# Foldbelt planning document

Work in progress. This will describe what the printer does and how it goes together.

## What it is

A small belt printer with a 180 mm print width. The gantry is tilted at 45 degrees over a conveyor belt and folds flat for transport.

## Main assemblies

**Base and conveyor.** 2020 extrusion base carrying two rollers and the belt. A Bambu A1 mini heated bed is fixed under the top run of the belt with a smooth steel plate on top as the sliding surface. The drive roller is geared down from a NEMA 17.

**Gantry.** CoreXY with both motors at the gantry base near the hinge. One linear rail on the crossbar, two on the tilted axis.

**Hinge and brace.** Printed hinge blocks at the pivot, a bolted brace on each side, and a hard stop at exactly 45 degrees so the angle repeats after every unfold.

**Toolhead.** Slim hotend or long nozzle so the nozzle reaches the belt before the heater block does.

**Electronics.** Four-driver controller running Klipper, plus a custom USB toolhead board (extruder driver, hotend heater switch, thermistor input, fans, accelerometer).

## Open questions

- Which belt to design around (width and loop length)
- A1 mini bed heater resistance and thermistor type
- Hotend choice
- Power supply size
