# Neptune 4 Plus CoreXY: deep dive and build plan

Dec 24, 2026

This goes deeper than the feasibility doc and the 55-step build page. It challenges the chosen design, brainstorms alternatives, and turns the best ideas into a firmer plan. The figures come from a full 3D model of the chosen layout (link below) and from the other builds we found. Every dimension in the model is an estimate until the donor parts are measured (see the measurement sheet at the end).


## The biggest finding: size

With the stock Plus bed (about 320 x 320 mm), the converted printer prints about **330 x 320 x 360 mm**. That is roughly the same as a stock Neptune 4 Plus (320 x 320 x 385). The Facebook builds reached 400 to 430 mm because they used Neptune 4 **Max** parts with 420 mm beds.

So with two Plus printers, the conversion buys you speed, print quality, rigidity, a fixed bed (no Y-axis bed slinging) and a spare toolhead. It does not buy you size unless you buy a bigger bed. That choice changes the frame width, so it has to be made before any extrusion is cut:

- **Stock 320 bed (v1):** cheapest. All the Z hardware and the 24 V bed are reused. Frame about 532 x 590 mm footprint, about 750 mm tall.
- **400 x 400 bed:** about +70 mm on frame width and depth, longer XY rails and belts, a new bed plate and heater (a 400 mm bed is normally a mains silicone heater with an SSR and a thermal fuse), longer cables. Roughly US$120 to 200 extra.
- **Middle path:** build the frame wide enough for 400 now, run the stock 320 bed first, and swap the bed later. This costs about US$30 extra in longer extrusion and rails.

My recommendation is the middle path, because cutting the frame twice is the expensive mistake.

## What the 3D model shows

- The layout fits: two stock gantry U-frames as side walls on printer A’s base, four stock Z screws carrying the bed carrier, a CoreXY gantry on MGN12 rails on the side top bars, A/B motors at the rear corners, idlers at the front.
- Nothing collides at the modelled positions, and the head reaches X ±165 and Y about ±160 over the bed. The bed travels about 360 mm in Z.
- The modelled machine is about 51 kg of solid parts, which overstates the real weight because extrusions and prints are not solid. Expect 25 to 30 kg.
- Moving mass on Y is about 1.5 kg (beam 465 g, X-ends and carriages about 340 g, stock head about 650 g). The stock head is the heaviest single item, so it is the first thing to lighten if you want high accelerations.
- The stock Z motors only need about 70 N to lift the bed assembly, which is well inside what they do now.
- The diagonal rear braces sit close to the base rails, so check their feet against the real base before drilling.

## Brainstorm: options for each part of the machine

### Frame layout

| Option | What it is | For | Against |
| --- | --- | --- | --- |
| **Side walls chosen** | Both stock U-frames stand as left and right walls on base A | Reuses the most stock metal, keeps the stock Z, proven on a similar build | Wall height is set by the donor uprights. The front and rear are open, so the frame needs bracing |
| Hephaestus cage | Stock base, new 2020/4040 cage over it | Published config and STLs (sized for the Max) | More bought extrusion, less reuse |
| Duender-style cube | All-new frame, donors give electronics and motion parts only | Square, stiff, any size you like, and you know the build from the other project | Most cost and cutting. The donor frames become scrap |

Verdict: keep the side-wall layout, but add a closed top rectangle (front and rear crossbars, already in the model) and diagonal braces or corner plates at the rear. That should close most of the gap to a cube.

### XY motion

- **MGN12 rails on the top bars (chosen):** stiff, simple, about US$60 to 90 for three rails. They need a flat mounting face, so check the top bars with a straight edge.
- **V-wheels on the stock extrusion:** almost free because it reuses the donor wheels and eccentric nuts, but it is sloppier at speed. A good fallback if the budget is tight.
- **Centauri Carbon gantry as donor:** a ready-made CoreXY gantry and head, but it means buying or sacrificing a third printer.
- Belts: use **9 or 10 mm GT2** (the advice from the 3dprinterdesign group). Put tensioners in the front idler blocks so the belts can be set equal by pluck frequency.

### Motors

- The two **42-48 Y motors** from the Plus printers are a matched pair, so they suit A and B.
- One builder used **60 mm motors** for more torque. That is worth it only after the head is lighter, because with a 650 g head the frame rings before the motors run out.

### Toolhead

