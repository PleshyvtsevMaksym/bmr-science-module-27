# BMR_components - component library of the stack boards

Each component has its own folder named after its real manufacturer part number (MPN): `<category>/<MPN>/`. Every file inside carries the same name: `<MPN>.kicad_sym`, `<MPN>.kicad_mod`, `<MPN>.step`. Characters that are not allowed in file names (`/ , ( )`) become `-`.

| File in the folder | What it is |
|---|---|
| `<component>.kicad_sym` | the symbol; this one file is a KiCad symbol library |
| `*.kicad_mod` | the footprint(s); the folder itself is a KiCad footprint library |
| `*.step` / `*.wrl` | 3D model used by the footprint |
| `info.md` | part numbers (MPN), manufacturer, datasheet, price and stock at Mouser/TME, which boards use it |

In KiCad each component appears as its own library, named after the folder:
- symbol `TPS54560DDAR:TPS54560DDAR`
- footprint `TPS54560DDAR:TPS54560DDAR`

Categories: Passives, Discretes, Power, ICs, Connectors, Modules, Mechanical.

## Access from every KiCad project

The library is registered once in KiCad's global library tables as a nested table `BMR_components` (it points to `BMR_components\sym-lib-table` and `fp-lib-table`). Any project, anywhere, sees all components; no table files need copying. After KiCad is restarted, search by part number in Add Symbol (A).

## Adding a component yourself

1. Create a folder `<category>/<Name>/`, for example `Power/LM2678`.
2. Put in it `Name.kicad_sym`, the footprint `.kicad_mod`, the 3D `.step`, and optionally `info.md`.
   - Footprint 3D path: `${KIPRJMOD}/../../BMR_components/<category>/<Name>/<file>.step`
   - Footprint field in the symbol: `Name:<footprint name>`
3. Refresh the tables: ask Claude, or run `python split_components.py --tables-only` from `AI\projects\mars-rover\tools\pcb-claude-tools` (this also rewrites the nested tables, so every project sees the new part after a KiCad restart).

Rule (Maksym, 2026-11-03): we solder by hand. Every part must have its pads at the side of the body. No QFN, DFN, SON, PowerPAD or exposed-pad packages.

`Brisingamen_Stack_BOM.xlsx` is the BOM of all boards with prices.

Quality rule (Maksym, 2026-11-03): use automotive-grade (AEC-Q100 / AEC-Q200) parts wherever a stocked part exists.


