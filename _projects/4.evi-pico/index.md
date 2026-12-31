---
layout: post
title: Raspberry Pi Pico-Based Electronic Valve Instrument (EVI) MIDI Controller
subtitle: Personal Project | Summer 2025 - Present
description: This is a project I've been working on in my free time, designing and building an EVI, which is essentially an electronic trumpet that can be used similarly to how a keyboard would work. I am designing all the PCBs and 3D printed parts.
skills:
  - Raspberry Pi Pico
  - Breadboarding
  - C Embedded Programming
  - I2C
  - Capacitive Sensors
  - Pressure Sensors
  - Rotary Encoders
  - PCB Design
  - KiCad
  - 3D Modeling
  - FreeCAD
  - 3D Printing

main-image: /octave_canister_long.png
---

---

# Background

An Electronic Valve Instrument (EVI) is a MIDI controller or music synth that mimics how a physical valve/brass instrument, such as a trumpet, would play. I am basing my design upon the original Steiner EVI, which is well documented [here](https://www.patchmanmusic.com/NyleMIDIEVI.html), as well as the newer [NuEVI](https://berglundinstruments.com/nuevi-trumpet-horn-tuba-fingering-instrument/), and similarly, my EVI will be a USB MIDI controller with no sound synthesis, and eventually bluetooth capabilities. However, I am designing my EVI entirely from scratch, particularly all 3D printed parts and PCBs, and I am using previous designs by others solely as inspiration. Notably, my design for the "octave canister" diverges from previous designs, by using an optical rotary encoder instead of the typical metal rollers, controlled by the thumb position, used in previous EVIs. I am also writing my own [codebase](https://github.com/daisy-dreaming/evi-pico) in C for a Raspberry Pi Pico microcontroller, which takes the inputs, translates to MIDI data, and sends the data over USB or via low-power bluetooth. The EVI will also include (but not limited to) capacitive touch pads for the keys, breath and bite sensors for volume and timbre control, and an LCD screen with a menu for adjusting settings.

# Octave Canister
The octave canister is a small cylinder at the back of the instrument that can rotate (constrained to a set range) to select between 8 octaves. The cylinder houses two aligned PCBs, outlined below, and an optical filter to encode Gray Code binary digits. Additionally, a capacitive touch sensor is also featured as a fourth "valve" key (lowers by a perfect fourth).

## PCBs
The first PCB has four photo-transistors that connect to a shift register (4 parallel bits in - 1 serial out) for sending data upstream to the RPi Pico. The least significant bit is manually switched between the photo-transistor or the capacitive touch sensor. The second PCB just has 4 LEDs that must be aligned with the 4 photo-transistors. Both PCBs are manufactured as a single board that can be snapped in half.

{% include figure.html images="pcb_angle.png; pcb_top.png; pcb_bottom.png" height=200 caption="3D renderings of PCBs" sub_captions="Side-angle view; Top view; Bottom view" %}

## 3D Printed Parts

To encode the bits, a physical filter is placed between the two PCBs, such that rotating it relative to the PCBs selects a specific bit combination. The top and bottom caps have PCB standoffs built into the part, and a center axle locks the two caps together to align the PCBs. The filter snaps into the cylinder which rotates freely about the central axle. A metal contact with a cover, slides into the top cap, and connects via a metal screw contact attached to a wire on the inside of the canister, which is soldered to the top PCB's touch sensor pad. All the parts use snap-fit connections to either lock in place or snap together but allow free rotation, such as the cylinder. 

{% include figure.html images="octave_canister.png; filter.png" height=300 caption="3D renderings of housing parts" sub_captions="Exploded view of all octave canister parts; Gray code optical filter" %}

To ensure proper switching of the filter, a normal ascending binary encoding would not be precise enough since multiple bits could change at slightly different times producing "glitchy" octave jumps. To correct for this, I used a Gray Code binary encoding that only allows one bit to change off-on at a time. The bits are then interpreted by the RPi and essentially de-encrypted to get the actual octave number (0 - 7). There is a setting to tell the program whether the touch key is connected, or if the additional rotary encoder bit should be used, since the Gray code would have an ascending bit sequence of ```0110```, instead of ```1010```.

## Gray Code - Octave Encoding Table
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