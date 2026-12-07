---
layout: post
title: ME0 OptoHybrid Acceptance Testing + Additional Accomplishments
subtitle: Research & Development Engineer 1 | UCLA Physics & Astronomy Department
description: As a R&D Engineer 1 at UCLA in the Physics & Astronomy Department, I led the manufacturing and acceptance testing of over 1000 PCB's, that will be used in the ME0 Detector for the CMS Experiment at the Large Hadron Collider (LHC). Additionally, I developed two PCB's for updating the teststand for an older FPGA data board.
skills:
  - PCB Testing
  - PCB Design
  - Python Scripting
  - Electronics Tests
  - VHDL Firmware
  - Python
  - Vivado
  - Raspberry Pi
  - Circuit Debugging
  - Micro-Soldering (repairs and assembly)
  - Testing & Shipping Protocols

main-image: /ucla_teststand.jpg
---

---

# Background
## CMS, Gas-Electron-Multiplier (GEM) Detectors, and ME0 Overview

{% include figure.html images="cms_cross-section.png, me0_stack.png" height="400" caption="CMS ME0 Detector System Overview [pictures sourced from CMS documentation]" sub_captions="Cross-section of CMS, ME0 Detector Stack" height="300" %}

The ME0 detector is the most far forward of its class of Gas Electron Multipliers (GEM), meaning it is the closest detector to the beamline within the endcaps. Its addition is part of the LHC High Luminocity (LHC-HL) upgrades. One stack consists of six layers of GEM scintilators and electronic boards, and each endcap has 18 petals.

{% include figure.html images="gem_electron_microscope.png, gem_hole.png" height="400" caption="GEM Foil Architecture [pictures sourced from CMS documentation]" sub_captions="Scanning Electron Microscope (SEM) picture of GEM foil, Rendering of GEM foil hole" %}

A single GEM layer is a metal foil at High Voltage (HV) with microscopic perforations which concentrate the electric field. When a charged particle passes through the detector it ionizes the gas inside the chamber and the electrons produced by ionization travel through the holes and multiply due to the high E field. A typical GEM detector consists of a drift cathode (solid metal foil), three GEM foils at decreasing HV levels to move the electrons towards the Readout Board (nominally at GND) consisting of traces which pick up the signal through induction and are then amplified and read out as discrete channels by an Analog-to-Digital Converter (ADC).

{% include figure.html images="gem_stackup.png" height="300" caption="GEM Layer Stackup [picture sourced from CMS documentation]" %}

{% include figure.html images="me0_geb.png" height=500 caption="Picture of GEM Electronics Board (GEB) with labels for various electronics modules" %}

The GEM Electronics Board (GEB) is a base plate PCB that provides interconnects for the ME0 OptoHybrid (OH) boards and VFAT ADC modules, and power from the bPOL DC-DC converters. The GEB is split into a Narrow and Wide panel, with each panel hosting 2 OH modules, 12 ADC modules, and 3 DC-DC modules (1.2VD, 1.2VA, and 2.5V).

## ME0 OptoHybrid (OH), aka ASIAGO (ASIC And Gigabit Optics)
{% include figure.html images="OH_diagram.png, me0_oh_top.png, me0_oh_bottom.png" height=300 caption="ME0 OptoHybrid (OH)/ASIAGO Board" sub_captions="Block diagram of ME0 OH, Top view of ME0 OH, Bottom view of ME0 OH. The VTRx+ is a small module that plugs into the OH" %}

The OH board provides readout interfaces for six frontend VFAT ADC modules. It has two lpGBT ASICs configured as main (M) and secondary (S) chips, and a VTRx+ optical-electric transceiver module. The VTRx+ sends and receives data over fiber optic cables, using two uplinks (one for each lpGBT chips), and one downlink, in addition to converting between electrical and optical signals to/from the lpGBTs. Each lpGBT chip takes data from three VFAT modules and serializes it to be sent to the backend via the two VTRx+ uplinks. The main lpGBT chip receives data from the VTRx+ downlink, and sends it in serial to the secondary chip.

