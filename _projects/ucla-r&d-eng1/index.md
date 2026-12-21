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

{% include figure.html images="cms_cross-section.png; me0_stack.png" height="300px" caption="CMS ME0 Detector System Overview [pictures sourced from CMS documentation]" sub_captions="Cross-section of CMS; ME0 Detector Stack" height="300" %}

The ME0 detector is the most far forward of its class of Gas Electron Multipliers (GEM), meaning it is the closest detector to the beamline within the endcaps. Its addition is part of the LHC High Luminocity (LHC-HL) upgrades. One stack consists of six layers of GEM scintilators and electronic boards, and each endcap has 18 petals.

{% include figure.html images="gem_electron_microscope.png; gem_hole.png" height="300px" caption="GEM Foil Architecture [pictures sourced from CMS documentation]" sub_captions="Scanning Electron Microscope (SEM) picture of GEM foil; Rendering of GEM foil hole" %}

A single GEM layer is a metal foil at High Voltage (HV) with microscopic perforations which concentrate the electric field. When a charged particle passes through the detector it ionizes the gas inside the chamber and the electrons produced by ionization travel through the holes and multiply due to the high E field. A typical GEM detector consists of a drift cathode (solid metal foil), three GEM foils at decreasing HV levels to move the electrons towards the Readout Board (nominally at GND) consisting of traces which pick up the signal through induction and are then amplified and read out as discrete channels by an Analog-to-Digital Converter (ADC).

{% include figure.html images="gem_stackup.png" height="300" caption="GEM Layer Stackup [picture sourced from CMS documentation]" %}

{% include figure.html images="me0_geb.png" height=500 caption="Picture of GEM Electronics Board (GEB) with labels for various electronics modules" %}

The GEM Electronics Board (GEB) is a base plate PCB that provides interconnects for the ME0 OptoHybrid (OH) boards and VFAT ADC modules, and power from the bPOL DC-DC converters. The GEB is split into a Narrow and Wide panel, with each panel hosting 2 OH modules, 12 ADC modules, and 3 DC-DC modules (1.2VD, 1.2VA, and 2.5V).

## ME0 OptoHybrid (OH), aka ASIAGO (ASIC And Gigabit Optics)
{% include figure.html images="OH_diagram.png; me0_oh_top.png; me0_oh_bottom.png" height="300px" caption="ME0 OptoHybrid (OH)/ASIAGO Board" sub_captions="Block diagram of ME0 OH; Top view of ME0 OH; Bottom view of ME0 OH. The VTRx+ is a small module that plugs into the OH" %}

The OH board provides readout interfaces for six frontend VFAT ADC modules, featuring two lpGBT ASICs configured as a main (M) and secondary (S) chip, and a VTRx+ optical-electric transceiver module. The VTRx+ sends and receives data over fiber optic cables, using two uplinks (one for each lpGBT chips), and one downlink, in addition to converting between electrical and optical signals to/from the lpGBTs. Each lpGBT chip takes data from three VFAT modules and serializes it to be sent to the backend via the two VTRx+ uplinks. For each VFAT module that the lpGBT is connected to, there are 9 data input electrical links (e-links) from the VFAT (8 for data, and one trigger). For ouputs going to the VFAT, there is one data e-link that is used for sending configuration data, along with a reset, and clock e-link. The main lpGBT chip receives data from the VTRx+ downlink, and sends it in serial to the secondary chip.

## QUESO Tester Board (QUalification of Electrical Signals and Optics)
{% include figure.html images="quesos.jpg" height=400 caption="Picture of 8 QUESO PCBs mounted on aluminum plates" %}

In order to perform a pseudo-random-bit-sequence (PRBS) bit-error-rate (BER) test at the full LHC operational speed of 40 MHz - the VFAT electronic modules on the GEB cannot perform a loopback test at full speed - we employed the QUESO tester board, which has 3 FPGAs on board. The FPGAs additionally perform a unique XOR bitmask encryption on each e-link to ensure that if any are shorted, they cannot artificially pass the BER test from crosstalk. The encryption is performed by XOR-ing a unique key at the byte level, and is then de-encrypted by the backend.

## Anode Local Charge Track (ALCT) Electronics Board
### Cathode Strip Chambers (CSC)
CSCs are another detector type used in CMS, that actually predates the GEM detectors. They use positively charged anode wires, and negatively charged cathode strips oriented perpendicular to each other to deduce 2D position data and fast temporal data with minimal processing. 

