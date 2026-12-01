---
layout: post
title: ME0 OptoHybrid Acceptance Testing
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

### a) Cross-section of CMS, b) ME0 Detector Stack
{% include image-gallery.html images="cms_cross-section.png, me0_stack.png" height="300" %}

The ME0 detector is the most far forward of its class of Gas Electron Multipliers (GEM), meaning it is the closest detector to the beamline within the endcaps. Its addition is part of the LHC High Luminocity (LHC-HL) upgrades. One stack consists of six layers of GEM scintilators and electronic boards, and each endcap has 18 petals.

ME0 GEM Electronics Board (GEB)
{% include image-gallery.html images="me0_geb.png" height=400%}

The GEM Electronics Board (GEB) provides interconnects for the ME0 OptoHybrid (OH) boards and ADC modules (VFAT), and power from DC-DC converters (bPOL). The GEB is split into a Narrow and Wide panel, with each panel hosting 2 OH modules, 12 VFAT modules, and 3 bPOL DC-DC (1.2VD, 1.2VA, and 2.5V).

## ME0 OptoHybrid (OH), aka ASIAGO (ASIC And Gigabit Optics)
{% include image-gallery.html images="me0_oh_top.png, me0_oh_bottom.png" height=400%}

The OH board has two lpGBT ASIC chips, and a VTRx+ optical transceiver module. Each lpGBT chip takes data from three VFAT modules and serializes it to be sent to the backend via the VTRx+ uplinks.  The VTRx+ has two uplinks (one for each lpGBT chips), and one downlink. The lpGBT chips are configured as a main (M) and secondary (S). The main chip connects to the VTRx+ downlink, and sends data in serial to the secondary chip.

## Embedding youtube video
The second video has the autoplay on. copy and paste the 11-digit id found in the url link. <br>
*Example* : https://www.youtube.com/watch?v={**MhVw-MHGv4s**}&ab_channel=engineerguy
{% include youtube-video.html id="MhVw-MHGv4s" autoplay= "false"%}
{% include youtube-video.html id="XGC31lmdS6s" autoplay = "true" %}

you can also set up custom size by specifying the width (the aspect ratio has been set to 16/9). The default size is 560 pixels x 315 pixels.  

The width of the video below. Regardless of initial width, all the videos is responsive and will fit within the smaller screen.
{% include youtube-video.html id="tGCdLEQzde0" autoplay = "false" width= "900px" %}  

<br>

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


