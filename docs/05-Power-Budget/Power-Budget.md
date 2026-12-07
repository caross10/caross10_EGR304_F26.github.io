---
title: Power Budget
---

## Overview

A power budget was prepared for the Optical Sensor Monitoring and Fault Detection subsystem of the Automatic Pet Food Dispenser to determine the current requirements of the major components and verify that the selected power supply can support the circuit. The budget includes the electrical requirements of the TCST1103 optical sensor, MCP6004 operational amplifier, PIC18F57Q43 Curiosity Nano board, indicator LEDs, push button, and L7805CV voltage regulator. The subsystem operates using a regulated 5 V power rail supplied by the L7805CV voltage regulator. An external DC power source connected through the PJ-102AH DC power jack supplies the regulator, which provides up to 1.5 A of output current. The combined current consumption of the components connected to the 5 V rail is estimated at 203 mA. A 25% safety margin was added, resulting in a total required current of 253.75 mA. The budget also calculates the remaining available current from the regulator and external power source, along with an estimated operating life of approximately 19.7 hours based on the 5,000 mAh capacity entered in the spreadsheet.

![Power Budget](Power%20Budget%20304.PNG)

## How the Power Budget Was Used

The power budget was used to estimate the total current required by the optical sensor monitoring subsystem. I identified the current requirements of each major component and added them together to determine the expected current consumption of the circuit. This helped verify that the selected power supply and voltage regulator could support the subsystem. The initial estimated current consumption was 203 mA. I then added a 25% safety margin to account for possible variations in component current requirements and provide additional capacity. This brought the estimated required current to 253.75 mA. Based on these calculations, the selected power supply and voltage regulator have sufficient current capacity for the subsystem. The power budget also helped identify the remaining available current and provided an estimate of battery operating time based on the capacity entered in the spreadsheet. Overall, this analysis helped confirm that the power requirements could be supported before completing the final hardware design.

## Conclusions

The power budget analysis indicates that the Automatic Pet Feeder's optical sensor monitoring subsystem can operate within the available power capacity of the selected 5V power supply. The estimated current consumption of the components connected to the 5V rail is 203 mA. Including a 25% safety margin, the total required current is 253.75 mA. The L7805CV voltage regulator, rated for up to 1.5 A, provides sufficient current capacity for the subsystem while leaving approximately 1,246.25 mA available. The selected external DC power source, rated at 5 A, also provides ample capacity to support the regulator and connected components. Based on these calculations, the power requirements are within the available supply capacity, with sufficient additional current available for reliable operation and potential future expansion.

## Resources

The completed power budget is available in the following formats:

- [*Power Budget PDF*](Power%20Budget%20304.pdf)
- [*Power Budget Excel Spreadsheet*](Power%20Budget%20304.xlsx)
