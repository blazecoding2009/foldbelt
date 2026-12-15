  Made by: @blazecoding2009

  Repository link: https://github.com/blazecoding2009/foldbelt

  Total hours so far: 10.25

- [✔] I have a 3D printer or will be getting one before March 21st

# December 13th (Day 1)

## Picking the Printer

### Approximate Hours: 1

I went through a bunch of directions before landing on anything. The three I liked most were a belt printer, a fold-flat inverted printer, and a printer with a rotary fourth axis. The rotary one was the most interesting, but slicer support for it is thin and getting a clean Benchy off a rotating mandrel sounded painful. In the end I went with a basic folding belt printer, since it borrows the best part of the fold-flat idea (I can carry it around) and a belt printer is something I'd actually use, because it can print the same part over and over without me clearing the bed.

The plan right now:

- 180 mm print width, about 150 mm of tilted height, and the length is only limited by the belt
- Reusing a Bambu A1 mini heated bed fixed under the top run of the belt, with a smooth plate on top for the belt to slide on
- CoreXY gantry at 45 degrees, hinged at the base so it folds flat over the belt for transport, with a bolted brace and a hard stop so the angle comes back the same every time
- Klipper firmware
- My custom PCB will be a USB toolhead board, so only one power pair and one USB cable have to cross the hinge

I set up the repo with a README, a planning doc and a BOM.

## The Belt

### Approximate Hours: 1

Buying a ready-made belt like the one on the CR-30 costs way too much for this budget, so I'm making my own out of Kapton (polyimide) film from AliExpress on a shorter loop of about 700 mm. I spent a while comparing film thicknesses and widths and the shipping between stores, since some of the cheaper listings had shipping that cancelled out the savings.

## Hotend

### Approximate Hours: 2

On a belt printer the nozzle has to reach down past the heater block onto a layer that sits at 45 degrees, so the shape of the hotend matters a lot more than usual. I started with a Trianglelab CHC Pro with its stock Volcano nozzle. Once I checked it in CAD, the heater hung about 1.9 mm below the nozzle tip when mounted square to the layers, so it would drag straight through the print. Even tilted it only cleared by about 0.6 mm.

I switched to the Bambu A1 hotend with the A1 heating assembly, because its tip is much pointier. I tilted it 22.5 degrees from the layer normal, which is halfway between square to the layers and pointing straight down at the belt. At that angle it clears both the belt and the printed part by about 0.8 mm with the silicone sock on, and a bit more with the bottom of the sock trimmed. Mounted square to the layers the sock sits 0.4 mm below the tip, so that orientation is out. The A1 heater also isn't round, so the mount has to hold it rotated to its narrowest side. I also looked at the Peopoly Lancer long, which is what Breaky Belt used, and it fits really well, but it's about US$65, which is too much for one part.

TODO: figure out the A1 heater thermistor type for Klipper, and re-crimp the Bambu connector for my toolhead board.

# December 14th (Day 2)

## Layout and Frame

### Approximate Hours: 1.25

I started the CAD in Onshape with a side-view layout sketch of the whole base: the belt path, the rollers, the drive motor and pulleys, the Mean Well LRS-350-24 power supply, a Raspberry Pi 4, and the controller (still deciding between a BTT SKR Pico and a Mellow Fly Micro4). The point was to make sure all of the electronics actually fit under the belt before I modelled anything solid. They do, but only because I angled the drive motor to keep the printer short.

The frame is two stacked levels of 2020 extrusion. A bottom rail carries the electronics, and a top rail above it carries the rollers, belt and bed. I modelled it with the Beams feature, which comes with the whole 80/20 profile library, so the extrusions are real profiles instead of plain blocks.

<img width="500" alt="image" src="docs/images/frame.jpg" />

## Rollers and Bearings

### Approximate Hours: 2

The rollers spin on 5/16 in steel rod in 608 bearings. I originally wanted 3/8 in rod, but the store had 5/16 in (0.313 in) bar, so I went with that. The bearings sit in plates that bolt to the outside of the top rails through slotted holes, so the belt can be tensioned. My first plates were way too thick, so I shortened the cross extrusions until the plates could be 1/4 in max. The rod ends are flush with the bearings, and I'll tap each end and hold the rod in with a flat washer and a screw so it can't walk out.

<img width="500" alt="image" src="docs/images/plates-and-shafts.jpg" />

I'm 3D printing the rollers instead of buying tube, as multi-material prints with a PETG core and a TPU skin for grip. The core has a web in the middle that flares out at 45 degrees to the shell so the middle is supported, and the ends are 45 degree cones, so each roller prints standing up without any supports (it'll need a brim though). The TPU is 0.3 mm thicker over the middle 120 mm, which crowns the roller and should keep the belt tracking in the centre. Each roller locks to its rod with an M3 set screw in a heat-set insert at each end.

<img width="500" alt="image" src="docs/images/printed-rollers.jpg" />

## Belt Drive

### Approximate Hours: 1

Instead of putting a pulley on the end of the drive shaft, I put the drive in the middle of the drive roller, the way another Infill printer did it. I cut a 40 tooth GT2 pulley groove right into the middle of the drive roller, and a NEMA 17 with a 20 tooth pulley sits inside the belt loop under the bed and drives it 2:1 through a closed GT2-188 belt. That keeps the whole drive inside the frame, so nothing sticks out the side. The motor model is placed and rotated so its shaft runs along the roller axis.

<img width="500" alt="image" src="docs/images/drive-motor.jpg" />

One thing I'm worried about is heat. The bed can get up to 80 C and the motor sits right under it, so I'll probably need some insulation under the bed.

TODO: motor bracket with tension slots, the crossbar that holds it, and the actual belt loop. Also check clearances between the motor, the small roller, the bed and the bottom run of the belt.

## Assembly and Pulley

### Approximate Hours: 0.5

I made a new assembly called Foldbelt Base with all the frame extrusions fixed together and the four roller plates mated to the frame. I also moved the motor slightly so the centre distance works with the 188 mm timing belt, and added a real 20 tooth pulley model centred on the roller groove.

TODO: roller rotation mates, belt, pulley mate, motor bracket, and then the 45 degree gantry.

# December 15th (Day 3)

## Gantry Layout

### Approximate Hours: 1.5 (estimated)

I started working on the 45 degree CoreXY gantry with a side-view layout sketch in Onshape. Since the belt moves towards the drive roller, I put the nozzle about 20 mm from the start of the heated bed so the part has most of the bed to travel across before it comes off. I gave the gantry 150 mm of travel along the tilted axis and left some extra room at either end for the carriages, motors and idlers, bringing the total extrusion length to 250 mm.

The tricky part was figuring out where to put the hinge. I originally wanted it right above the frame, but when I folded the gantry flat, the hotend ended up going through the belt. I ended up raising the pivot and letting the extrusions extend past it so the nozzle can still reach the bed when unfolded. With the current 110 mm toolhead offset, that gives me 8 mm of clearance above the belt when folded.

<img width="500" alt="image" src="docs/images/gantry-layout.png" />

I also realised that the toolhead needs to be parked at the top of the gantry before folding, otherwise the nozzle will hit the smaller roller on the way down. I'll probably make a Klipper macro for that.

TODO: model the gantry extrusions, linear rails, hinge blocks and braces, and double-check the folding clearance once the actual toolhead is mounted.

Sources:
- Hack Club Infill getting started: https://uk.infill.hackclub.com/overview/getting-started/
- jerrymk's A1 heater assembly model on MakerWorld (used for the hotend clearance checks)
- Breaky Belt (Peopoly Lancer long hotend reference)
