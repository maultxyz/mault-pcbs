# MAULT PCBs

KiCad design files for the custom electronics used in the [MAULT](https://mault.xyz) card sorter.

## Boards

| Folder | Board | Description |
|---|---|---|
| `mault/` | Main board | ESP32-S3-DevKitC-1 carrier with a PCA9685PW 16-channel servo driver. Powered from a 6 V / 3 A supply; servos run at the full 6 V, logic is regulated on-board. |
| `LED Bar/` | LED bar | Addressable SKC6812RGBW-NW LED bar (8 LEDs). |

Each board folder contains:

- `*.kicad_pro`, `*.kicad_sch`, `*.kicad_pcb`: the KiCad project, schematic and layout
- `production/`: fabrication outputs (Gerber/drill zip, BOM, pick-and-place positions, designators, IPC netlist)
- `*.stl` / `*.step`: 3D exports of the assembled board

## Part libraries

The part folders at the root of the repo (`875105242010/`, `DC-005-A200/`, `EEEFK1C102SP/`, `EXB-38V331JV/`, `LP38692MP-5.0NOPB/`, `PRT-10811/`, `SN74AHCT1G125DBVR/`, `TPS259470ARPWR/`) hold the custom symbols, footprints and 3D models used by the main board. `Sym_Library.kicad_sym` is a shared symbol library.

The project's library tables and 3D model paths use `${KIPRJMOD}/../`, so everything resolves wherever you clone the repo. Keep the folder layout as it is.

## Requirements

- KiCad 10.0 or newer (the files are saved in KiCad 10 format)

## Fabrication

Upload `production/<board>.zip` to your PCB fab. For assembly, use `production/bom.csv` and `production/positions.csv`. These outputs were generated with the KiCad Fabrication Toolkit plugin (settings in `fabrication-toolkit-options.json`).  Some parts names may not be correctly identified by the fabricator depending on who you're using.  Due to this, we recommend using JLC PCB for which there is a properly formatted BOM (JLCPCB BOM.xls) located in the production folders and is confirmed to be compatible with their PCBA setup.

## License

GPL-3.0. See [LICENSE](LICENSE).
