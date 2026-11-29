# Rugged Monitoring – 4-Channel Industrial Data Acquisition Board

**Electronics R&D | KiCad Hardware Design**

A 4-channel industrial sensor acquisition board designed to monitor **2 × PT100 temperature sensors** and **2 × 4–20 mA current-loop transmitters**, powered by a nominal 24 V DC supply.

## 1. Project Overview

The project focuses on designing an industrial data acquisition system for temperature and current-loop signal monitoring.

The design includes:

- STM32G071KBU6N microcontroller
- Two PT100 RTD input channels using MAX31865 interface ICs
- Two 4–20 mA current-loop input channels
- 24 V DC input power supply
- DC/DC buck converter and LDO power circuitry
- RS-485 communication interface using THVD1450
- Input protection and isolated signal-conditioning circuits

## 2. System Architecture

The board is divided into the following functional sections:

| Section | Function |
|---|---|
| 24 V DC Input | Main power supply input |
| Power Supply | 24 V to 5 V and 3.3 V regulation |
| PT100 Interface | Temperature measurement through MAX31865 |
| 4–20 mA Interface | Industrial current-loop signal acquisition |
| MCU Interface | Signal processing and data acquisition using STM32 |
| RS-485 Interface | Differential communication with external equipment |

The two 4–20 mA transmitters use an external 24 V loop supply.

## 3. Protection and Safety Features

The design incorporates multiple protection provisions intended for industrial operating environments.

### 3.1 24 V DC Input Protection

- **F1 Fuse:** Input overcurrent protection.
- **SMCJ30CA TVS Diode:** Transient voltage and surge suppression.
- **LM74700 + N-channel MOSFET:** Reverse-polarity protection and ideal-diode functionality.

### 3.2 4–20 mA Input Protection

- **TPS26610 eFuse:** Electronic overcurrent and overvoltage protection.
- **TVS3301:** Transient voltage protection.
- **AMC3330:** Galvanic isolation of measurement signals.

### 3.3 Isolated Power Supply Protection

- **TMR 1-2411:** Isolated DC/DC power conversion.
- **F2 and F3:** Slow-blow fuses for isolated supply branch protection.

### 3.4 RS-485 Communication Protection

- **SM712 TVS Diode:** ESD and transient protection for RS-485 communication lines.
- **THVD1450:** RS-485 differential communication transceiver.

### 3.5 PT100 Sensor Interface

- MAX31865 RTD-to-digital converter interface for PT100 temperature measurement.
- Dedicated high-energy surge protection at the PT100 connectors is not included in the documented protection list.

## 4. Design Verification – ERC

The KiCad Electrical Rules Check (ERC) was completed successfully.

| Verification Parameter | Result |
|---|---|
| ERC Errors | 0 |
| ERC Warnings | 0 |
| ERC Status | Passed |

The schematic passed KiCad's configured electrical rule checks with zero errors and zero warnings.

**Note:** ERC checks schematic connectivity and configured electrical rules. It does not independently verify physical hardware functionality, PCB layout, thermal performance or electrical safety.

## 5. Hardware Testing and Validation Status

**Important: Physical hardware testing has not yet been performed.**

The project has been completed at the schematic design and documentation level. PCB fabrication, physical assembly and hardware-level validation are still pending.

| Activity | Status |
|---|---|
| Schematic Design | Completed |
| Hierarchical Schematic | Completed |
| KiCad ERC | Passed – 0 Errors, 0 Warnings |
| Bill of Materials (BOM) | Prepared |
| Component Ratings Documentation | Prepared |
| PCB Fabrication | Not Performed |
| Physical Hardware Assembly | Not Performed |
| Power-up Testing | Pending |
| PT100 Sensor Testing | Pending |
| 4–20 mA Input Testing | Pending |
| RS-485 Communication Testing | Pending |
| Protection Circuit Validation | Pending |
| Overall Functional Validation | Pending |

The selected components and protection provisions are documented based on the schematic and component specifications. Their actual performance, protection response, measurement accuracy and overall system functionality have not yet been verified on physical hardware.

Hardware validation will require PCB fabrication, component assembly, controlled power-up testing, sensor input testing, current-loop testing, communication testing and protection circuit verification.

**Current project status: Schematic designed and ERC-checked; hardware validation pending.**

## 6. Repository Structure

| Folder / File | Description |
|---|---|
| `01_KiCad_Design/` | KiCad project and schematic files |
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

## 7. Bill of Materials (BOM)

The updated BOM is available in CSV format:

`03_BOM/4CH-BOM.csv`

The component ratings guide is provided separately in Excel format.

It contains four worksheets covering:

- Resistors
- Capacitors
- Inductors
- Ferrite Beads

The component ratings documentation includes relevant information such as tolerance, voltage rating and operating temperature wherever specified.

## 8. How to Open the KiCad Project

1. Install KiCad on your computer.
2. Clone or download this repository.
3. Extract the repository if downloaded as a ZIP file.
4. Open KiCad Project Manager.
5. Select `01_KiCad_Design/RM_4CH_Acquisition.kicad_pro`.
6. Open the schematic to inspect or edit the circuit.

**Important:** To inspect or edit the schematic, download the project files to your computer and open the `.kicad_pro` file using KiCad.

## 9. Design Scope and Deliverables

The repository contains:

- KiCad project files
- Hierarchical schematic sheets
- Bill of Materials (BOM)
- Component ratings reference guide
- System architecture and protection documentation
- ERC verification status

**PCB layout and manufacturing Gerber files are not included in this repository.**

Physical hardware testing and functional validation are also pending.

## 10. Tools Used

- **KiCad** – Schematic design and ERC verification
- **Git** – Version control
- **GitHub** – Project repository and documentation
- **Microsoft Excel** – Component ratings documentation

## 11. Author

**Mohan**  
B.Tech – Electronics & Communication Engineering  
College of Technology, GBPUAT Pantnagar

---

*This repository documents the schematic design, component selection, protection architecture and engineering documentation of a 4-channel industrial sensor acquisition system.*