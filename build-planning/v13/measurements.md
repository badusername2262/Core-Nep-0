# Neptune 4 Plus sizes used in v13

Collected online on 27 December 2026. Nothing here was measured on our own printers. "Agreed" means separate sources give the same size.

| Part | Size | Where from | How sure |
|---|---|---|---|
| Bed plate | 330 x 330 x 3 mm, 1.33 kg, 24 V, 320 W | [Botland](https://botland.store/hot-beds/26905-heating-bed-for-elegoo-neptune-4-plus-3d-printers-6932704907085.html), [ElectronicsComp](https://www.electronicscomp.com/elegoo-neptune-4-plus-hot-bed-plate-assembly) | Agreed |
| Bed screws, outer six | 256 mm apart left to right, in rows 132.5 mm apart (265 front to back) | [OpenNept4une config](https://github.com/OpenNeptune3D/OpenNept4une/blob/main/printer-confs/n4plus/section_screw_tilt.cfg), [CerebroJD config](https://github.com/CerebroJD/n4plus_screws_tilt_adjust), [owner's measurements](https://github.com/OpenNeptune3D/OpenNept4une/issues/412) | Agreed within 3 mm |
| Bed screws, two centre | 118 mm apart, about 59 mm either side of the middle | Same three | Agreed |
| Probe | 24.25 mm left of the nozzle, 20.45 mm behind it | Stock config, in the CerebroJD repository | One source, from Elegoo's own file |
| Head mount, three posts | Two at the top 15 mm apart, one centred 26 mm lower, 7.5 mm tall | [CNC conversion](https://github.com/dalan-s/neptune4-cnc), [A4T adapter](https://github.com/Open-Elegoo-Community/Neptune4_Adapter_for_A4T), [CoPrint Neptune 4 Plus part](https://github.com/coprint/AssemblingParts), [Hephaestus](https://github.com/AL-ExtremeError/Hephaestus.github.io) | Four sources, within 1.5 mm |
| Head mount, two side screws | M3, 60 mm apart, 8.7 mm below the top pair | A4T adapter, CoPrint part | Agreed |
| Nozzle to the front of the stock carriage plate | 21.5 mm | Neptune 3 Pro factory CAD, in the [FilaNEPtrix](https://github.com/RoyalNautilus/FilaNEPtrix) repository. The probe sits at the same depth on both printers | Likely |
| Nozzle tip below the top pair | 70 mm, give or take 4 | 65 mm in the Neptune 3 Pro CAD, plus the longer Neptune 4 nozzle and heater block | Worked out. Measure it |
| Head outside size | 74 wide, 82 deep, 78 tall. The front is 58 mm ahead of the nozzle | Neptune 3 Pro factory CAD | Likely |
| X motor | 42-40, 17.5 mm shaft | [Elegoo parts drawings](https://help.jaycar.co.nz/hc/en-us/article_attachments/51781538524569), [3DJake](https://www.3djake.com/elegoo/stepper-motor-4) | Agreed |
| Y motor, our A and B | 42-48, 20 mm shaft | Elegoo parts drawings for the shaft, 3DJake agrees on 42-48 | Agreed on length |
| Power supply | Chengliang CL-P400W24V, 215 x 115 x 30 mm | Model from the [igor's LAB teardown](https://www.igorslab.de/en/elegoo-neptune-4-max-3d-printer-test-how-big-is-too-big/4/) of the Max, size from [Newegg](https://www.newegg.com/p/1HU-01K6-002F4) | Likely. The Plus and Max share the spare part |
| Main board | 140 x 90 mm, 4 mm holes set in 4 mm | [r6e.dev](https://r6e.dev/neptune_4/hardware.html), a plain Neptune 4 | Likely the same on the Plus |
| Bed power board | ZNP-MOS25, about 50 x 54 mm | Exists in the teardown and the parts drawings. Size scaled from the drawing | Rough |
| Z wheel bracket | Two 2.5 mm steel plates, 84.5 x 89 mm, three wheels. The pair is 72 mm apart, and each wheel sits 30.2 mm from the centre of the 2040 | Neptune 3 Pro factory CAD in [FilaNEPtrix](https://github.com/RoyalNautilus/FilaNEPtrix). The [Neptune 4 Plus parts drawings](https://help.jaycar.co.nz/hc/en-us/article_attachments/51781538524569) show the same two-plate, three-wheel design, without sizes | Likely. **Check the hole spacing on a real one** |
| Z wheel bracket holes | 5.1 mm at the pair, 7.2 mm at the adjustable wheel, 11.4 mm for the screw nut | Same CAD | Likely |
| V-wheel | 24.1 mm across, 10.2 mm wide | Same CAD | Likely |
| Duender Z wheel plate, for comparison | 3 mm plate, 55.7 x 50.3 mm, four wheels, 40.2 mm across a 2020 and 34 mm apart in height | [Duender](https://github.com/Irbis3D/Duender) STEP files | From the design files |

Hephaestus also publishes a power supply and board box, but its author warns that the holes do not line up, so v13 does not use it.
