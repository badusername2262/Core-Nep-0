# What changed from v7 to v9

v9 is v8 with the bed guided by the stock Neptune V-wheel brackets instead of rails. **The rail version is still in `../v8/`.**

## v9: Z axis on V-wheels

![Z wheel bracket](z-wheel-bracket.png)

| Change | Why |
|---|---|
| Each side of the bed runs on one stock Neptune Z bracket: two steel plates and three wheels | Free, already the right shape for 2040, and it replaces two MGN12 rails |
| Z uprights are 2040 x 497, wide side to the front | The stock brackets grip 40 mm. They will not fit a 2020 |
| Uprights bolt through the base and top bar, end on, like the stock gantry | Reuses the stock M5 x 45 and M5 x 25 screws. The eight printed upright brackets are gone |
| New printed yoke on each side joins the wheel axles to the bed | The only new printed parts. It fits around the steel plates |
| Front top bar is an uncut 2020 x 470 | Frees a 2040 for the second upright. The brackets hold it, with 7.5 mm spare at each end |

Z travel is still 385 mm. The wheel brackets stop 7.9 mm short of the base and the top bar, and stick out 22 mm past each side of the frame. The bed frame, four lead screws, Z motors and sync belts are as in v8.

### Printed ASA or metal?

**Keep the plates that hold the wheels in metal. Print the yoke in ASA.**

- The four lead screws carry the bed. The wheel brackets only guide it, so the loads are small.
- The wheels are squeezed onto the upright all the time. Plastic slowly gives under a constant squeeze, and the wheels then work loose. Steel is about 85 times stiffer than ASA, aluminium about 29 times.
- A printed ASA plate would need to be about 8 to 10 mm thick, with longer bolts, and would still need the wheels re-tightened now and then. It would do as a stopgap.
- Heat is not the problem. ASA softens at about 100 C ([Polymaker data](https://wiki.polymaker.com/polymaker-products/more-about-our-products/documents/technical-data-sheets/abs-asa/polylite-tm-asa)), and these parts sit outside the bed edge. Use ASA rather than PLA or PETG.
- The yoke is a thick box held at all three axles. In a computer estimate, a steady 50 N push (about 5 kg) moved it less than 0.1 mm in any direction. That estimate used about a third of ASA's data-sheet stiffness, to allow for infill and slow creep. Print it with 5 walls and 60% infill.

### Why not the Duender wheel brackets?

They fit 2020, and v9 does not need them because the stock ones work. The Duender design also puts its wheels on a metal plate: its notes ask for 3 mm aluminium, and say printed plates lose a lot of stiffness. Its wheels are 34 mm apart in height, against 72 mm on the stock bracket, so the stock one should hold the bed level better. If you do go back to 2020 uprights, cut the Duender plate from 3 mm aluminium.

`z-wheel-plate-flat-copy.dxf` is a flat copy of the stock plate, for cutting from 2.5 mm steel or 3 mm aluminium if one is damaged. Compare it with a real plate first.

### Setting the wheels

Bolt the pair of wheels on first. Turn the two eccentric nuts on the single wheel together, until you can just turn each wheel by hand but it does not slip freely. Then tighten the axle. Do this before fitting the lead screws.

# From v7 to v8

`Core_Nep_0_v9.blend` started as an edited copy of `Core_Nep_0_v7.blend`. Object names are kept where the part is the same. New parts are in their own collections.

## How to move it

Select **PRINTER CONTROLS**, open Object Properties, then Custom Properties, and change X, Y or Z in mm. Press Space to play the demo. To move it by hand, delete the keyframes on PRINTER CONTROLS first. `viewer/` holds the browser version: it needs to be served, not opened as a file.

## Changes

| Change | Why |
|---|---|
| Moved 64 screw holes or brackets onto the slots | On 2040 and 4040 the slots sit 10 mm either side of the centreline. In v7, 64 of 120 M5 holes landed on the solid web between them |
| Y rails and carriages moved 10 mm inward | Same reason: the rail screws had no slot under them |
| Z uprights changed from 2040 to 2020 | For the Z rails. **Replaced in v9** |
| A and B motors, pulleys, idlers and belts raised 8 mm | Room for 48 mm motors |
| XY joint base redrawn with four M3 bolts through the beam into each carriage | The v7 holes did not reach the carriage |
| Z carriage bracket holes set to 20 x 20 mm | For the Z rails. **Replaced in v9** |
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

## What was checked in v9

- All 128 M5 mounting holes that meet an extrusion now line up with a slot.
- No clashes across the X and Y travel with the bed fully raised, or through the full 385 mm of Z travel. This includes screws. The checks used 91 X and Y positions and 36 Z heights.
- The A and B belts keep the same length in every position tried: 2,089 mm for A and 2,086 mm for B.
- Both belts were checked as solid ribbons at 25 head positions, and touch no bracket, post or motor. Wires only touch what they connect to, except the A and B motor cables, which brush their own mounts. The moving cables were checked at 8 to 9 positions.
- The wheels sit in the slots of the 2040 uprights, and no plate or yoke touches the uprights.
- The hard stops touch the carriages before anything else hits.
- Every STL is a closed solid. They sit as assembled, so turn each one to suit your slicer.

The head shape and wire routes are stand-ins. Sizes and sources are in `measurements.md`. Have someone qualified check the mains wiring.

The only strength check is the estimate for the Z wheel yoke above. Not checked: strength and stiffness of anything else, heat, or fit on real parts. Print one of each bracket and test it before printing the rest.
