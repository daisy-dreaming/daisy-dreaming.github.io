---
layout: post
title: Pulsed-Radar Transceiver PCB Prototype for Asteroid Tomography
subtitle: JIFRESSE Summer Internship | Jet Propulsion Laboratory (JPL), UCLA | Summer 2022
description: I designed a PCB prototype of a portable radar transceiver, with an analog-to-digital converter (ADC), an FPGA to perform coherent averaging to reduce SNR, and a Arduino Nano to send data over bluetooth.
skills:
  - Schematic Capture
  - PCB Layout
  - Altium Designer
  - Verilog
  - Arduino Nano
  - FPGA

main-image: /pcb_w_antenna.jpg
---

---
# Background
The purpose of this project, was to create a prototype PCB for a Radar transceiver that will be used to perform Pulsed-Radar Tomography on asteroids from a satellite. The design constraints were that it needed to be low power, and needed to use flight-safe components which limited selection of FPGAs and ADCs (analog-to-digital converter). This board features a MicroSemi FPGA, an ADC, a voltage-controlled crystal oscillator (VCXO), an Arduino nano, and a loop antenna.

{% include figure.html images="diagram.png; pcb_3d_render.png" caption="Transceiver PCB" sub_captions="Block diagram of transceiver PCB; 3D rendering of PCB" height=400 %}

# Design & Functionality
I did the schematic capture and PCB layout in Altium. The traces between the ADC and FPGA are length-matched and impedence-controlled to  $100 \Omega$ differential. LDO (low dropout) voltage regulators were used to produce the necessary power levels for the ADC, FPGA, and Arduino Nano. The ADC has a large copper pad in the center with vias connecting to other layers inside the board, to dissipate heat. The PCB was fabricated (pictured below) and tested by JPL scientists after I completed my internship, and found it to be fully functional.

{% include figure.html images="pcb_w_antenna.jpg" caption="Picture of assembled PCB with a loop antenna attached" height=400 %}

The transceiver reduces signal-to-noise ratio (SNR) by performing coherent averaging, which is essentially a periodic integration such that the received pulse signal is aligned in the sample window. Once the signals have accumulated enough, the data is sent to the Arduino, which then sends the data over low-power bluetooth.

{% include figure.html images="pulse.png" caption="An example pulse sample" height=400 %}

To correct any phase shifts between pulses, a PI-controller is implemented to send pulse-width modulation (PWM) signals to the VCXO to slow or speed the clock signal. The sample window is split in two and integrated accross both domains to determine if the pulse signal is too early or late, and the comparison is used as input to the PI-controller. 