## QUESO Tester Board (QUalification of Electrical Signals and Optics)
{% include figure.html images="quesos.jpg" height=400 caption="Picture of 8 QUESO PCBs mounted on aluminum plates" %}

In order to perform a pseudo-random-bit-sequence (PRBS) bit-error-rate (BER) test at the full operational speed of 40 MHz - the VFAT electronic modules on the GEB cannot perform a loopback test at full speed - we employed the QUESO tester board which has 3 FPGAs on board. The FPGAs additionally perform a unique XOR bitmask encryption on each electrical link (e-link) to ensure that if any are shorted, they cannot artificially pass the BER test from crosstalk. The encryption is performed by XOR-ing a unique key at the byte level, and is then de-encrypted by the backend.

## Anode Local Charge Track (ALCT) Electronics Board
### Cathode Strip Chambers (CSC)
CSCs are another detector type used in CMS, that actually predates the GEM detectors. They use positively charged anode wires, and negatively charged cathode strips oriented perpendicular to each other, to deduce 2D position data and fast temporal data with minimal processing. 

### Anode Local Charge Tracks (ALCT)
ALCTs are a processing method that finds clusters and reconstructs particle trajectories across the multiple layers of CSC detectors.

The ALCT electronics board (ALCT Board) provides readout for the anode wires.
{% include figure.html images="alct_w_labels.png" height="400" caption="Picture of the ALCT board" %}

The ALCT Board has an FPGA module on-board that does pre-processing of the incoming data including the clustering algorithm to find the tracks. Additional processing is done using the latency of the signals from the anode wires to deduce more accurate timing data. This data is then combined with data from the cathodes to detect events.

# ME0 OH Acceptance Testing
{% include figure.html images="ucla_teststand_w_labels.png" height="400" caption="Picture of the ME0 OptoHybrid (OH) teststand at UCLA. Not pictured here: Outgoing table for packing and shipping boards to CERN Storage cabinets with locks for PCB’s and misc. lab supplies" %}

I set up the lab room pictured above with the help of my colleagues at UCLA. I procurred and set up lab equipment and parts, including but not limited to ESD mats and wristbands, desktop computers, power supplies, a digital microscope, power cables, fiber optic cables, and wiring. I installed the ESD mats - grounding them to outlets - and set up the power cables and fiber optics with cable ties to manage clutter.

Before testing began we outlined clear and comprehensive acceptance criteria:
1. Visual inspection w/ microscope
2. No electrical "shorts" on 1.5V or 2.5V power, measured using a multi-meter
3. QUESO Testing
  - Full-speed PRBS BER Test down to $<10^{-12}$ w/ FPGA loopback
4. GEB Testing
  - Communication with VFATs
  - Downlink + Uplink BER Test down to $<10^{-12}$ w/ VFAT loopback (not full speed)
  - VFAT (DAQ) measurements (noise, crosstalk, phase)
  - ADC measurements (voltage, current, temperature)
  - Power cycling w/ programmable PWR supply (50 power cycles)

I automated all electrical tests using python scripts - 1 for QUESO testing, 1 for GEB tests, and 1 for power cycling (also on the GEB). Completed results would be uploaded to a database by test batch (8 boards), and we kept physical, paper logs in the lab that we would fill out during each test to keep track of boards that passed or not by serial numbers.

{% include figure.html images="packing.png" height="400" caption="Diagram of proposed packaging scheme" %}

We put a lot of thought and scrutiny into our shipping methods, because the last thing we wanted was for the boards to get damaged during international shipping, after doing extensive testing to guarantee these boards will operate for decades. Our initial scheme pictured above actually had a couple drawbacks that came up during talks with other CMS scientists and reviews. 1) The additional pink dissipative/resistive bags are redundant and could potentially decrease the effectivity of the ESD protective bags, which already have dissipative layers on the inside. 2) In order to ship upwards of 1000 boards, we needed to fit more boards in each box, especially since they were to be put in storage at CMS in the same boxes. So, we instead layered 3 sets of 8 boards horizontally, sandwitched by the pink protective, dissipative foam, in addition to pink foam lining the walls of the box.