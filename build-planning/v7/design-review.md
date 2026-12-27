# Core Nep 0: design review

Dec 26, 2026

A review of the two Blender files by the Core Nep 0 designer: **Core Nep 0** (the frame, with real part names and lengths) and **Core Nep 0 - Heavily Modified** (a full printer). I opened both in Blender 5.0, listed every object with its size and position, and rendered them. 

## Version 7 review (27 December)

Use v7 from the [Core-Nep-0 repository](https://github.com/badusername2262/Core-Nep-0) as the main design, with the fixes below made before cutting or printing. It is further along than our 365 mm model and gives more height. The sections below this one cover the two earlier files and our own model.

### What v7 does well

- **Height:** the bed can travel 385 mm, the same as a stock Plus. The Z motors sit down inside the base square, and the bed carriage is thin.
- **Belt path:** both CoreXY loops are drawn on separate levels. Every run that has to be parallel to a rail is, to within about 0.1 mm.
- **Clearance:** no solid parts clash as drawn, with the bed at mid height or fully raised, or with the head at all four corners of a 320 mm square.
- **Earlier faults fixed:** the low gantry, the left Z motor clash, the mismatched screws and the missing idler are all gone.
- **Finish:** it has corner brackets, screw supports, feet, vented skirts and an electronics bay under the deck.

### What to fix, most important first

1. **A and B motor length.** The mounts leave 40 mm for the motor body. The stock Y motors are listed as 42-48, which should mean 48 mm long, and they sit directly on the frame. Measure them. If they are 48 mm, raise the mounts, pulleys, idlers and belts by 8 mm, or move the motors outboard so they can hang lower.
2. **Four Z screws need linking.** The bed is held by two rigid MGN12 carriages and four separate screws. If one motor skips a step, the bed twists or binds. Link the screws with a closed belt.
3. **No automatic tilt correction.** The two rigid Z rails stop the bed from tilting left to right, so leave out Klipper’s `z_tilt`. Level on the three spacers, then use a bed mesh.
4. **Rear Y margin is only 5 mm.** At the back of the 320 mm print area the Y carriages have 5 mm of rail left, with 80 mm spare at the front. Move the bed about 15 mm forward once the real nozzle position is measured.
5. **More rails to buy.** It needs five 450 mm MGN12 rails instead of three, because the two Z rails replace the stock V-wheel carriages.
6. **One mainboard is probably enough.** A stock Z output already drives two motors, so four Z motors can use the Z and E1 outputs. Joining two Neptune boards into one Klipper setup is unproven.
7. **Check the 2040 supply.** On top of the frame, v7 needs one 560, two 497, two 310 and two 323 mm lengths. The two CR-X pieces cover the 560 and one 497. The four bed beams could be 2020 instead, cut from the two 540 mm X profiles and two 440 mm top beams.

The toolhead, bed, PSU and boards are still placeholder boxes, so measure the real parts before printing any mounts. Have someone qualified check the mains wiring in the under-deck bay.

## Short version

His frame is better than the one I drew, and I recommend switching to it. It’s a closed cube built almost entirely from donor extrusions, with exact lengths, and it doesn’t have the width problem my side-wall layout ran into. His printer design is a Voron Trident-style machine: proven printable parts, three independent Z motors and a Stealthburner head. It’s a strong direction. As drawn it has a few fixable problems, the biggest being that the XY gantry sits about 140 mm below the top of the frame, which costs most of the Z height.

My recommendation: **his cube frame, with the XY gantry moved up to the top, his Voron-style XY parts, and the stock Neptune Z hardware for v1.** His tri-Z and the Stealthburner head come in v2.

## What file 1 (Core Nep 0) tells us

These are his measured part lengths. They’re more exact than our tape-measure numbers, so I’ll use them:

| Part (his name) | Qty | Length | Our rough number |
| --- | --- | --- | --- |
| 2040 gantry Z leg | 4 | **557 mm** | 580 (ours probably included the top plates) |
| 4040 base frame | 4 | **485 mm** | 488 |
| 2040 Y-axis rail, original | 4 | **495 mm** | 500 |
| 2040 Y-axis rail, cut down | 4 | **485 mm** | none |

The frame is a cube of donor parts only. The four 4040 base profiles from both bases make the bottom square, the four Z uprights are the corner posts, and the four 2040 Y profiles, cut from 495 to 485, make the top square. About 485 x 485 outside, 557 tall plus the top.

**Why this is better than my side-wall layout:**

- **It’s closed on all four sides,** so it resists racking in both X and Y. My layout had an open front and back that needed braces.
- **It needs no extra width.** My layout stood the gantries as walls and ended up too narrow for the head (only 440 mm wide), so I had to add a wider base. A cube with corner posts has about 405 mm clear inside, which his design shows is enough for a compact Voron-style gantry.
- **It uses the four 4040 base rails,** which are the heaviest and stiffest donor parts. My layout left one printer’s base unused.
- **There are no extrusions to buy** if you also use the leftover stock profiles (see the cut list below).

## What file 2 (Heavily Modified) is

92 objects. It’s essentially a Voron Trident layout fitted into his cube:

- **Frame:** 2040 base (485 x 400), four 2040 legs at 557, 2040 x 495 top side rails, and 2020 x 405 crossbars front and rear at two heights (z 410 and z 557), joined with 22 corner brackets.
- **XY (CoreXY):** Voron-style A and B drive frames on the left corners, idlers and a tensioner on the right, MGN9 rails (about 362 mm) on the front and rear crossbars, and a 2020 x 400 X beam carrying an MGN12 rail (about 366 mm) on its side, with V2/Trident MGN12 XY joints.
- **Toolhead:** Stealthburner with a Revo hotend.
- **Z:** three independent motors (two on the right, one on the left middle), each with an 8 mm lead screw and a 12 mm guide rod. That’s a Trident-style three-point bed, which levels itself in both directions.
- **Bed:** a 330 x 330 plate (the stock Plus bed size) on a thin carrier plate.

## Feedback on the Heavily Modified design

Good calls:

- **Voron parts are proven.** The A/B drives, XY joints and Stealthburner are tested, have free STLs, and have well-known Klipper configs. That is far less risk than parts I design from scratch.
- **Three independent Z motors** level the bed properly in both directions with `z_tilt`. That beats our two belt-linked pairs, which only correct side-to-side tilt.
- **The XY travel fits the bed.** The MGN12 rail gives about 321 mm in one direction, and the MGN9 rails about 322 mm in the other, which matches the 320 print area.

Things to fix, most important first:

1. **The gantry is too low.** The XY rails sit at about z 410, but the frame goes to z 577. The nozzle ends up near z 370, and the bed can’t go much below z 130 because of the Z motors and couplers, so there’s only **about 240 mm of Z travel**. A stock Plus has 385. He already has corner brackets at z 537 and 557. Moving the gantry up to about z 540 should give **about 370 mm**.
2. **The left Z motor clashes with the base rail.** It sits about 10 mm into the left 2040 base profile (x -475 to -434 against a rail that ends at -465). Raise it onto a bracket or move it inward.
3. **The lead screws don’t match.** They’re 369 mm and 298 mm, and the rods 390 mm and 313 mm. The stock screws are 522 mm, so they’d need cutting to one length that suits the final gantry height (about 450 mm if it moves up).
4. **Bought parts the stock printers don’t have:** three 12 mm guide rods with bearings, and a Stealthburner needs a new hotend such as the Revo (about AU$150 or more). The stock Neptune Z rides on V-wheels on the 2040 uprights, so it needs no rods at all.
5. **The ZNP-K1 board has only five drivers.** A and B plus the extruder leave two for Z, so three independent Z motors need one more driver, such as a small USB Klipper board (about AU$40).
6. **The bed is about 20 mm off centre in X.** The nozzle reaches about x -348 to -26, but the bed spans -370 to -40. Shift the bed about 20 mm towards the idler side, or shift the rails.
7. **Unfinished bits:** the right-front idler is missing (only the rear one is drawn), and one tensioner sits about 90 mm outside the frame. The thin 265 x 255 x 3.7 carrier plate would flex under a 330 bed, so use a 2020 frame or 6 mm plate.
8. **The MGN9 rails on 2020 crossbars** are fine for this size (Trident uses MGN9), but they’re lighter than MGN12. If you’re buying anyway, MGN12 on the front and rear costs little more.

## Cut list: his frame from donor parts only

| Use | From | Qty | Cut to |
| --- | --- | --- | --- |
| Base square | 4040 base profiles (both printers) | 4 | 485 (as is) |
| Corner posts | 2040 Z uprights | 4 | 557 (as is) |
| Top square | 2040 Y profiles | 4 | 485 (cut 10 mm) |
| XY crossbars, front and rear | 2020 X profiles (540) | 2 | 405 |
| Side mid-bars | 2020 top beams (440) | 2 | 405 or as is |
| X beam | The spare 2020 x 415 | 1 | 400 |
| Spare stiffeners | The 2020 x 470 | 2 | 405 |
| Spare | CR-X 2040 x 560 | 2 | for braces or an enclosure |

## The plan I recommend

1. **Frame:** his cube from file 1, with the XY gantry moved to the top (about z 540).
2. **XY:** his Voron-style A/B drives, idlers and XY joints, on MGN12 (or his MGN9) rails, with the two matched 42-48 motors from the old Y axes as A and B.
3. **Z for v1:** the stock Neptune setup. Four uprights, four stock Z carriages on V-wheels, four 522 mm screws (cut to length) and four stock 42-34 motors, paired left and right as stock. No rods or extra drivers to buy.
4. **Toolhead for v1:** the stock Plus head on a printed adapter to the MGN12 carriage. Stealthburner with a new hotend in v2.
5. **v2:** go to his three-point Z (or four independent motors) with one extra driver board, plus the Stealthburner.

Why keep stock Z and the stock head for v1: they work today and cost nothing. They let you get the CoreXY motion printing first, and changing one system at a time makes faults easier to find.

## v1 as modelled

We chose the cube with stock Z for v1, and the 365 mm 3D model (`../earlier-365mm-model/`) now shows it. Where these numbers differ from the sections above, use these:

- **Frame:** about 565 x 525 mm outside, on 557 mm legs, because the legs stand outside the 485 mm squares.
- **Z travel:** about 365 mm with the three height changes below, or about 280 mm without them.
- **Z screws:** cut from 522 to about 431 mm to clear the top square. Cut them only after a dry fit.
- **X beam:** about 529 mm, which can come from a stock 540 mm X profile. The spare 415 mm piece is too short for this layout.
- **Y rails:** two MGN12 rails, 485 mm long, on top of the side profiles. The 405 mm crossbars are not needed.

Each axis was checked for collisions over its full travel, one at a time, and passes. Belts, corner brackets and wiring are not modelled yet.

## Getting more Z height

Three changes take the modelled Z travel from 280 to 365 mm, using parts already on hand:

| Change | Gain | Parts |
| --- | --- | --- |
| Cap rails: a 2040 on edge across the leg tops on each side, carrying the Y rails | 40 mm | Two CR-X 2040s, cut from 560 to 525 |
| Let the bed drop closer to the Z motors | 25 mm | None |
| Mount the bed braces flush with the bottom of the carrier rails | 20 mm | None |

The front and rear top bars must lie flat, or the Z carriages hit them near the top.

To go taller still, replace the four 557 mm legs with 650 mm ones. By the same arithmetic that gives about 455 mm, and the 522 mm screws would not need cutting. This has not been modelled, and a taller frame needs more bracing.

## Questions for him

- Is 557 the bare extrusion length, or does it include the end plates?

  **Answer:** bare extrusion length.
- Did he plan for the bases’ 4040s to keep their stock end caps and bolt holes?

  **Answer:** no end caps. They can be added later.
- Does he want the Stealthburner from day one? It decides the hotend budget.