### Anode Local Charge Tracks (ALCT)
ALCTs are the processing method that finds clusters and reconstructs particle trajectories across the multiple layers of CSC detectors' anode wires, along with timing data.


{% include figure.html images="alct_w_labels.png" height="300px" caption="Picture of the ALCT board" %}

The ALCT electronics board (ALCT Board) provides the readout and does the processing for the anode wires. The ALCT Board has an FPGA module on-board that does pre-processing of the incoming data including the clustering algorithm to find the tracks. Additional processing is done using the latency of the signals from the anode wires to deduce more accurate timing data. This data is then combined with data from the cathodes to detect events.

# ME0 OH Acceptance Testing
## Teststand
{% include figure.html images="ucla_teststand_w_labels.png" height="300px" caption="Picture of the ME0 OptoHybrid (OH) teststand at UCLA. Not pictured here: Outgoing table for packing and shipping boards to CERN, Storage cabinets with locks for PCBs, and misc. lab supplies" %}

I set up the lab room pictured above with the help of my colleagues at UCLA. I procurred and set up lab equipment and parts, including but not limited to ESD mats and wristbands, desktop computers, power supplies, a digital microscope, power cables, fiber optic cables, and wiring. I installed the ESD mats - grounding them to outlets - and set up the power cables and fiber optics with cable ties to manage clutter.

## Testing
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

I automated all electrical tests using python scripts - 1 for QUESO testing, 1 for GEB tests, and 1 for power cycling (also on the GEB). Completed results would be uploaded to a database by test batch (8 boards), and we kept physical, paper logs in the lab that we would fill out during each test to keep track of boards that passed or not by serial numbers. We (myself, a post-doc, and 2-3 undergraduate and recent grads) tested around 1300 PCBs all together, taking turns in shifts to maximize the number of tests we could run in a day, since the tests took around 4 hours to complete.

During the course of our tests, we found a few somewhat serious issues that we were able to resolve:

### 1. Some lpGBT chips didn't configure when powered on

We initially noticed the issue when a small amount of boards would fail the power cycle test, intermittently failing to configure when powered on, and some that would never configure. These boards were marked as not meeting acceptance criteria and had to be remade, but we first needed to find the root cause. In order to debug the issue, I connected a high-speed oscilloscope with a differential probe to the power signals (micro-soldering leads onto a surface mount capacitor) on the GEB. We were then able to see that there were voltage spikes on the power rails going to the OH boards. We also noticed that the spikes were only present when using an older version of the bPOL DC-DC buck converter modules, and the newer version had a slow ramp period before turning on with minimal voltage spikes.

Talking with the lpGBT team at CERN, we were told that the chips that are sensitive to voltage spikes likely had a small manufacturing defect so we had our PCB manufacturer replace these boards. But the issue still remained that there should not be these large voltage spikes, and we could not guarantee that only the newer bPOL version would be used. We tried several different reset configurations on the OH boards themselves by de-soldering/soldering resistors (also micro-soldering SMD components), as well as configurations on the GEB, and the only solution we found was to use a different power supply that happened to have a slower turn-on speed. This led to the next issue:

### 2. Bad bPOL configuration on the GEB
The bPOL buck converters required an RC filter on the enable input for stability, and it turned out that the values on the GEB were too low. When we increased the component values of the RC filter, this slowed down the turn-on and produced the desired smooth power ramp up and down, without needing a slower power supply. It turned out that the RC filter did not meet the necessary time constant spec for the older bPOL modules but did for the newer modules. We chose a higher component values accordingly, that would satisfy both modules while not overly compensating and slowing down the power sequence too much. We contacted the team that is manufacturing the GEBs and they accepted the proposed new components into their design revisions. We also switched to a programmable power supply for our power-cycle test, since it was more reliable than our relay board and it could be programmed to slowly ramp up/down the voltages for an added protection for the lpGBTs.

{% include figure.html images="scope.jpg" height="300px" caption="Oscilloscope plot using the programmable power supply. Green - 8V input power, Blue - 1.2V enable signal, Yellow - 1.2V output" %}

