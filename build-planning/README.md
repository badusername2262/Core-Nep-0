# Build planning for Core Nep 0

Everything worked out so far for turning two Elegoo Neptune 4 Plus printers into one CoreXY. **`v9/Core_Nep_0_v9.blend` is the current proposal.** It is v7 from the main folder with fixes worked in, and the bed guided by the stock Neptune V-wheels.

| Folder | What is in it |
|---|---|
| `v9/` | **Current.** Blender model, STLs, list of changes from v7, cut and shopping lists, measurements with sources, wiring plan, draft Klipper config, renders |
| `v8/` | The same printer with the bed on two MGN12 rails instead of V-wheels. Kept in case you want to go back |
| `v7/` | Design review of v7 |
| `earlier-365mm-model/` | Our earlier model of the same cube with 365 mm of Z travel: Blender and STL files, source, pictures. For reference only |
| `earlier-side-wall-layout/` | The first layout, before the cube. Replaced |
| `research/` | Feasibility study and deep dive. Some sizes and choices in these are out of date |

Start with `v9/changes-from-v7.md`, then `v9/parts-list.md`.

## Before cutting, printing or powering on

- Lengths come from CAD models. Dry-fit and measure the real parts first.
- The Klipper config has not been run on a printer. Follow the first power-on checks at the end of the file.
- Have someone qualified check the mains wiring.

These notes and models were made with Claude, and need checking against the real parts.
