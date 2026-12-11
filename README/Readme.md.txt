# DMFB–DDR4 PCB Interface

## Project Overview

This project focuses on developing a PCB-based interface for a Digital Microfluidic Biochip (DMFB) using a DDR4 SO-DIMM connector.

The design explores the use of a DDR4 interface as a connection platform between the control electronics and the DMFB electrode array.

The work was carried out as part of an internship at the CoDA Lab, IIT Roorkee.

## Project Objectives

- Design a PCB interface for connecting a DMFB system through a DDR4 SO-DIMM connector.
- Develop the PCB layout and generate manufacturing-ready Gerber files.
- Establish the hardware interfacing approach between the control electronics and the electrode array.
- Work towards a modular interface for DMFB control and signal distribution.

## Hardware and Components

The project involved:

- DDR4 SO-DIMM connector (260-pin).
- 64 edge fingers.
- 64 DMFB electrode connections.
- Arduino Nano for control interfacing.
- HV507 high-voltage shift register.
- MAX1771 and MCP6002 supporting circuitry.

## Repository Structure

```text
DMFB-DDR4-PCB-Interface/
│
├── README.md
├── Gerber_Files/
├── PCB_Design_Images/
├── Manufactured_Hardware/
│   └── Base_PCB/
├── Documentation/
└── .gitignore
```

## PCB Design and Manufacturing

The PCB layout was developed and manufacturing files were generated in Gerber format.

The base PCB was successfully fabricated and received.

**Manufacturing status:**
- PCB design: Completed.
- Gerber generation: Completed.
- Base PCB fabrication: Completed.
- DMFB cartridge fabrication: Not completed.

The repository contains the available PCB manufacturing files and design documentation.

## Tools and Technologies

- PCB Design Software
- Gerber File Generation
- Arduino Nano
- DDR4 SO-DIMM Interface
- Hardware Interfacing

## Project Scope

The work primarily focused on PCB design, hardware interfacing and developing the physical interface architecture for the DMFB system.

The fabricated base PCB represents the completed hardware fabrication stage documented in this repository.
