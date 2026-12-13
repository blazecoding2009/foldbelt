# Foldbelt planning document

Work in progress. This will describe what the printer does and how it goes together.

## What it is

A small belt printer with a 180 mm print width. The gantry is tilted at 45 degrees over a conveyor belt and folds flat for transport.

## Main assemblies

**Base and conveyor.** 2020 extrusion base carrying two rollers and the belt. A Bambu A1 mini heated bed is fixed under the top run of the belt with a smooth steel plate on top as the sliding surface. The drive roller is geared down from a NEMA 17.

**Gantry.** CoreXY with both motors at the gantry base near the hinge. One linear rail on the crossbar, two on the tilted axis.

**Hinge and brace.** Printed hinge blocks at the pivot, a bolted brace on each side, and a hard stop at exactly 45 degrees so the angle repeats after every unfold.

**Toolhead.** Bambu Lab A1 hotend with the A1 hotend heating assembly. The hotend is tilted 22.5 degrees from the layer normal, halfway between square to the layers and straight down onto the belt, and runs without the silicone sock (or with its bottom trimmed). The A1 heater is not round, so the mount holds it rotated to its narrowest side profile.

Checked against CAD (jerrymk's A1 heater assembly model on MakerWorld): at 22.5 degrees it clears both the belt and the printed part by about 0.8 mm with the sock on, and an estimated 1 mm or more without it. Mounted square to the layers, the sock sits about 0.4 mm below the nozzle tip, so that orientation is out.

Ruled out:
- Trianglelab CHC Pro with its stock Volcano nozzle: heater sits about 1.9 mm below the nozzle tip when square to the layers, and only about 0.6 mm clear at 22.5 degrees.
- Peopoly Lancer long: fits well, but costs about US$65.

**Electronics.** Four-driver controller running Klipper, plus a custom USB toolhead board (extruder driver, hotend heater switch, thermistor input, fans, accelerometer).

## Open questions

- Which belt to design around (width and loop length)
- A1 mini bed heater resistance and thermistor type
- Power supply size
- A1 heater thermistor type for Klipper
- Re-crimping the A1 heater's Bambu connector for the toolhead board
- Part-cooling duct clearance near the nozzle at the 22.5 degree tilt
