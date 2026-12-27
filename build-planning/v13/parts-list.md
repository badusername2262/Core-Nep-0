# Core Nep 0 v13: cut list, leftovers and shopping list

Draft, 27 December 2026. Lengths come from `Core_Nep_0_v13.blend`. **Dry-fit and measure before cutting.** Prices are in AUD, and "est." is a rough guess.

## Cut list: every extrusion comes from parts on hand

| Part | Qty | Length (mm) | Cut from |
|---|---|---|---|
| 4040 base square | 4 | 485 | Neptune base profiles, uncut |
| 2040 corner legs | 4 | 557 | Neptune Z uprights, **uncut** |
| 2040 Y beams | 2 | 519 | The two CR-X spares (560) |
| 2040 front and rear top bars | 2 | 485 | Two Neptune Y profiles (495 to 500) |
| 2040 Z uprights | 2 | 495 | The other two Neptune Y profiles, uncut. The printed cap takes up any difference |
| 2020 X beam | 1 | 455 | Neptune X profile. **Measure the bare bar first**, see below |
| 2020 bed cross beams | 2 | 363 | Neptune top beams (about 440) |
| 2020 bed side beams | 2 | 310 | The two 470 spares |
| T8 lead screws | 4 | 522 | Neptune screws, uncut |

The 440, 470 and 495 to 500 lengths are tape measurements, so check them first.

**Drilling and tapping:** each Z upright needs two 5.5 mm holes through its base side, with 10 mm access holes for the screw heads. Tap the ends of the Z uprights and the Y beams M5. The X beam needs no drilling.

## Left over

- One Neptune X profile (2020), the 415 spare 2020, and offcuts up to about 160 mm.
- One mainboard, one 400 W PSU, one screen, one toolhead, one bed.
- Two X motors, six Z wheels and four tension rods.
- Any spare 4040 pieces. The frame does not need them.

## Shopping list

This assumes nothing comes from the Duender builds.

| Qty | Part | Est. total | Notes |
|---|---|---|---|
| 2 | MGN12 rail, 450 mm, with MGN12H carriage | $50 to $80 | Y |
| 1 | MGN12 rail, 400 mm, with MGN12H carriage | $25 to $38 | X. **400, not 450** |
| 24 | F623RS flanged bearing | $15 to $30 | 12 pairs |
| 2 | GT2 20T motor pulley, 5 mm bore, 6 mm belt | $8 to $15 | |
| 1 lot | M3 shims, 0.5 mm, 44 off | $5 | Between the bearings and the prints |
| 5 m | GT2 belt, 6 mm wide | $15 to $25 | Two belts of 2,205 mm plus tails |
| 6 + 4 | M5 x 50 button head screws, and M5 x 15 mm washers | $5 | Z wheel axles. The washers go on the adjustable wheels |
| 2 + 4 + 2 | For Z: closed GT2 belts (6 mm wide, 528 mm), 20T pulleys (8 mm bore), smooth idlers (3 mm bore) | $25 to $40 | The tensioner takes loops of about 522 to 530 mm |
| 4 | 608 bearing | $8 to $12 | |
| 1 | TMC2209 UART driver | $11.45 at DREMC on 24 December | E1 socket |
| 1 lot | Screws, T-nuts and inserts, counted below | $45 to $55 | |
| 2 | Motor extension cables, about 1 m | $10 to $15 | |
| 1.5 m | 35 mm DIN rail | $20 to $25 | |
| 2 | 3 mm panels, 565 x 525 and 557 x 517 | $40 to $60 | |
| about 2 kg | PETG or ASA | $55 to $75 | 98 parts with the pads. Use ASA near the bed and for the motor mounts |
| about 0.2 kg | TPU | check spares | Foot pads |

**Total: roughly $340 to $490.**

## Screws, counted from the model

Buy about 10% extra. Check one of each at the dry fit.

| Screw | Qty | Where |
|---|---|---|
| M5 x 8 | 54 | Corner brackets, bed gussets, cable post, XY joints to the X beam |
| M5 x 10 | 46 | Motor mounts, Z screw supports, Z tensioners, screen bracket, Z wheel yokes |
| M5 x 12 | 30 | Skirts, feet, stops, nut arms |
| M5 x 16 | 8 | Into the tapped Y beam ends |
| M5 x 20 | 4 + 2 | Upright caps to the Y beams, and the two belt tension screws |
| M5 x 30 with a washer | 2 | Rear motor mounts to the rear top bar, through the 20 mm spacer |
| M5 T-nut | 136 | |
| M5 x 45 | 4 | Up through the base into the Z uprights. From the stock gantry |
| M5 x 25 | 4 | Down through the caps into the Z uprights. From the stock top plates |
| M5 x 50 with lock nut | 6 + 6 | Z wheel axles. Reuse the stock lock nuts |
| M3 x 8 with M3 T-nut | 52 + 52 | Rails: 18 on each Y rail, 16 on X. Another 16 M3 x 8 hold the bottom panel |
| M3 x 8 with 4 mm insert | 4 + 4 | Toolhead plate B to plate A |
| M3 x 6 | 12 + 4 | XY joints and plate A to the carriages, and the tensioner caps. Longer ones can jam in a carriage |
| M3 x 10 / 12 | 24 / 16 | Motors, Z nuts |
| M3 x 30 | 14 + 8 | Joints and motor mounts, and bearing axles |
| M3 x 20 | 2 | Front bearing axles |
| M3 heat-set insert, 4 mm | 22 in all | |
| M4 x 30 countersunk with M4 T-nut | 4 + 4 | Bed corners. One source lists M3, so match the holes in your bed |

## Measure these first

1. **Bare X profile.** It must be at least 455 mm with its end brackets off. If it is shorter, the X beam needs a new 2020.
2. **Neptune Y profiles.** All four, bare. Two become the Z uprights, and their length sets the thickness of the printed cap: 517 minus the upright length.
3. **Z wheel plates.** The two wheel holes should be 72 mm apart, and all four plates should match.
4. **Nozzle height.** From the nozzle tip up to the two upper mounting holes on the back of the head. v13 expects 70 mm, give or take 4.
5. **Main board holes, bed power board and power supply holes**, before printing their carriers.

`measurements.md` lists every size found online, where it came from and how sure we are.
