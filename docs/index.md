---
title: Welcome
tags:
  - EGR 304
  - Automatic Pet Food Dispenser
---

<center>
<font size="6">Caleb Ross Datasheet</font><br>
as part of<br>
<font size="8">Automatic Pet Food Dispenser</font><br>
for<br>
<font size="5">Team 101</font><br>
</center>

## Introduction

This datasheet documents my individual engineering work for the Automatic Pet Food Dispenser project in EGR 304. It provides an overview of the system, my contributions to the Optical Sensor Monitoring and Fault Detection subsystem, and links to the supporting engineering documentation.

### Project Summary

The Automatic Pet Food Dispenser is designed to automate pet food dispensing through electronic sensing, monitoring, and control. The overall system uses a PIC18F57Q43 Curiosity Nano microcontroller and supporting electronic components to provide the necessary sensing and control functions.

My primary responsibility was the Optical Sensor Monitoring and Fault Detection subsystem. This subsystem monitors movement within the dispensing mechanism and identifies potential faults using an optical sensor, signal-conditioning circuitry, and microcontroller-based monitoring.

For additional information about the overall project, see the [Team 101 Project Website](https://egr304-2026-f-101.github.io/).

### My Contributions

My main contribution to this project was designing and developing the Optical Sensor Monitoring and Fault Detection subsystem. I worked on selecting the electronic components, designing the circuit, developing the PCB layout, programming the microcontroller, and testing the hardware.

Some of my specific contributions included:

- **Component Selection:** Selected the Vishay TCST1103 optical slot sensor, Microchip MCP6004-I/P operational amplifier, and 5 V voltage regulator based on the subsystem's electrical requirements, compatibility, and cost.
- **Circuit Design:** Developed the optical sensor signal-conditioning circuit and incorporated the voltage regulation, indicator LEDs, debugging button, and microcontroller connections.
- **Microcontroller Programming:** Developed and tested PIC18F57Q43 code using MPLAB X and the XC8 compiler. The program reads the optical sensor through the ADC and controls the subsystem's fault indication and debugging functions.
- **PCB Design:** Created the subsystem schematic and PCB layout using KiCad, including component placement, routing, footprints, connectors, and board design checks.
- **Hardware Testing:** Tested the assembled PCB, checked the regulated 5 V power supply, verified component connections, and worked through sensor signal and microcontroller debugging issues.
- **Engineering Documentation:** Prepared the bill of materials, power budget, schematic, PCB documentation, and supporting project files.

The following sections provide additional details about each part of my work:

### Datasheet Sections

1. [Block Diagram](https://caross10.github.io/caross10_EGR304_F26.github.io/01-Block-Diagram/Block-Diagram/) – Overview of the subsystem and its connections to the overall dispenser.
2. [Component Selection](https://caross10.github.io/caross10_EGR304_F26.github.io/02-Component-Selection/Component-Selection/) – Component comparisons, advantages, disadvantages, and final selection rationale.
3. [Bill of Materials (BOM)](https://caross10.github.io/caross10_EGR304_F26.github.io/03-BOM/BOM/) – Components, quantities, part numbers, suppliers, and costs.
4. [Schematic Design](https://caross10.github.io/caross10_EGR304_F26.github.io/04-Schematic/schematic/) – Electrical schematic and circuit connections for the subsystem.
5. [Power Budget](https://caross10.github.io/caross10_EGR304_F26.github.io/05-Power-Budget/Power-Budget/) – Power requirements and calculations for the subsystem.
6. [PCB Design](https://caross10.github.io/caross10_EGR304_F26.github.io/06-PCB/pcb/) – PCB layout, fabrication images, assembly photos, and design files.
7. [Hardware V2.0](https://caross10.github.io/caross10_EGR304_F26.github.io/07-Hardware-V2.0/Hardware-V2.0/) – Proposed hardware improvements and design changes for a future version of the subsystem.
8. [Resources](https://caross10.github.io/caross10_EGR304_F26.github.io/08-Resources/Resources/) – Final MPLAB X project.
