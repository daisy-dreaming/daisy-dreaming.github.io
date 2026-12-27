---
layout: post
title: Raspberry Pi Pico-Based Electronic Valve Instrument (EVI) MIDI Controller
subtitle: Personal Project
description: I am working on designing and building an EVI, which is essentially an electronic trumpet that can be used similarly to how a keyboard would work. I am designing PCBs, and 3D printed parts for the enclosures.
skills:
  - PCB Design
  - KiCad
  - 3D Modeling
  - FreeCAD
  - 3D Printing

main-image: /octave_canister_long.png
---

---

# Background

An Electronic Valve Instrument (EVI) is a MIDI controller or music synth that mimics how a physical valve/brass instrument, such as a trumpet, would play. I am basing my design upon the original Steiner EVI, which is well documented [here](https://www.patchmanmusic.com/NyleMIDIEVI.html), as well as the [NuEVI](https://berglundinstruments.com/nuevi-trumpet-horn-tuba-fingering-instrument/), and similarly, my EVI will be a USB MIDI controller with no sound synthesis capabilities as of now. However, I am designing my EVI entirely from scratch, particularly 3D printed parts and PCBs, and am using previous designs by others solely as inspiration. Notably, my design for the "octave canister" diverges from previous designs, by using a optical rotary encoder, instead of metal roller contacts, controlled by the thumb position. I am also writing my own [codebase](https://github.com/daisy-dreaming/evi-pico) in C for a Raspberry Pi Pico microcontroller, which takes the inputs, translates to MIDI data, and sends the data over USB or via low-power bluetooth. The EVI will also include (not limited to) capacitive touch pads for the keys, breath and bite sensors, and an LCD screen with a menu for adjusting settings.

# Octave Canister
The octave canister is a small cylinder at the back of the instrument that can rotate (constrained to a set range) to select between 8 octaves. The cylinder houses two aligned PCBs, outlined below, and an optical filter to encode Gray Code binary digits.

## PCBs
The first PCB has four photo-transistors that connect to a shift register (4 parallel bits in - 1 serial out) for sending data upstream to the RPi Pico. The least significant bit is manually switched between the photo-transistor or a single capacitive touch sensor, which would act as the 4th valve key - dropping the pitch by a fourth. The second PCB just has 4 LEDs that must be aligned with the 4 photo-transistors. Both PCBs are manufactured as a single board that can be snapped in half.

{% include figure.html images="pcb_angle.png; pcb_top.png; pcb_bottom.png" height=200 caption="3D renderings of PCBs" sub_captions="Side-angle view; Top view; Bottom view" %}

## 3D Printed Parts

To encode the bits, a physical filter is place between the two PCBs which is the portion that actually rotates while the PCBs are stationary. The top and bottom caps have standoffs built into the part, and a center axle locks the two caps together to align the PCBs. The filter snaps into the cylinder which rotates freely about the central axle. A metal contact with a cover, slide into the top cap, and a metal screw attached to a wire on the inside of the canister, is soldered to the top PCB touch sensor pad. All the parts use snap-fit connections to either lock in place or snap together but allow free rotation, such as the cylinder. 

{% include figure.html images="octave_canister.png; filter.png" height=300 caption="3D renderings of housing parts" sub_captions="Exploded view of all octave canister parts; Gray code optical filter" %}

To ensure proper switching of the filter, a normal binary encoding would not be precise enough since multiple bits could change at slightly different times producing "glitchy" octave jumps. To correct for this, I used a Gray Code binary encoding, that only allows one bit to change off-on at a time. The bits are then interpreted by the RPi and essentially de-encrypted to get the actual octave number (0 - 7).

### Gray Code - Binary Encoding Table
| Gray Code | Binary | Decimal |
| :--- | :---: | ---: |
| Centered | Centered | Centered |
| 000 | 000 | 0 |
| 001 | 001 | 1 |
| 011 | 010 | 2 |
| 010 | 011 | 3 |
| 110 | 100 | 4 |
| 111 | 101 | 5 |
| 101 | 110 | 6 |
| 100 | 111 | 7 |

<table>
  <thead>
    <tr>
      <th>Gray Code</th>
      <th>Binary</th>
      <th>Decimal</th>
    </tr>
  </thead>
  <tbody>
    <!-- 0 -->
    <tr>
      <td>000</td>
      <td>000</td>
      <td>0</td>
    </tr>
    <!-- 1 -->
    <tr>
      <td>001</td>
      <td>001</td>
      <td>1</td>
    </tr>
    <!-- 2 -->
    <tr>
      <td>011</td>
      <td>010</td>
      <td>2</td>
    </tr>
    <!-- 3 -->
    <tr>
      <td>010</td>
      <td>011</td>
      <td>3</td>
    </tr>
    <!-- 4 -->
    <tr>
      <td>110</td>
      <td>100</td>
      <td>4</td>
    </tr>
    <!-- 5 -->
    <tr>
      <td>111</td>
      <td>101</td>
      <td>5</td>
    </tr>
    <!-- 6 -->
    <tr>
      <td>101</td>
      <td>110</td>
      <td>6</td>
    </tr>
    <!-- 7 -->
    <tr>
      <td>100</td>
      <td>111</td>
      <td>7</td>
    </tr>
  </tbody>
</table>