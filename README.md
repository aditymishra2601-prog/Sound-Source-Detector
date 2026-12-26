# Sound-Source-Detector
An analog electronics-based sound source detection system using microphone sensors, LM324, LM339 comparators and Active Low SR latches.
# Sound Source Detector

## Overview
An analog electronics-based sound source detection system designed to identify the direction of incoming sound using four microphone sensors positioned in the North, South, East and West directions.

## Objectives
- Detect the direction of an incoming sound.
- Process microphone signals using analog circuitry.
- Identify the dominant sound direction.
- Indicate the detected direction using LEDs.

## Components Used
- 4 Microphone Sensors
- LM324 Op-Amp
- LM339 Comparators
- 74HC279 Latch IC
- 555 Timer
- Resistors and Capacitors
- LEDs

## Working Principle
The microphone sensors capture incoming sound signals from different directions. These signals are amplified and filtered using the LM324. The LM339 comparator stage compares the signal levels to determine the dominant direction. The latch stores the detected output, which is represented through directional LEDs.

## Circuit Design
See the `Schematic` folder for the circuit diagram and source files.

## PCB Design
See the `PCB` folder for the PCB layout and manufacturing files, if applicable.


## Future Improvements
- Improved directional accuracy.
- Noise rejection and signal conditioning.
- Optimisation of microphone sensitivity.
- Compact PCB implementation.