- **v1: the stock head**, so you change one thing at a time.
- **CAN toolhead board** (for example an EBB36 or SB2209 class board, about US$30 to 45): it replaces the long ribbon cable with four wires, and an accelerometer usually comes on the board for input shaping.
- **Lighter head:** a printed carriage that keeps the stock hotend and extruder but drops the stock shroud could save 150 to 250 g.
- **Probe:** an eddy-current probe (One builder used one) is fast and accurate for bed meshing on a fixed bed.

### Z axis

- **v1: four stock screws, two sync belts, two drivers** (Z and E1) with `z_tilt` (chosen). It reuses everything.
- **Upgrade: four independent motors with `quad_gantry_level` style `z_tilt` on four points.** It needs two more drivers. The cleanest way is a small extra USB board (an SKR Pico class board, about US$25) added as a second Klipper MCU.
- Check the stock screw lead in the stock printer.cfg (`rotation_distance`) before mixing screws from the two printers.

### Using the second printer’s spare parts

- **Second toolhead to Hybrid CoreXY IDEX:** Klipper’s `hybrid_corexy` kinematics with `dual_carriage` lets you run two heads on one X beam, for two-colour prints or two copies at once. It needs about 70 mm more X width for parking and two more drivers. This is the most exciting idea here, but it should be a v2 once the single-head machine prints well.
- **Second board:** could be an extra MCU. Using the ZNP-K1’s own STM32 over USB is untested, so treat it as an experiment. A cheap extra board is the reliable route.
- **Second screen and PSU:** keep as spares. The spare 400 W PSU should not be paralleled with the first.

### Enclosure and power

- Panels on the 2020 frame turn it into an ABS and ASA printer. Keep the board and PSU outside the hot space (the model already puts the electronics box at the rear).
- One builder moved to a **600 W PSU**. The stock 400 W should be enough for the stock 24 V bed plus four Z motors. Anything bigger means a mains bed and an SSR.

## Decision matrix

Scored 1 to 5 (5 is best) for this pair of Plus printers.

| Idea | Cost | Effort | Gain | When |
| --- | --- | --- | --- | --- |
| Side-wall layout with braces | 5 | 4 | 4 | v1 |
| MGN12 rails on top bars | 3 | 4 | 5 | v1 |
| 9 to 10 mm belts with front tensioners | 4 | 4 | 4 | v1 |
| Frame sized for a 400 bed | 4 | 4 | 4 | v1 |
| Stock head plus an accelerometer for input shaping | 5 | 4 | 4 | v1 |
| CAN toolhead board | 3 | 3 | 4 | v1.5 |
| Lighter printed head | 4 | 3 | 3 | v1.5 |
| Eddy probe | 3 | 4 | 3 | v1.5 |
| 400 x 400 mains bed | 2 | 2 | 5 | v2 |
| Four independent Z motors | 3 | 3 | 3 | v2 |
| Enclosure | 3 | 3 | 3 | v2 |
| Hybrid CoreXY IDEX with the second head | 2 | 1 | 5 | v3 |
| 60 mm motors | 3 | 4 | 2 | only if needed |

## The firmer plan

1. **Measure the donor parts** (sheet below) and use the numbers to resize the 3D model and the cut list to match.
2. **Pick the bed size** (stock 320, or a frame sized for 400).
3. **Strip printer B** and print one test of each printed part from the model in PETG.
4. **Build the frame:** base A, two walls, top rectangle, braces. Check it is square across the diagonals to within 1 mm.
5. **Fit Z and the bed carrier:** four Z carriages, two sync belts, the right pair on E1. Run `z_tilt` before any XY work.
6. **Fit the XY gantry:** rails, X beam, X-ends, motors and idlers. Tension the belts equally.
7. **Firmware:** switch the kinematics to CoreXY, move the right Z pair to E1, home, then calibrate rotation distances and run input shaping.
8. **First prints:** a calibration cube, then speed and acceleration towers. Record the numbers so v1.5 upgrades can be compared.
9. **Upgrades** in the order of the matrix.

## Measurement sheet

The model assumes these. Please measure both printers, because the two may differ slightly.

| Part | Model assumes | Measured A | Measured B |
| --- | --- | --- | --- |
| Gantry upright length (each side) | 560 mm, 2040 |  |  |
| Gantry top bar length | 480 mm |  |  |
| Distance between upright centres on one U-frame | 440 mm |  |  |
| Base side rail spacing (centre to centre) | 480 mm |  |  |
| Base outer size | 520 x 540 mm |  |  |
| Z lead screw length and diameter | 475 mm, 8 mm |  |  |
| Z screw lead (from printer.cfg `rotation_distance`) | not yet known |  |  |
| Y extrusion under the bed (length, profile) | not yet known |  |  |
| X extrusion on the gantry (length, profile) | not yet known |  |  |
| Stock bed plate size and hole spacing | 340 x 340, holes 300 x 240 |  |  |
| Toolhead mass with fan shroud | 650 g |  |  |

