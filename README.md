# Rugged Monitoring – 4-Channel Acquisition Board

**Electronics R&D | KiCad Hardware Design**

A 4-channel industrial sensor acquisition board designed for monitoring **2 × PT100 temperature sensors** and **2 × 4–20 mA current-loop transmitters**, powered by a nominal 24 V DC supply.

## Project Overview

The design includes:

- STM32G071KBU6N microcontroller
- Two PT100 RTD input channels using MAX31865 interface ICs
- Two 4–20 mA current-loop input channels
- 24 V DC input power and DC/DC + LDO power circuitry
- RS-485 communication interface using THVD1450
- Input protection and isolated signal-conditioning components

## Repository Structure

| Folder / File | Description |
|---|---|
| `01_KiCad_Design/` | Complete KiCad project and schematic files |
| `RM_4CH_Acquisition.kicad_pro` | Main KiCad project file |
| `RM_4CH_Acquisition.kicad_sch` | Top-level hierarchical schematic |
| `power_supply.kicad_sch` | Power supply schematic |
| `pt100_input.kicad_sch` | PT100 input schematic |
| `current_input.kicad_sch` | 4–20 mA input schematic |
| `muc_interface.kicad_sch` | MCU interface schematic |
| `RM_TPS26610.kicad_sym` | Custom symbol library |
| `sym-lib-table` | KiCad symbol library table |
| `03_BOM/4CH-BOM.csv` | Updated Bill of Materials |
| `03_BOM/RM-4CH Component Ratings Guide.xlsx` | Component ratings reference guide |

## Bill of Materials (BOM)

The updated BOM is available in CSV format:

`03_BOM/4CH-BOM.csv`

The component ratings guide is provided separately in Excel format and includes reference information for passive components.

The guide contains four worksheets covering:
- Resistors
- Capacitors
- Inductors
- Ferrite beads

## Open the KiCad Project

1. Install KiCad on your computer.
2. Clone or download this repository.
3. Extract the repository if downloaded as a ZIP file.
4. Open KiCad Project Manager.
5. Select `01_KiCad_Design/RM_4CH_Acquisition.kicad_pro`.
6. Open the schematic to inspect the circuit.

**Important:** To inspect or edit the schematic, download the project files to your computer and open the `.kicad_pro` file using KiCad.

## Design Scope

The repository contains the KiCad project, hierarchical schematic sheets, BOM and component ratings documentation.

**PCB layout and manufacturing Gerber files are not included in this repository.**

The 2-wire 4–20 mA transmitters use an external 24 V loop supply.

## Tools Used

- KiCad – Schematic design
- Git – Version control
- GitHub – Project repository
- Microsoft Excel – Component ratings documentation

## Author

**Mohan Yadav**  
B.Tech – Electronics & Communication Engineering  
College of Technology, GBPUAT Pantnagar

---

*This repository documents the hardware design and component selection for a 4-channel industrial sensor acquisition system.*