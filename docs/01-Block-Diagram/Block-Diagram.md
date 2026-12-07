---
title: Individal Block Diagram
tags:
- EGR 304
- Block Diagram
---

## Overview
The purpose of this individual block diagram is to show the Optical Sensor subsystem for Team 101's Automatic Pet Food Dispenser. The subsystem monitors the dispensing mechanism to help determine whether it is operating correctly and detect potential faults during operation. The subsystem uses a regulated 5 V power supply and a PIC18F57Q43 Curiosity Nano as its primary microcontroller. A Vishay TCST1103 optical sensor detects changes in the optical path, and its output signal is conditioned by an MCP6004-I/P operational amplifier before being read by the PIC through the RA0/ADC1 input. The microcontroller processes the sensor readings to determine whether the expected operating conditions are being met. A debugging LED and push button support subsystem testing and troubleshooting, while a separate status LED provides visual feedback to the user about the dispenser's operating condition. When a fault is detected, the subsystem displays an error message and illuminates the red LED to alert the user. Connections to the other team subsystems are provided through the designated connector to support integration with the complete Automatic Pet Food Dispenser.

## Block Diagram 
![Individual Block Diagram](Individual%20Block%20Diagram.png)

## Final Block Diagram Description
The optical sensor monitoring subsystem is designed to monitor the movement of the pet food dispensing mechanism and identify potential faults during operation. The TCST1103 optical sensor detects changes in the dispensing mechanism's movement and sends a signal to the MCP6004 operational amplifier for signal conditioning. The conditioned signal is then sent to the PIC18F57Q43 microcontroller through pin RA1 (AN1), where it is monitored and processed. The microcontroller also receives motor feedback from the team's ribbon connector through pin RA0. Based on the sensor readings and feedback information, the microcontroller can identify abnormal conditions and provide a visual indication through the red fault LED connected to RD0. A debugging pushbutton connected to RD1 and a debugging LED connected to RD2 are also included to assist with testing and troubleshooting. The subsystem receives a regulated 5 V supply from the L7805 voltage regulator. Each component serves a specific purpose in monitoring the dispensing mechanism, processing sensor information, and providing fault indications. Together, these components allow the subsystem to monitor operation and alert the user when a potential dispensing problem is detected.
