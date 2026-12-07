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


