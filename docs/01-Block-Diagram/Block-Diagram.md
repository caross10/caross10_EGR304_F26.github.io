---
title: Individual Block Diagram
tags:
- EGR 304
- Block Diagram
---

## Overview
The Optical Sensor Monitoring subsystem is part of Team 101's Automatic Pet Food Dispenser. Its purpose is to monitor the dispensing mechanism and identify potential faults during operation. The subsystem uses a regulated 5 V power supply and a PIC18F57Q43 Curiosity Nano microcontroller. The Vishay TCST1103 optical sensor detects changes in the dispensing mechanism's movement, while the MCP6004-I/P operational amplifier conditions the sensor signal before sending it to the microcontroller through RA1/AN1. Motor feedback from the team's ribbon connector is received through RA0. Each component contributes to the overall operation and reliability of the dispenser. The optical sensor provides movement detection, and the operational amplifier conditions the signal so the microcontroller can process it. The PIC18F57Q43 monitors the optical sensor and motor feedback signals to identify potential operating faults. When an abnormal condition is detected, the red fault LED connected to RD0 provides a visual alert. The debugging LED connected to RD2 and pushbutton connected to RD1 support testing and troubleshooting. The L7805 voltage regulator supplies the required regulated 5 V to the subsystem components. Together, these components allow the subsystem to monitor dispensing activity, process feedback, and communicate potential faults. This supports the team's overall requirement of developing an automatic pet food dispenser that can monitor its operation and alert users when problems occur.

## Block Diagram 
![Individual Block Diagram](Individual%20Block%20Diagram.png)

## How Each Block Meets Product Requirements

**5 V Power Supply and Voltage Regulation**

The voltage regulator provides a stable 5 V supply to the subsystem components. This allows the optical sensor, operational amplifier, and microcontroller to receive the power they need for reliable operation.

**Optical Sensor**

The Vishay TCST1103 detects changes in the optical path as the dispensing mechanism moves. This allows the subsystem to monitor movement and identify situations where the mechanism may not be operating as expected.

**Signal Conditioning**

The MCP6004-I/P operational amplifier conditions the optical sensor output before it reaches the microcontroller. This helps provide a usable signal for the PIC to monitor and process.

**Microcontroller**

The PIC18F57Q43 processes the optical sensor signal through RA1/AN1 and receives motor feedback through RA0. It uses this information to monitor the dispensing mechanism and identify potential faults.

**Fault and Status Indicators**

The red fault LED connected to RD0 alerts the user when an abnormal condition is detected. The debugging LED connected to RD2 provides feedback during testing, while the pushbutton connected to RD1 supports subsystem troubleshooting.

**Team Integration**

The ribbon connector allows the optical monitoring subsystem to communicate with the other team hardware. Receiving motor feedback helps the subsystem monitor dispensing activity as part of the complete automatic pet food dispenser.

## Block Diagram Source Files

The following ZIP contains the original editable draw.io diagram and the final PNG image.

[Download Individual Block Diagram Source Files](Individual_Block_Diagram_Source.zip)