### 3. Etching defects from manufacturer
During our visual inspection under the microscope, we found a large subset of boards had what appeared to be much thinner traces. We ended up accepting these boards since they functioned fine and passed all tests, and there were no obvious discontinuities in the copper thickness that could cause reflections and noise. However, a few boards had severe manufacturing defects such as cut traces and delamination, and a subset of PCBs had copper etching defects of jagged edges on the traces. Our original production batch was around 900 PCBs, and we had the manufacturer remake around 400 boards. For boards that didn't have lpGBT issues, we had our manufacturer re-ball and swap the lpGBT chips to the new boards.

## Shipping
{% include figure.html images="packing.png" height="300px" caption="Diagram of proposed packaging scheme" %}

We put a lot of thought and scrutiny into our shipping methods, because the last thing we wanted was for the boards to get damaged during international shipping, after doing extensive testing to guarantee these boards will operate for decades. Our initial scheme pictured above actually had a couple drawbacks that came up during talks with other CMS scientists for reviews. 1) The additional pink dissipative/resistive bags are redundant and could potentially decrease the effectivity of the ESD protective bags, which already have dissipative layers on the inside. 2) In order to ship upwards of 1000 boards, we needed to fit more boards in each box, especially since they were to be put in storage at CMS in the same boxes. So, we instead layered 3 sets of 8 boards horizontally instead of vertically, sandwitched by layers of pink protective, dissipative foam, in addition to pink foam lining the walls of the box.

# Firmware

Another responsibility of mine was contributing to the backend firmware, as well as maintaining our local firmware that we used for testing with the QUESO boards, in addition to the QUESO's FPGA firmware (3 FPGAs on each QUESO board).

## S-Bit Injection Module for Backend

One of my most significant tasks for the backend firmware was implementing a module that could inject S-bit data from the computer (software), bypassing the incoming data from the electronics and allowing for testing the clustering and segment-finding firmware without needing access to a GEM scintillator/detector or particle (radiation) source.

S-bits are a subset of the full data, created by taking the OR of neighboring channels. This reduction in data allows is why S-bits are used for triggering, and the full data is only sent when I trigger is set off. The segment finding algorithm uses a clustering algorithm for each layer, then finds possible tracks across the multiple layers, where clusters align on at least 4/6 layers. To increase speed and decrease computations, the clusters and tracks are found by matching to a set of pre-determined patterns. 

{% include figure.html images="dataflow.svg; chamber-track.svg" height="300px" caption="Segment finding" sub_captions="Diagram of the data flow for the segment finding algorithm in the backend; Diagram showing an example particle trajectory with the affected channel strips highlighted" %}

I used a set of FIFOs (First-In-First-Out Buffer, a.k.a. Queue, or Ring Buffer) to buffer the data coming from software, dedicating one FIFO to each VFAT. Once all data has been written to the FIFOs (depth of up to 512 consecutive events), the data is read out in-sync, and a MUX switches to the FIFO data to inject into the clusterizer module. The software interfaces with the firmware through access to registers on the FPGA. Two registers (MSB & LSB) store the raw data for a single VFAT (64 S-bits), and an additional register stores all the control signals, including OH-VFAT selection, R/W enables, empty & full flags (OR-ed accross all FIFOs), and data count. We used a python script to test the firmware, taking simulation data from a file, injecting the data, then reading back the clusters and checking that they match the expected clusters.

{% include figure.html images="S-Bit Injection Schematic.svg" height="300px" caption="Block diagram of S-bit injection firmware/software" %}

## XOR Bitmask Encryption, and crosstalk test on QUESO

The way we previously performed the loopback BER test on the QUESO boards had a few minor, potential drawbacks. The data coming from the backend is sent to the QUESO board via the downlink e-links (to the VFATs nominally), and the FPGA copies this data, byte-by-byte onto all e-links as inputs to the lpGBTs. This opens up a vulnerability to false-positive type errors, if one e-link is not functioning correctly but a short could potentially still mask the problem, or if there is crosstalk (data from adjacent pins shows up due to coupling) but we wouldn't be able to tell since the same data is sent on all e-links anyway.

In order to definitively test that none of these potential flaws are present, we decided to add a unique encryption to each e-link by applying unique XOR bitmask to each e-link, such that all the bytes being sent are different accross all the e-links on an OH. The bitmask formula is shown bellow, where $D$ is the loopback data, $B_{mask}$ is the bitmask ($[7\ldots 0]$ represents one byte of data), $N_{FPGA}$ is the FGPA ID (0 - 2), $N_{VFAT}$ is the VFAT ID (0, or 1), $N_{GBT}$ is the GBT number (0 = M, 1 = S), and $N_{elink}$ is the e-link number (0 - 9). 

