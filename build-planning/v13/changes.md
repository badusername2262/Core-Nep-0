# What is in v13

v13 joins two designs: the **X and Y system from v11 and v12** (in the main folder) and the **base, bed frame and Z wheel plates from v9**. It uses the stock Neptune toolhead. The files for v9, v11 and v12 are unchanged.

![v13 front](core-nep-0-v13-front.png)

## The main numbers

| | |
|---|---|
| Print area | 320 x 320, stock bed |
| Z travel | 385 mm |
| X travel | -6 to 326, from stop to stop |
| Y travel | -12 to 330, from stop to stop |
| Outside size | About 610 wide, 620 deep, 731 tall, plus about 60 mm for the cable post and the cable loop above that |

## How the two halves join

| Change | Why |
|---|---|
| The four 557 legs stay whole, and the Y beams sit on top of them | v11 cut them to 517. The shorter frame leaves the stock wheel brackets about 350 to 380 mm of Z travel. Whole legs keep 385 mm, and nothing needs undoing later |
| Everything in the X and Y system sits 40 mm higher than in v11 | Follows from the legs |
| Lead screws are used whole, at 522 mm | The taller frame has room, so there is no cutting. The spare length sticks up past the top bearing and clears the head |
| Z uprights are two Neptune Y profiles, uncut | A 22 mm printed cap fills the gap to the Y beam. Print the cap to suit the real length |
| Bed sits 66 mm higher against its wheel brackets than in v9, on a taller yoke | The nozzle is 66 mm higher than in v9 |
| Front top bar is a 2040 on edge between the legs, level with the rear one | The head passes over it, and it leaves the front open |
| New bracket from the front bar to each Y beam | Ties the front corners together |
| 20 mm spacer behind the rear top bar at each motor mount | The mount's lower screw had a 20 mm air gap to the bar |

## How it differs from v12 in the main folder

The main-folder v12 has the same X and Y system as v11, with the same sizes and positions. Its change is the bed: one large printed bracket on each side replaces the extrusion bed frame. v13 was built before that arrived, and keeps the 2020 extrusion frame and the stock steel wheel plates from v9.

The v12 bed brackets are about 298 mm long, so they need a printer with a bed bigger than 256 mm, such as a stock Neptune 4 Plus. They have not been checked for strength here.

## Fixed from v11

| Change | Why |
|---|---|
| Y rails moved 27.5 mm forward | The rear motor mounts overlapped the rail ends by 2.5 mm. It also gives the extra reach at the front that a tool changer needs |
| Base, Z motor mounts, skirts, feet and brackets come from v9 | 60 of the 114 M5 holes in v11 missed the slots |
| Bed frame comes from v9 | It uses parts on hand. The v11 one needs about 1,266 mm more 2040 |
| Added: stops on X and Y, Z sync belts, screen, cable post, electronics and wiring | Not in v11 yet |

## Stock toolhead mount

![Belt clamp from behind](belt-clamp.png)

- **Plate A** bolts to the MGN12H carriage and holds both belts in toothed slots, 11 teeth on each side. Belt A pushes in from below, belt B from above. Print it standing up so the teeth come out sharp.
- **Plate B** carries the stock Neptune 4 screw pattern. Bolt the head to B on the bench, then B to A with four screws from the front. B slides 4 mm up or down to set the nozzle height.
- To change heads later, take out those four screws. Plate A and the belts stay put. A new head needs its own plate B.

## Room for a Dragon Burner and MedusaHC later

Neither is drawn, and nothing here depends on them.

- The carriages can reach about 42 mm further forward than the front stops allow now. Slide the two front stops forward to use it. That puts the nozzle about 55 mm in front of the bed, which is what MedusaHC needs. The stock head clears everything there in the model.
- The front top bar is 19 mm below the nozzle, so docks can stand above it.
- The two 560 mm CR-X profiles are used for the Y beams, so a dock beam would need another length of 2040.

## Credits

The X and Y joints, motor mounts, belt tensioners and pulley spacers are from the [Duender](https://github.com/Irbis3D/Duender) by Irbis3D, GPL version 2, brought in through v11. They are unchanged, so you can print the original files from the Duender `XY Axis MGN12H` folder instead.

## What was checked

- All 148 M5 holes that meet an extrusion line up with a slot. So do the rail screws.
- No clashes across 91 X and Y positions with the bed fully raised, through 36 bed heights, or with the head against each stop. This includes screws.
- The X and Y stops touch the carriages before anything else hits.
- Belts A and B keep the same length in every position tried, 2,205 mm each. Checked as solid ribbons at 25 head positions, they touch only their pulleys, bearings and clamp.
- Wires touch only what they connect to.
- Wheel plates and yokes clear the uprights through the full travel.
- Taller yoke: a steady 50 N push (about 5 kg) moves it less than 0.1 mm in any direction in a computer estimate.
- Every STL is a closed solid. They sit as assembled, so turn each one to suit your slicer.

**Not checked:** strength or stiffness of anything except the yoke, heat, vibration, or fit on real parts. The belt teeth in plate A have not been printed. Print plate A and one of each bracket first. Have someone qualified check the mains wiring.

## How to move the model

Select **PRINTER CONTROLS**, open Object Properties, then Custom Properties, and change X, Y or Z in mm. Press Space to play the demo. To move it by hand, delete the keyframes on PRINTER CONTROLS first. `viewer/` holds the browser version: it needs to be served, not opened as a file.

The advice on ASA or metal wheel plates, and on setting the wheels, is in `../v9/changes-from-v7.md` and still applies.
