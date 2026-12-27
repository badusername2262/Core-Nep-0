> Superseded by the files in `../v8/`.

# Neptune 4 Plus CoreXY: bought parts (AUD) and wiring map

Draft, 2026-12-24. Lengths are ESTIMATES from the 3D model until the donor parts are measured. Prices were checked online on 2026-12-24 and change often. "Est." means I did not find a live AU price.

## Bought parts for v1 (stock 320 bed)

| Qty | Part | Where / price | Notes |
|---|---|---|---|
| 3 | MGN12H rail, 450 to 500 mm, with carriage | LDO from DREMC: AU$85.45 each (special order). Generic AliExpress: est. AU$25 to 40 each | 2 for Y on the top bars, 1 for X on the beam. Model: Y 480, X 410 |
| ~5 m | GT2 10 mm belt (or 9 mm) | Est. AU$30 to 50 (Gates open length from DREMC is special order) | Two belts of about 2.2 m each. Measure after the frame is built |
| 2 | GT2 20T pulley, 10 mm wide, 5 mm bore | LDO from DREMC: AU$11.00 each | For motors A and B |
| 8 | GT2 20T idlers, 10 mm wide (toothed and smooth) | LDO from DREMC: from AU$7.45 each | 4 at the front corners, 4 on the X-ends |
| 1 | TMC2209 UART driver (BTT V1.3) | DREMC: from AU$11.45, AU stock | Goes in the E1 socket for the right Z pair |
| 4 | 2020 extrusion, 600 mm | Core Electronics: AU$8.30 each | Front and rear top crossbars, low rear bar, X beam. Cut to length. Your CR-X 2040s may replace some |
| 1 lot | M5 T-nuts, M5 and M3 screws, corner brackets | Est. AU$30 to 40 | |
| 2 | Motor extension cables, 1 m | Est. AU$10 to 15 | Motors A and B now sit at the top rear |
| ~1 kg | PETG for the printed parts | Est. AU$30 | X-ends, motor and idler mounts, carriage adapter |

**v1 total:** about AU$330 with generic rails, or about AU$500 with LDO rails.

Not needed: an accelerometer. The Plus already has one on the toolhead (and one on the bed), wired to the board's Linux side. The draft config uses the toolhead one for both axes.

## Later upgrades (optional)

| Part | Est. price | Why |
|---|---|---|
| CAN toolhead board (EBB36 or SB2209 class) plus a U2C/USB-CAN adapter | Est. AU$70 to 100 | Replaces the long stock toolhead cable with 4 wires |
| Eddy-current probe (BTT Eddy class) | Est. AU$45 to 60 | Faster, denser bed mesh |
| Small USB Klipper board (SKR Pico class) | Est. AU$35 to 45 | Two or more extra drivers, for four independent Z motors or a second toolhead (IDEX) |

## Wiring map (printer A's ZNP-K1 board)

| Board port | Goes to | Change from stock |
|---|---|---|
| X motor | Motor A, rear left top corner | Was the X motor on the gantry. Needs about 1 m of extension |
| Y motor | Motor B, rear right top corner | Was the Y motor under the bed. Needs about 1 m of extension |
| Z motor | Left wall Z (front and rear screws, linked by that wall's sync belt) | As stock, but the cable is routed to the left wall |
| E1 socket (new TMC2209) | Right wall Z | New. Pins as in Hephaestus: step PB1, dir PB2, enable PB0, UART PB6 |
| E0 / toolhead cable | Stock toolhead (extruder, hotend, fans, probe, toolhead accelerometer) | The head now rides at the top, so the cable needs a drag loop from the rear top. Check the stock cable reaches every corner; if not, extend it or move to CAN |
| Bed heater (MOS board) | Stock 320 bed | The bed now only moves in Z: give its cable a slow loop with about 400 mm of slack and strain relief at both ends |
| Bed thermistor | Stock bed | Same loop as the heater cable |
| Bed accelerometer | Leave unplugged, or keep it as a spare | No longer needed |
| Screen | Printer A's screen | Mount it on the front of the base |
| PSU | Printer A's 400 W PSU | Keep the earth wire to the frame and the bed |

## Things to check on the real printers

1. How many Z motors each Plus has. If each gantry has two motors on one driver, keep them paired as stock. If it has one motor and a belt to the second screw, the plan works the same.
2. Where each gantry's Z sync belt runs. If it runs along the top bar, the Y rail must go on the inner face of the top bar instead of on top. This is the one thing that could change the printed X-end design.
3. That the E1 socket on your ZNP-K1 board revision accepts a driver in UART mode (Hephaestus did this on the Max board).

## Spares from printer B

Board, PSU, screen, toolhead with hotend, extruder, bed, and the Y and X belts. The second toolhead is what a later IDEX (two heads on one beam) would use.
