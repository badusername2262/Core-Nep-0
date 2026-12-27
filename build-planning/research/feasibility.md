# Neptune 4 Plus CoreXY conversion: feasibility and parts

Dec 15, 2026

## Verdict

Yes, it is feasible, and it has already been done on the bigger sibling. A builder documented a full CoreXY conversion of a Neptune 4 Max ("Hephaestus") that runs on the stock Elegoo ZNP-K1 board, stock motors, stock toolhead and stock bed. The Plus uses the same board, toolhead and Klipper firmware, just a smaller 320 x 320 mm bed, so the same recipe applies.

Two donors make it easier than that build. You get matched XY motors, four Z motors with lead screws, two sets of uprights and crossbars for the frame, and a full set of spare electronics.

Expect roughly **US$200 to $350 in bought parts** (mainly linear rails, belts, pulleys, brackets and some extra extrusion) plus about 2 kg of filament for printed parts. The result is roughly a 320 x 320 x 350 mm CoreXY. The biggest job is designing or adapting the printed brackets, because no ready-made Plus kit exists yet.

The Facebook build is real and very close to what you want: two Neptune 4 Max printers combined into one 420 x 420 x 500 mm CoreXY, reportedly on the stock config with a few changes. It is the same idea as Hephaestus but built the Duender way, from two donors.

## Builds already done

