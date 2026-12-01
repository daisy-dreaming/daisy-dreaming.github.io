---
layout: post
title: ME0 OptoHybrid Acceptance Testing | ALCT Teststand Upgrades
subtitle: Research & Development Engineer 1 | UCLA Physics & Astronomy Department
description: As a R&D Engineer 1 at UCLA in the Physics & Astronomy Department, I led the manufacturing and acceptance testing of over 1000 PCB's, that will be used in the ME0 Detector for the CMS Experiment at the Large Hadron Collider (LHC). Additionally, I developed two PCB's for updating the teststand for an older FPGA data board.
skills:
  - PCB Testing
  - PCB Design
  - Python Scripting
  - Electronics Tests
  - VHDL Firmware
  - Vivado
  - Raspberry Pi
  - Circuit Debugging
  - Micro-Soldering (repairs and assembly)
  - Testing & Shipping Protocols

main-image: /ucla_teststand.jpg
---

---

# Background
## CMS & ME0 Detector Overview


{% include figure.html images="cms_cross-section.png, me0_stack.png" height="400" caption="CMS ME0 Detector System Overview [pictures sourced from CMS documentation]" sub_captions="Cross-section of CMS, ME0 Detector Stack" height="300" %}

The ME0 detector is the most far forward of its class of Gas Electron Multipliers (GEM), meaning it is the closest detector to the beamline within the endcaps. Its addition is part of the LHC High Luminocity (LHC-HL) upgrades. One stack consists of six layers of GEM scintilators and electronic boards, and each endcap has 18 petals.

{% include figure.html images="gem_electron_microscope.png, gem_hole.png" height="400" caption="GEM Foil Architecture [pictures sourced from CMS documentation]" sub_captions="Scanning Electron Microscope (SEM) picture of GEM foil, Rendering of GEM foil hole" %}

A single GEM layer is a metal foil at High Voltage (HV) with microscopic perforations which concentrate the electric field. When a charged particle passes through the detector it ionizes the gas inside the chamber and the electrons produced by ionization travel through the holes and multiply due to the high E field. A typical GEM detector consists of a drift cathode (solid metal foil), three GEM foils at decreasing HV levels to move the electrons towards the Readout Board (nominally at GND) consisting of traces which pick up the signal through induction and are then amplified and read out as discrete channels by an Analog-to-Digital Converter (ADC).

{% include figure.html images="gem_stackup.png" height="300" caption="GEM Layer Stackup [picture sourced from CMS documentation]" %}

ME0 GEM Electronics Board (GEB)
{% include figure.html images="me0_geb.png" height=400 caption="Picture of GEM Electronics Board (GEB) with labels for various electronics modules" %}

The GEM Electronics Board (GEB) is a base plate PCB that provides interconnects for the ME0 OptoHybrid (OH) boards and VFAT ADC modules, and power from the bPOL DC-DC converters. The GEB is split into a Narrow and Wide panel, with each panel hosting 2 OH modules, 12 ADC modules, and 3 DC-DC modules (1.2VD, 1.2VA, and 2.5V).

## ME0 OptoHybrid (OH), aka ASIAGO (ASIC And Gigabit Optics)
{% include figure.html images="me0_oh_top.png, me0_oh_bottom.png" height=400 caption="ME0 OptoHybrid (OH)/ASIAGO Board" sub_captions="Top view of ME0 OH, Bottom view of ME0 OH. The VTRx+ is a small module that plugs into the OH" %}

The OH board provides readout interfaces for six frontend VFAT ADC modules. It has two lpGBT ASICs configured as main (M) and secondary (S) chips, and a VTRx+ optical transceiver module. The VTRx+ has two uplinks (one for each lpGBT chips), and one downlink. Each lpGBT chip takes data from three VFAT modules and serializes it to be sent to the backend via the two VTRx+ uplinks. The main lpGBT chip connects to the VTRx+ downlink, and sends data in serial to the secondary chip.

## ALCT




## Adding a hozontal line
---

## Starting a new line
leave two spaces "  " at the end or enter <br>

## Adding bold text
this is how you input **bold text**

## Adding italic text
Italicized text is the *cat's meow*.

## Adding ordered list
1. First item
2. Second item
3. Third item
4. Fourth item

## Adding unordered list
- First item
- Second item
- Third item
- Fourth item

## Adding code block
```ruby
def hello_world
  puts "Hello, World!"
end
```

```python
def start()
  print("time to start!")
```

```javascript
let x = 1;
if (x === 1) {
  let x = 2;
  console.log(x);
}
console.log(x);

```

## Adding external links
[Wikipedia](https://en.wikipedia.org)


## Adding block quote
> A blockquote would look great if you need to highlight something


## Adding table 

| Header 1 | Header 2 |
|----------|----------|
| Row 1, Col 1 | Row 1, Col 2 |
| Row 2, Col 1 | Row 2, Col 2 |

make sure to leave aline betwen the table and the header


