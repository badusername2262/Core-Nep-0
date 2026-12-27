# What changed from v7 to v8

`Core_Nep_0_v8.blend` is an edited copy of `Core_Nep_0_v7.blend`. Object names are kept where the part is the same. New parts are in their own collections.

## How to move it

Select **PRINTER CONTROLS**, open Object Properties, then Custom Properties, and change X, Y or Z in mm. Press Space to play the demo. To move it by hand, delete the keyframes on PRINTER CONTROLS first. `viewer/` holds the browser version: it needs to be served, not opened as a file.

## Changes

| Change | Why |
|---|---|
| Moved 64 screw holes or brackets onto the slots | On 2040 and 4040 the slots sit 10 mm either side of the centreline. In v7, 64 of 120 M5 holes landed on the solid web between them |
| Y rails and carriages moved 10 mm inward | Same reason: the rail screws had no slot under them |
| Z uprights changed from 2040 to 2020 | Puts a slot behind the Z rails, and uses donor parts. 2040 turned narrow side to the bed also fits, see the hidden option collection |
| A and B motors, pulleys, idlers and belts raised 8 mm | Room for 48 mm motors |
| XY joint base redrawn with four M3 bolts through the beam into each carriage | The v7 holes did not reach the carriage |
| Z carriage bracket holes set to 20 x 20 mm | That is the MGN12H pattern |
| Bed frame changed to 2020, and the bed moved 20 mm forward | Uses donor parts, and gives room at the back |
| Closed belt and tensioner added on each side for the Z screws | Keeps the front and rear screws together |
| Z tension idler moved inside its belt loop | It could not tighten the belt where it was. It now takes loops of about 522 to 530 mm |
| Screw pockets in the XY joints opened to the top | A screw head could not reach its hole past the idler post |
| Added: screen bracket, board carrier, cable post, deck cable holes, mains inlet cutout | Needed to fit the electronics and wiring |
| Hard stops added on X and Y | Stops the head hitting the Z screw supports, and the carriages leaving the rails |
| X rail centred, second mainboard removed | The rail was 2.5 mm off centre. One board is enough |

## Second round, after finding real sizes online

| Change | Why |
|---|---|
| Front top bar lowered 48 mm, with taller idler towers | The real head reaches about 58 mm in front of the nozzle. It would have hit the bar before the first 15 mm of the bed |
| Rear right idler moved back 3.5 mm, and the motor pulleys shown hub down | The Neptune motors have 20 mm shafts. The upper pulley, on motor B, only had 1.4 mm of shaft in it. Now its hub grips the shaft, and belt A clears the hub |
| Cable post moved forward | It stood in the path of both rear belts. The first v8 check missed this |
| New two-part head mount | Plate A bolts to the X carriage. Plate B uses the stock Neptune 4 hole pattern, so the head bolts to B on the bench, then B bolts to A from the front |
| Bed held by its four corner screws, 256 x 265 mm apart | Matches the stock bed holes. The other four holes stay free |
| Z belt tensioners moved 25 mm forward and shortened, X stops moved in | Keeps the wider head clear. X travel is now -3 to 323 |
| Power supply 30 mm thick instead of 50, bed power board added, board holes corrected | Published sizes |

## What was checked

- All 138 M5 mounting holes that meet an extrusion now line up with a slot.
- No clashes across the X and Y travel with the bed fully raised, or through the full 385 mm of Z travel. This includes screws. The checks used 91 X and Y positions and 36 Z heights.
- The A and B belts keep the same length in every position tried: 2,089 mm for A and 2,086 mm for B.
- Both belts were checked as solid ribbons at 25 head positions, and touch no bracket, post or motor. Wires only touch what they connect to, except the A and B motor cables, which brush their own mounts. The moving cables were checked at 8 to 9 positions.
- The hard stops touch the carriages before anything else hits.
- Every STL is a closed solid. They sit as assembled, so turn each one to suit your slicer.

The head shape and wire routes are stand-ins. Sizes and sources are in `measurements.md`. Have someone qualified check the mains wiring.

Not checked: strength, stiffness, heat, or fit on real parts. Print one of each bracket and test it before printing the rest.
