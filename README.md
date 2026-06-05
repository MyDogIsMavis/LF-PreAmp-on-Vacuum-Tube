# LF-Tube-Overdrive-Pedal

Vacuum tube-based audio overdrive pedal with clean and overdriven operating modes, passive tone control circuit.

The project combines analog tube amplification stages with a compact switching boost converter generating approximately 250 VDC from a 9 VDC input supply.

<p align="center">
  <img src="/images/assembled-pedal.jpg" width="45%">
</p>

<p align="center">
  Assembled prototype of the vacuum tube overdrive pedal.
</p>

## Table of Contents

* [Features](#features)
* [High Voltage Power Supply](#high-voltage-power-supply)
* [Audio Signal Path](#audio-signal-path)
* [Grounding and PCB Design](#grounding-and-pcb-design)
* [Future Improvements](#future-improvements)

## Features

* vacuum tube-based clean and overdriven audio channels
* 6N2P dual-triode amplification stage
* switching 9 V to 250 V DC-DC converter based on NE555, inductor and MOSFET transistor
* passive tone control circuit between amplification stages
* separated signal, power and logic ground domains using Net Tie star-ground connection
* standby switch for tube cathode warm-up
* custom PCB designed in Altium Designer

<p align="center">
  <img src="/images/pcb-layout.png" width="45%">
</p>

<p align="center">
Front and back PCB layout views from Altium Designer
</p>

<p align="center">
  <img src="/images/3D-model-front.png" width="45%">
  <img src="/images/3D-model-back.png" width="45%">
</p>

<p align="center">
 Front (left) and back (right) views of the PCB 3D model
</p>

<p align="center">
  <img src="/images/manufactured-pcb-front.jpg" width="45%">
  <img src="/images/manufactured-pcb-back.jpg" width="45%">
</p>

<p align="center">
  Front side (left) and back side (right) of the manufactured PCB
</p>

## High Voltage Power Supply

The project uses a boost DC-DC converter generating approximately 100–250 VDC from a low-voltage 5–9 VDC input source.

The converter is based on:

* NE555 timer controller
* IRF630 MOSFET switching transistor
* inductive energy storage topology

During operation, energy is periodically accumulated in the inductor and transferred to the output through a high-voltage rectifier diode and filtering capacitor.

The converter topology was adapted from publicly available reference designs and integrated into the project PCB for powering the anode circuitry of the 6N2P vacuum tube.

## Audio Signal Path

The audio signal from the guitar pickup enters the pedal through input connector XS1 and passes through the input resistor network defining the input impedance of the circuit.

The signal is then applied to the control grid of the first triode section of the 6N2P vacuum tube, where the input signal modulates the anode current and produces voltage amplification.

After the first amplification stage, the signal is routed through switch K1, allowing selection between:

* clean channel
* overdrive channel

In clean mode, the signal is routed directly to the output stage.

In overdrive mode, the signal passes through a passive tone control circuit based on RC filtering principles. Resistors R5 and R6 adjust tone response and gain level respectively.

The signal is then applied to trimming resistor R8, which acts together with the tube input capacitance to form a low-pass filtering stage helping suppress high-frequency noise and unwanted oscillations.

The processed signal is applied to the grid of the second triode stage for additional amplification and harmonic overdrive generation.

Finally, the signal passes through master volume resistor R11 and is routed to output connector XS2.

## Grounding and PCB Design

The PCB was designed in Altium Designer with special attention given to grounding topology and separation of analog and switching power circuitry.

Separate ground domains were implemented for:

* audio signal path
* high-voltage power stage
* switching control circuitry

Ground domains are connected using Net Tie elements in a star-ground configuration to reduce switching noise coupling into the audio signal path.

Additional attention was given to:

* routing of high-voltage traces
* separation of switching and analog sections
* reduction of noise-sensitive signal paths
* practical mixed-signal PCB layout experience

The currently manufactured PCB revision slightly differs from the latest project files. After practical assembly experience, several improvements were introduced into the design, including optimized pad sizes, drill dimensions and updated PCB markings.

## Future Improvements

* improved PCB routing optimization
* additional filtering of switching power supply noise
* dedicated regulated heater supply
* improved shielding and grounding layout
