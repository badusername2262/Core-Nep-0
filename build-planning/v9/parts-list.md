# Core Nep 0 v9: cut list, leftovers and shopping list

Draft, 27 December 2026. Lengths come from `Core_Nep_0_v9.blend`. **Dry-fit and measure before cutting.** Prices are in AUD, and "est." is a rough guess.

## Cut list: every extrusion comes from parts on hand

| Part | Qty | Length (mm) | Cut from |
|---|---|---|---|
| 4040 base square | 4 | 485 | Neptune base profiles, uncut |
| 2040 corner legs | 4 | 557 | Neptune Z uprights, uncut |
| 2040 top square, sides and rear | 3 | 485 | Neptune Y profiles (495 to 500) |
| 2020 front top bar | 1 | 470 | Spare 2020, uncut |
| 2040 X beam | 1 | 560 | CR-X spare, uncut. Needs 8 through-holes, 3.4 mm |
| 2040 Z upright | 1 | 497 | CR-X spare (560) |
| 2040 Z upright | 1 | 497 | Fourth Neptune Y profile. If it measures 495, use it uncut with a 2 mm shim |
| 2020 bed cross beams | 2 | 363 | Neptune top beams (about 440) |
| 2020 bed side beams | 2 | 310 | One from the other spare 2020 (470), one from the 415 spare |
| T8 lead screws | 4 | 457 | Neptune screws (522). Cut last |

The 440, 470, 415 and 495 to 500 lengths are tape measurements, so check them first.

**Drilling:** the Z uprights need 5.5 mm holes through the base sides and the side top bars, two per upright at each end. Add 10 mm access holes for the screw heads. Tap the upright ends M5.

## Spare 4040 pieces

The frame does not need them. They cannot replace a base side, which is 485 mm. The short ones could brace the base corners or hold up a heavy power supply. List the lengths first, then we can draw them in.

## Stock parts for the Z wheels

From the two printers: all four X gantry end plates (two left, two right), 6 V-wheels, 4 eccentric nuts, the wheel spacers and 6 lock nuts. Each side of the bed takes one left and one right plate.

## Left over

- Both Neptune X profiles (2020, about 455 to 460 bare), and offcuts up to about 160 mm.
- One mainboard, one 400 W PSU, one screen, one toolhead, one bed.
- Two X motors, six Z wheels and four tension rods.
- Whatever Ender and Duender parts do not fill the list below.

## Shopping list

This assumes nothing comes from the Duender builds. Their spares can come off this list once those printers are finished.

| Qty | Part | Est. total | Notes |
|---|---|---|---|
| 3 | MGN12 rail, 450 mm, with MGN12H carriage | $75 to $120 | 2 for Y, 1 for X. Z uses the stock wheels |
| 6 + 4 | M5 x 50 button head screws, and M5 x 15 mm washers | $5 | Z wheel axles. The washers go on the adjustable wheels |
| 5 m | GT2 belt, 6 mm wide | $15 to $25 | Two loops of about 2.1 m plus tails. 9 or 10 mm belt will not fit |
| 2 + 8 | GT2 20T motor pulleys (5 mm bore) and 20T-size idlers (3 mm bore) | $30 to $60 | Idlers: 6 toothed, 2 smooth. The motor pulleys need a set-screw hub, fitted hub towards the motor. The Neptune motors have 20 mm shafts, and a pulley without a hub will not hold on motor B |
| 2 + 4 + 2 | For Z: closed GT2 belts (6 mm wide, 528 mm), 20T pulleys (8 mm bore), smooth idlers (3 mm bore) | $25 to $40 | The tensioner takes loops of about 522 to 530 mm. Check the real screw spacing first |
| 4 | 608 bearing | $8 to $12 | |
| 1 | TMC2209 UART driver | $11.45 at DREMC on 24 December | E1 socket |
| 1 lot | Screws and T-nuts, counted below | $40 to $50 | |
| 2 | Motor extension cables, about 1 m | $10 to $15 | |
| 1.5 m | 35 mm DIN rail | $20 to $25 | |
| 2 | 3 mm panels, 565 x 525 and 557 x 517 | $40 to $60 | |
| about 1.8 kg | PETG or ASA | $50 to $70 | 80 printed parts with the pads. Use ASA for everything near the bed |
| about 0.2 kg | TPU | check spares | Foot pads |

**Total: roughly $330 to $495.**

## Screws, counted from the model

Buy about 10% extra. Lengths assume the drawn part thickness, so check one of each at the dry fit.

| Screw | Qty | Where |
|---|---|---|
| M5 x 8 | 46 | Corner brackets, bed gussets, cable post |
| M5 x 10 | 44 | Motor mounts, Z screw supports, Z tensioners, screen bracket, Z wheel yokes |
| M5 x 12 | 32 | Skirts and feet, X hard stops, idler towers, nut arms |
| M5 x 14 | 4 | Y hard stops |
| M5 x 16 | 2 | Into tapped leg ends, front idler towers |
| M5 T-nut | 126 | |
| M5 x 45 | 4 | Up through the base into the Z uprights. From the stock gantry |
| M5 x 25 | 4 | Down through the side top bars into the Z uprights. From the stock top plates |
| M5 x 50 with lock nut | 6 + 6 | Z wheel axles. Reuse the stock lock nuts |
| M3 x 8 with M3 T-nut | 54 + 54 | Rails, 18 each. Another 16 M3 x 8 hold the bottom panel |
| M3 x 8 with 4 mm heat-set insert | 4 + 4 | Toolhead plate B to plate A |
| M3 x 6 | 4 | Toolhead plate A to the X carriage. Longer ones can jam in the carriage |
| M3 x 10 / 12 | 24 / 16 | Motors, Z nuts |
| M3 x 25 | 8 | X beam to the Y carriages |
| M4 x 30 countersunk with M4 T-nut | 4 + 4 | Bed corners. One source lists M3 for these, so match the holes in your bed |
| M3 x 50 | 4 | XY joint idlers |
| M3 x 25 to 30 | 4 | Corner idlers |

## Still worth a quick check

`measurements.md` lists every size found online, where it came from and how sure we are.

1. **Z wheel plates.** Check that the two wheel holes are 72 mm apart, and that all four plates match each other. The size comes from the Neptune 3 Pro version.
2. **Neptune Y profiles.** One becomes a Z upright, so it needs to be 497 mm, or 495 with a shim.
3. **Nozzle height.** Measure from the nozzle tip up to the two upper mounting holes on the back of the head. v9 expects 70 mm, and plate B can slide 4 mm up or down.
4. **Head size.** v9 allows 74 wide and 58 mm in front of the nozzle, from the Neptune 3 Pro CAD. A fan shroud mod would be bigger.
5. **Main board holes.** v9 uses the Neptune 4 board, 140 x 90 with holes 4 mm in from the edges. Hold your Plus board against the printed carrier before screwing it down.
6. **Bed power board.** About 50 x 54, scaled from a drawing. Measure it before printing its carrier.
7. **Belt clamp.** It holds the belts in plain slots, with no teeth or clamp screws yet. That still needs designing.
