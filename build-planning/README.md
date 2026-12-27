# Build planning for Core Nep 0

Everything worked out so far for turning two Elegoo Neptune 4 Plus printers into one CoreXY. **`v13/Core_Nep_0_v13.blend` is the current proposal.** It puts the X and Y system from v11 and v12 in the main folder on the base, bed frame and stock V-wheel brackets from v9, and uses the stock toolhead.

![v13](v13/core-nep-0-v13-front.png)

| Folder | What is in it |
|---|---|
| `v13/` | **Current.** Blender model, STLs, list of changes, cut and shopping lists, measurements with sources, wiring plan, draft Klipper config, browser viewer, renders |
| `v9/` | The version before, with its own X and Y system. Kept in case you want to go back |
| `v8/` | v9 with the bed on two MGN12 rails instead of V-wheels. Kept in case you want to go back |
| `v7/` | Design review of v7 |
| `earlier-365mm-model/` | Our earlier model of the same cube with 365 mm of Z travel: Blender and STL files, source, pictures. For reference only |
| `earlier-side-wall-layout/` | The first layout, before the cube. Replaced |
| `research/` | Feasibility study and deep dive. Some sizes and choices in these are out of date |

Start with `v13/changes.md`, then `v13/parts-list.md`.

The X and Y joints, motor mounts and tensioners in `v13/` are from the [Duender](https://github.com/Irbis3D/Duender) by Irbis3D, under GPL version 2.

## Before cutting, printing or powering on

- Lengths come from CAD models. Dry-fit and measure the real parts first.
- The Klipper config has not been run on a printer. Follow the first power-on checks at the end of the file.
- Have someone qualified check the mains wiring.

These notes and models were made with Claude, and need checking against the real parts.