## Safety notes

- This machine runs mains power through the PSU and has a heated bed and hotend. Keep the PSU earth, and earth the frame and the bed.
- A 400 mm mains bed needs a thermal fuse and Klipper’s heater checks. Have someone qualified check the mains wiring before it is switched on.
- A 6 kg bed falls if a Z coupler slips. Keep fingers out of the bed path while homing, and check the coupler grub screws.
- These upgrades should help speed and quality, but each one needs testing on your machine.

## Open questions

- Which bed size for v1.
- Whether the builder of the closest similar machine shares any files.
- The donor measurements above.

## Update, 24 Dec: findings and new files

The bed size is decided: **stock 320 bed only**, so the frame stays the size it is in the model.

Found online (no tape measure needed):

- **Z screws are lead 8** (`rotation_distance: 8`, 32 microsteps) and the stock Plus has about 405 mm of Z travel, from the OpenNept4une n4plus config. The measurement sheet’s Z lead row is answered.
- **The gantry bolts to the base with 4 x M5x45**, from the packing list in the manual. The manual gives the machine as 578 x 533 x 640 mm and 14.4 kg.
- **Rail kit lengths for the Plus** (Strong3D): X 400, Y 440, Z 450 mm. That suggests uprights over 450 mm and a Y base extrusion of about 470 to 500 mm, which is close to the model.
- **One bed heater zone**, so the stock 400 W PSU is enough.
- **The Plus already has two ADXL345 accelerometers** (toolhead and bed), so input shaping needs no new hardware. On the CoreXY, the toolhead chip measures both axes.

New files :

- `n4p-corexy/printer-corexy.cfg`: a draft Klipper config for the CoreXY (kinematics, A/B motors, both Z pairs with the right pair on E1, z\_tilt, accelerometer, and first power-on checks). All positions are estimates.
- `n4p-corexy/parts-and-wiring.md`: bought parts with AU prices (about AU$330 with generic rails, about AU$500 with LDO rails) and a port-by-port wiring map.

New things to check on the real printers:

- **Where each gantry’s Z sync belt runs.** If it runs along the top bar, the Y rails go on the inner face of the top bars instead of on top, and the X-ends change. This is the biggest unknown left in the design.
- How many Z motors each Plus gantry has (one with a belt, or two on one driver). The plan works either way.
- That your ZNP-K1 board’s E1 socket takes a TMC2209 in UART mode (Hephaestus did it on the Max board).
- The length of the two spare CR-X 2040s. They are earmarked as rear uprights to close the back of the frame.

## Update, 24 Dec (afternoon): Elegoo’s own parts list

Elegoo’s exploded-view parts list for the Neptune 4 series (hosted by Jaycar) settles several unknowns: https://help.jaycar.co.nz/hc/en-us/article_attachments/51781538524569

- **Lead screws: 522 mm** T8 (part 06.203.0005, “T-Shaped Lead Screw-522”), lead 8.
- **Two Z motors per printer**, 42-34 size, one at the foot of each upright. So the build has **four Z motors** in all.
- **The Z sync belt runs across the top**, on D8 pulleys above the top lead-screw plates, beside the 2020 top beam and under its cover. It sits right where the Y rails are planned, so plan one of: (a) mount the Y rails on the inner face of the top beam, (b) raise the rails on a 2020 riser above the pulleys, or (c) drop the sync belts and run all four Z motors on their own drivers with four-point z\_tilt. Option (c) needs two extra drivers but clears the top completely and levels the bed better.
- **Gantry:** 2040 uprights (02.203.0023/0024), a 2020 top beam (02.203.0014), a 2020 X profile, and two rod braces to the base.
- **Base:** 4040 left and right profiles running front to back (02.203.0075/0076), two 2020 base connections across, a 2040 Y profile in the middle, and a sheet-metal top and lower plate. The gantry bolts down into the 4040s with 4 x M5x45. In the side-wall layout, each U-frame lies along one 4040, so its two uprights need new bolt holes or corner brackets on that 4040.
- **Still not published anywhere:** the extrusion lengths. The drawings are to scale but carry no dimensions. Scaling from the 522 mm screw puts the uprights at roughly 540 to 570 mm (the model uses 560).

The 3D model now has the 522 mm screws and 42-34 motors. The front and rear top crossbars have moved 4 mm outward to clear the screw tops, and the model still has no clashes.
