# Rugged Monitoring – 4-Channel Acquisition Board

## Project Overview
This repository contains the KiCad schematic design package for a Rugged Monitoring 4-Channel Acquisition Board.

The supplied design package includes:
- Main KiCad project and hierarchical schematic
- Power-supply schematic
- PT100 input schematic
- Current-input schematic
- MCU-interface schematic
- Custom KiCad symbol library for the TPS26610
- Bill of Materials (BOM) in CSV format

## Design Blocks
Based on the supplied schematic sheets and BOM, the design includes:
- STM32G071KBU6N microcontroller
- PT100 RTD input circuitry using MAX31865 interface ICs
- Two 4–20 mA current-loop input connectors
- 24 V input power and DC/DC / LDO power circuitry
- RS-485 communication interface using THVD1450
- Protection and isolation-related components, including TPS26610 and AMC3330 devices

## Repository Contents
| File | Description |
|---|---|
| `RM_4CH_Acquisition.kicad_pro` | Main KiCad project |
| `RM_4CH_Acquisition.kicad_sch` | Main hierarchical schematic |
| `power_supply.kicad_sch` | Power-supply sheet |
| `pt100_input.kicad_sch` | PT100 input sheet |
| `current_input.kicad_sch` | Current-input sheet |
| `muc_interface.kicad_sch` | MCU interface sheet |
| `RM_TPS26610.kicad_sym` | Custom symbol library |
| `sym-lib-table` | Symbol library table |
| `4CH_BOM.csv` | Bill of Materials |
| `README_SUBMISSION.txt` | Original submission note |

## Open the Project
1. Install KiCad.
2. Download or clone this repository.
3. Keep the project files and `RM_TPS26610.kicad_sym` in the same directory.
4. Open `RM_4CH_Acquisition.kicad_pro` in KiCad.
5. Open the schematic editor to inspect the hierarchical sheets.

## Important Project Status
**This repository currently contains the schematic package only.** The supplied ZIP did not include a PCB layout file (`.kicad_pcb`) or Gerber manufacturing outputs. Therefore, PCB routing and manufacturing readiness are not claimed.

Before manufacturing:
- Complete the PCB layout and assign/verify footprints.
- Run ERC and resolve or document all relevant warnings.
- Run PCB DRC after layout.
- Verify component ratings, manufacturer part numbers, connector pinouts, and power requirements against datasheets.
- Confirm the external 24 V loop-power arrangement for the 2-wire 4–20 mA loops, as noted in the original submission note.
- Generate and review Gerber and drill files.

## Bill of Materials
The BOM is provided as `4CH_BOM.csv`. Review component ratings, exact manufacturer part numbers, and sourcing details before procurement.

## License
No license has been specified for this project yet. Add an appropriate license before inviting reuse or redistribution.

## How to View the Schematic

**Note:** To view the circuit schematic, first download and save the project files to your local computer. Then open the `RM_4CH_Acquisition.kicad_pro` project file using KiCad software.

You can explore the complete hierarchical schematic and individual circuit sheets within the KiCad Schematic Editor.

**Required Software:** KiCad (latest stable version recommended).