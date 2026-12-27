# Core Nep 0 v8: cut list, leftovers and shopping list

Draft, 27 December 2026. Lengths come from `Core_Nep_0_v8.blend`. **Dry-fit and measure before cutting.** Prices are in AUD, and "est." is a rough guess.

## Cut list: every extrusion comes from parts on hand

| Part | Qty | Length (mm) | Cut from |
|---|---|---|---|
| 4040 base square | 4 | 485 | Neptune base profiles, uncut |
| 2040 corner legs | 4 | 557 | Neptune Z uprights, uncut |
| 2040 top square | 4 | 485 | Neptune Y profiles (495) |
| 2040 X beam | 1 | 560 | CR-X spare, uncut. Needs 8 through-holes, 3.4 mm |
| 2020 Z rail uprights | 2 | 497 | Neptune X profiles (about 540) |
| 2020 bed cross beams | 2 | 363 | Neptune top beams (about 440) |
| 2020 bed side beams | 2 | 310 | Spare 2020 (470) |
| T8 lead screws | 4 | 457 | Neptune screws (522). Cut last |

The 540, 440 and 470 lengths are tape measurements, so check them first.

**Correction:** the 540 for the X profiles probably includes the end brackets. The bare bar is likely about 455 to 460 mm, which is too short for these 497 mm uprights. Use 2040 for them instead (see the next section), or build v9.

## Option: 2040 Z uprights

Any 2040 of 497 mm or longer can replace the two 2020 uprights. Stand it with the narrow 20 mm side facing the bed. The rails, brackets and screw positions stay the same. It is in the Blender file as a hidden collection, "Option - 2040 Z uprights".

The Ender 3 V2 uprights measured 400 mm, so they are too short. The 2020 uprights stay the plan. Do not join two short pieces under a Z rail.

## Spare 4040 pieces

The frame does not need them. They cannot replace a base side, which is 485 mm. The short ones could brace the base corners or hold up a heavy power supply. List the lengths first, then we can draw them in.

## Left over

- One CR-X 2040 at 560, one 2020 at 415, and offcuts up to about 160 mm.
- One mainboard, one 400 W PSU, one screen, one toolhead, one bed.
- Two X motors, the V-wheel Z carriages and four tension rods.
- Whatever Ender and Duender parts do not fill the list below.

## Shopping list

This assumes nothing comes from the Duender builds. Their spares can come off this list once those printers are finished.

| Qty | Part | Est. total | Notes |
|---|---|---|---|
| 5 | MGN12 rail, 450 mm, with MGN12H carriage | $125 to $200 | 2 for Y, 1 for X, 2 for Z |
| 5 m | GT2 belt, 6 mm wide | $15 to $25 | Two loops of about 2.1 m plus tails. 9 or 10 mm belt will not fit |
| 2 + 8 | GT2 20T motor pulleys (5 mm bore) and 20T-size idlers (3 mm bore) | $30 to $60 | Idlers: 6 toothed, 2 smooth. The motor pulleys need a set-screw hub, fitted hub towards the motor. The Neptune motors have 20 mm shafts, and a pulley without a hub will not hold on motor B |
| 2 + 4 + 2 | For Z: closed GT2 belts (6 mm wide, 528 mm), 20T pulleys (8 mm bore), smooth idlers (3 mm bore) | $25 to $40 | The tensioner takes loops of about 522 to 530 mm. Check the real screw spacing first |
| 4 | 608 bearing | $8 to $12 | |
| 1 | TMC2209 UART driver | $11.45 at DREMC on 24 December | E1 socket |
| 1 lot | Screws and T-nuts, counted below | $40 to $50 | |
| 2 | Motor extension cables, about 1 m | $10 to $15 | |
| 1.5 m | 35 mm DIN rail | $20 to $25 | |
| 2 | 3 mm panels, 565 x 525 and 557 x 517 | $40 to $60 | |
| about 1.8 kg | PETG or ASA | $50 to $70 | 88 printed parts with the pads |
| about 0.2 kg | TPU | check spares | Foot pads |

**Total: roughly $375 to $570.**

## Screws, counted from the model

Buy about 10% extra. Lengths assume the drawn part thickness, so check one of each at the dry fit.

| Screw | Qty | Where |
|---|---|---|
| M5 x 8 | 62 | Corner brackets, Z upright brackets, bed gussets, cable post |
| M5 x 10 | 36 | Motor mounts, Z screw supports, Z tensioners, screen bracket |
| M5 x 12 | 34 | Skirts and feet, X hard stops, idler towers, Z carriages and nut arms |
| M5 x 14 | 4 | Y hard stops |
| M5 x 16 | 2 | Into tapped leg ends, front idler towers |
| M5 T-nut | 136 | |
| M3 x 8 with M3 T-nut | 90 + 90 | Rails, 18 each. Another 16 M3 x 8 hold the bottom panel |
| M3 x 8 with 4 mm heat-set insert | 4 + 4 | Toolhead plate B to plate A |
| M3 x 6 | 4 | Toolhead plate A to the X carriage. Longer ones can jam in the carriage |
| M3 x 10 / 12 / 16 | 28 / 16 / 4 | Motors, Z nuts, Z carriages |
| M3 x 25 | 8 | X beam to the Y carriages |
| M4 x 30 countersunk with M4 T-nut | 4 + 4 | Bed corners. One source lists M3 for these, so match the holes in your bed |
| M3 x 50 | 4 | XY joint idlers |
| M3 x 25 to 30 | 4 | Corner idlers |

## Still worth a quick check

`measurements.md` lists every size found online, where it came from and how sure we are.

1. **Nozzle height.** Measure from the nozzle tip up to the two upper mounting holes on the back of the head. v8 expects 70 mm, and plate B can slide 4 mm up or down.
2. **Head size.** v8 allows 74 wide and 58 mm in front of the nozzle, from the Neptune 3 Pro CAD. A fan shroud mod would be bigger.
3. **Main board holes.** v8 uses the Neptune 4 board, 140 x 90 with holes 4 mm in from the edges. Hold your Plus board against the printed carrier before screwing it down.
4. **Bed power board.** About 50 x 54, scaled from a drawing. Measure it before printing its carrier.
5. **Belt clamp.** It holds the belts in plain slots, with no teeth or clamp screws yet. That still needs designing.