| Build | Donors | How it is built | What it shows for us |
| --- | --- | --- | --- |
| [Hephaestus](https://github.com/AL-ExtremeError/Hephaestus.github.io) (GitHub wiki, 2024 to 2025) | Neptune 4 Max (bought 2 broken ones, only 1 needed) | New 2020/2040 cage, 20 mm round rods with SC20 blocks for Y, dual 800 mm TR8 lead screws on the stock Z motors, bed hung off the side Z uprights, stock toolhead on a printed mount, front-mounted A/B motors | Stock ZNP-K1 board runs CoreXY fine under OpenNept4une with `kinematics: corexy`. Travel set to 415 x 415 mm. Second Z motor moved to the E1 socket with a US$10 TMC2209 for Z tilt. Author spent US$488 on parts, without printers. Has [YouTube test prints](https://youtu.be/Nbpk4BNLIQQ). |
| [Duender](https://printables.com/model/1174545-duender-2x-creality-ender-3-corexy-convertion/files) (Printables) | 2 x Ender 3 | Two frames joined into one CoreXY cube, Klipper config included | Same "two printers, one machine" idea you already built. Not Neptune-specific, but its layout logic carries over. |
| [Duender CR10 remix](https://www.printables.com/model/1263532-duender-remix-duo-cr10-corexy-conversion-gridfinit?lang=pl) | 2 x CR-10 | Duender scaled up to a bigger bed | Shows the Duender layout scales to a 300 mm-class bed like the Plus. |

The Hephaestus author bought broken Neptune 4 Max units in a 2-pack from a fix-up reseller. Broken Plus units could be a cheap source of spare parts too.

## The Facebook build

The only public trace is a post in a 3D printer design group from October 2025. Someone who wanted to copy it shared a photo of the build. The builder's name, files and write-up are not in the post, and I found no other posts about it.

What the post and photo show:

- **Donors:** 2 x Neptune 4 Max, giving a 420 x 420 x 500 mm build volume. The poster says it uses the stock printer config with a few changes.
- **Frame:** A stock Neptune base plate is the floor, with the touchscreen still on its front corner. Four 2040 uprights from the two gantry frames stand at the corners and are tied together at the top.
- **Z:** Lead screws stand next to the corner uprights, so it appears to use the four stock Z motors, two from each printer. The bed is the stock bed on a carrier frame.
- **XY:** The stock X beam carries the stock toolhead between two Y beams along the top sides.
- **Bracing:** Diagonal braces, likely the stock stabiliser rods, run from the upper frame to the base.

Advice in the comments:

- Use 9 to 10 mm belts. With 6 mm belts on such long CoreXY paths, acceleration may end up lower than on a stock Neptune.
- One commenter thought it looked like a Mercury / Zero G style Ender conversion. Another said it is not.

For a Plus version, this layout scales down cleanly to about 320 x 320 x 380 mm. Four Z motors give true four-corner bed levelling, but the ZNP-K1 board has only Z and E1 free, so running all four separately needs a small extra Klipper board. Two motors per board port on splitters works too, but gives no automatic tilt correction.

## Builds in the Neptune 4 Facebook group

An online Neptune 4 owners group has at least four Neptune CoreXY conversions. None has published files yet.

| Build | Donors | Size (mm) | What was used |
| --- | --- | --- | --- |
| 1 | 2 x Neptune 4 Max + 1 x Centauri Carbon | 400 x 400 x 500 | Two gantry U-frames as side walls on a stock base, four stock Z screws, Centauri Carbon XY gantry and toolhead |
| 2 | 1 x Neptune 4 Max | 420 x 420 x 500 | Steel and aluminium brackets, stock board and toolhead, edited printer.cfg, Z screws linked by the stock belt |
| 3 | 1 x Neptune 4 Max | 430 x 430 x 495 | 2020 frame, 60 mm XY motors, 4 Z motors, 9 mm belts, eddy probe, 600 W PSU, OpenNept4une |
| 4 | Neptune 4 Max | not stated | Semi-CoreXY, plus a dual-bed version |

Build 1 is the closest match: two donors, with the frames joined like a Duender.

Lessons from these builds:

- Belt tension matters. One printer crashed after its belts were over-tightened, then showed skipping in one corner.
- Bigger XY motors (60 mm) and 9 mm belts help on long belt runs.
- Running four Z motors separately needs an extra driver. Keeping the stock sync belt is simpler and works with mesh levelling.

## Donor map

Printer A is the main donor and Printer B supplies the second set of structure and the spares.

| Part | From A | From B | Use in the CoreXY |
| --- | --- | --- | --- |
| Gantry uprights (2040) + top bar | Yes | Yes | One U-frame becomes the left/right Z towers in the middle of the cage. The other gives vertical corner posts and top crossbars. |
| Base extrusions | Yes | Yes | Bottom ring of the cage and the bed carrier frame. Measure them first, see Risks. |
| Y motor (the taller bed motor) | Yes | Yes | Use **both Y motors as the A and B motors** so they match. Hephaestus had to mix one X and one Y motor. |
| X motor | Spare | Spare | Keep as spares. |
| Z motors + lead screws + nuts | 2 | 2 | Two (or three) for the bed. Stock screws should cover about 350 mm of Z, so no 800 mm screws needed. |
| Z carriage plates with V-wheels | Yes | Yes | Option to carry the bed on the 2040 uprights instead of buying Z rails. |
| Heated bed, PEI sheet, bed MOSFET board | Yes | Spare | Bed and its ZNP-MOS25 board move over as-is. |
| Toolhead (hotend, extruder, fans, probe, ribbon board) | Yes | Spare | Bolt to a printed carriage mount, as Hephaestus did. |
| ZNP-K1 mainboard, 400 W PSU, screen | Yes | Spare | One set runs the printer. The second board could be a second Klipper MCU later. |
| Belts, pulleys, idlers | Some | Some | Stock belts are too short for CoreXY loops. Reuse the idlers and pulleys where they fit. |

## Proposed layout

The plan copies Hephaestus but sized for the 320 mm Plus bed, and uses donor extrusion wherever it fits.

- **Frame:** A cube of about 530 x 530 mm footprint and 650 to 700 mm tall. Inside width needs to be about 470 to 500 mm: 320 mm of travel plus the toolhead (about 70 mm) plus rails and belt paths. Donor 2040 uprights make the corners, with bought 2020/2040 for any missing lengths.
- **XY motion:** Standard CoreXY with the A/B motors at the back (or front, as Hephaestus did) and two stacked belt paths. Recommended: MGN12H rails, two for Y at about 450 to 500 mm and one for X at about 450 mm. Cheaper option: reuse a Plus X-axis 2040 beam with its stock V-wheel carriage. That is heavier and limits acceleration, but costs nothing.
- **Z and bed:** Bed moves down, carried at the left and right sides on the two stock Z motors and lead screws, mounted on one donor U-frame in the middle of the cage (same idea as an Ender 5 Plus). Guide it with either the stock V-wheel Z plates on the 2040 uprights, or bought linear rails or rods. Hephaestus used 20 mm rods with SC20 blocks. Bed carrier is a 2040 or 2060 frame with the stock bed brackets on top.
- **Toolhead:** Stock Neptune head on a printed X-carriage mount with M3 standoffs. Its ribbon cable needs to reach the far corner, so plan cable routing (or a cable chain) early.
- **Electronics:** Stock ZNP-K1 board, 400 W PSU and bed MOSFET board in a printed box on the back. Stock screen can be kept or dropped for the web UI.

## Shopping list

Prices are rough US dollars from AliExpress and Amazon listings and the Hephaestus build. Convert to your local currency before ordering.

| Item | Qty | Rough cost (US$) | Notes |
| --- | --- | --- | --- |
| MGN12H linear rail + carriage | 3 (2 x 450-500 mm Y, 1 x 450 mm X) | 60 to 100 | Skip X rail if you reuse the stock X beam |
| GT2 belt, 9 or 10 mm wide (6 mm limits acceleration on long paths) | 6 to 8 m | 10 to 20 | CoreXY loops are long |
| GT2 20T toothed idlers + smooth idlers, 5 mm bore | about 8 to 10 | 15 to 25 | Some can come from donors |
| 2020 / 2040 extrusion to fill gaps | 4 to 8 lengths | 40 to 90 | Buy after measuring donor pieces |
| Corner brackets, T-nuts, M3/M5 screws, heat-set inserts | kits | 40 to 60 | Hephaestus used 32 brackets |
| Z guides (only if not reusing V-wheel plates) | 2 rail sets | 50 to 110 | Hephaestus: SFC20 rods with SC20 blocks |
| TMC2209 UART stepper driver for E1 socket | 1 | 10 | Lets each Z motor run separately for Z tilt |
| Motor mounts, steel L-brackets | 2 | 10 | For the A/B motors |
| Filament for printed parts (PETG or ASA) | about 2 kg | 30 to 50 | Carriage, belt clamps, motor and idler mounts, Z nut blocks, electronics box |
| Optional: cable chain, panels or enclosure, LED bar |  | 30 to 100 |  |
| **Total** |  | **about 200 to 350** | Before optional items |

## Firmware and config changes

The stock Elegoo Klipper can be edited, but Hephaestus re-flashed to [OpenNept4une](https://github.com/OpenNeptune3D/OpenNept4une), a community Klipper image for Neptune 4 printers. Check its current status before flashing, because several community forks exist.

Key changes in `printer.cfg`, taken from the Hephaestus config:

- `kinematics: corexy` in the `[printer]` section.
- X and Y `rotation_distance: 40` (20T pulleys), and new `position_max` values to match the new travel.
- New endstop positions. Use physical switches or sensorless homing on the TMC2209s.
- Second Z motor as `[stepper_z1]` on the E1 socket with an added TMC2209, plus a `[z_tilt]` section. The stock Plus runs both Z motors off one port through a splitter.
- Re-run the bed mesh, Z offset, input shaper (the toolhead has an accelerometer) and PID tuning.

The Hephaestus `printer.cfg` is in its repo under Printer Files and is the best starting point.

## Risks and open questions

- **No ready-made Plus parts.** Hephaestus STLs are sized for the Max (415 mm travel, 20 mm rods). Expect to redesign or scale the carriage, belt clamps and bed carrier. Its own author warns the electronics box holes do not line up.
- **Donor extrusion lengths are not confirmed.** I could not find published lengths for the Plus uprights and base pieces. Measure both printers before buying any extrusion.
- **Belt tension must match on both loops,** or the printer skips. Hephaestus added printable shims for this.
- **Heavy toolhead.** The stock Neptune head is heavier than a Voron-style one, so keep acceleration modest at first.
- **The printers stop being two printers.** You end up with one machine and one set of spare parts.
- **None of the similar builds has published files.**

Next step: measure both printers' extrusions and send the numbers, then I can draft a cut list and a frame drawing.

## Sources

- [Hephaestus: CoreXY conversion of an Elegoo Neptune 4 Max](https://github.com/AL-ExtremeError/Hephaestus.github.io) (wiki pages: Materials and Cost, Z axis, Bed plate, Board box, Belts, Printer.cfg)
- [Duender: 2 x Ender 3 CoreXY conversion](https://printables.com/model/1174545-duender-2x-creality-ender-3-corexy-convertion/files)
- [Duender CR10 remix](https://www.printables.com/model/1263532-duender-remix-duo-cr10-corexy-conversion-gridfinit?lang=pl)
- [Tom's Hardware: Neptune 4 Plus review](https://tomshardware.com/3d-printing/elegoo-neptune-4-plus-3d-printer-review) (320 x 320 x 385 mm volume, 533 x 517 x 638 mm machine, 400 W PSU, dual Z screws)
- [MatterHackers: Neptune 4 Plus listing](https://www.matterhackers.com/store/l/elegoo-neptune-4-plus-3d-printer/sk/M7SK8DJ5) (no segmented bed on the Plus)
- [Igor's Lab: Neptune 4 Max electronics](https://igorslab.de/en/elegoo-neptune-4-max-3d-printer-test-how-big-is-too-big/4) (ZNP-K1 board, TMC2209, ZNP-MOS25 bed board)
- [Neptune 4 hardware notes](https://r6e.dev/neptune_4/hardware.html)
- [OpenNept4une](https://github.com/OpenNeptune3D/OpenNept4une)
