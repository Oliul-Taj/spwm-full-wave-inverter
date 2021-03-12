# SPWM Full-Wave Inverter

A single-phase inverter that makes a sine-like output from a DC supply. An Arduino generates two complementary sinusoidal PWM (SPWM) signals from a lookup table of pulse widths, which drive a MOSFET full bridge to produce AC. I helped with the firmware, the block diagram and the PCB.

Built in March 2021, PCB revised in January 2022.

The source code and project documents are not public because this work was done for someone else. This repo only shows what the project does, my part in it and some images.

![Block diagram](images/block-diagram.png)

## How it works
- SPWM pulse widths are stored in a table and played out on two pins, one for each half of the bridge
- The two outputs alternate so only one pair of MOSFETs conducts at a time
- Version 1 hard-coded each pulse; version 2 plays the pulse widths from an array, so the waveform can be changed by editing one table

![PCB](images/pcb.png)

## Stack
Arduino (ATmega328P), MOSFET H-bridge, custom PCB.