$$
\begin{gather}
D_{enc}[7\ldots 0] = D[7\ldots 0] \oplus B_{mask}[7\ldots 0] \\
B_{mask} = 64\cdot N_{FPGA} +  16\cdot N_{VFAT} + 9\cdot N_{GBT} + N_{elink}
\end{gather}
$$

There are 10 elinks for only two VFATs per OH, because two VFATs send a Start-of-Transmission (SOT) signal. In the QUESO firmware, the SOT elinks do not have a bitmask applied and the data is passed on as normal, since the SOT signals are largely ignored in the bac.

This was the baseline for implementing the bitmask, but this did not go as smoothly as we hoped. When I tried to just add this, none of the data could be recovered in the backend for the BER test. This is due to a quirk in how the lpGBTs serialize the incoming data, that there can be an arbitrary bit shift for each e-link. This is already accounted for in the backend, but when adding the encryption I did not account for any rotation on the data received by the FPGAs before applying the encryption. To work around this, I added a second bit shift prior to decoding (by applying the same XOR bitmask), in addition to the original bit shift after. This way the bytes are decoded at an arbitrary bit rotation that aligns with what the QUESO FPGAs received, then rotated again to the correct orientation.

In addition to the BER test with added encryption, we also added a dedicated crosstalk test, that would only loopback data on one e-link at a time, and search for data on any other channels. The QUESO boards communicate with the backend through a Raspberry Pi, over SPI. So, I added a SPI register for enabling a specific channel, and added a mux to select the loopback data for one channel and 0's for the rest, or all channels on.

In our testing, we luckily never had these problems show up. Even when testing on a board where we intentionally shorted two adjacent pins together, both channels were still functional with no crosstalk. This is possible because each e-link uses differential signaling (one channel is inverted and the signal is measured using the difference across the two channels), which was resilient to the short. However, these additions gave us added certainty regarding the reliability of the boards.

# Updating ALCT Board Teststand

The old ALCT Board teststand used a Windows XP computer with a parallel port, and a custom PCB for interfacing with the FPGA over JTAG. The custom PCB buffers the single-ended parallel port signals and converts to differential signals. The teststand needs to be able to program the ALCT Board's FPGAs, and perform tests using boundary scans. The main loopback test that needs to be performed on the ALCT Boards also required a hand-soldered cable that converted a 40-pin ribbon cable to a 50-pin SCSI port, with specific, custom wiring. To update the teststand, I made two PCBs to update the system to use a Raspberry Pi.

## FETA (Front-End Tester Adapter)
This was a simple 2-layer PCB to replace the hand soldered cables, and allowed for the use of standard cables. The traces are impedence matched to 100 $\Omega$ differential, and length matched.

{% include figure.html images="feta_layout.png; feta_pic.jpg; feta_on_alct.jpg" height="300px" caption="FETA PCB" sub_captions="Screenshot of the PCB layout, showing the wiring of the traces; Picture of the assembled FETA PCB; Picture of the FETA PCB attached to the ALCT, performing the loopback test" %}

## CoTIJA  (Communication and Test Interface over JTAG for ALCT-board)
{% include figure.html images="pihat_diagram.svg" height="300px" caption="Block diagram of CoTIJA board" %}

This PCB is a Pi-HAT that buffers single-ended to differential signals, and additionally has a 4-bit D-flip-flop that selects between multiple JTAG channels on the ALCT, for interfacing with the main FPGA module, or the "slow-control" FPGA on the ALCT Board itself. The flip flop is necessary because the ALCT board has a different voltage level than the RPi, so it is used to level-shift. This PCB was designed to replace the previous custom PCB that interfaced between the parallel port to the JTAG port.

{% include figure.html images="cotija_angle.png; cotija_top.png; cotija_bottom.png" height="300px" caption="CoTIJA PCB rendering" sub_captions="Angled view; Top view; Bottom view" %}

Because some of the FPGAs on the ALCT are legacy chips, modern FPGA programs such as Vivado don't have capability to program or test the FPGAs using a boundary scan, hence the Windows XP computer remaining in use for so long. I wrote custom python software to "bit-bang" the JTAG protocal, including a state machine for the TAG controller. This allowed us to use previous test scripts, with just updating the lower level pin control to be compatible with the RPi.