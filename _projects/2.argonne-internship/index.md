---
layout: post
title: Low-Pressure-Gradient Pneumatic Pump
subtitle: SULI Internship | Argonne National Laboratory | Fall 2023
description: I designed a pneumatic pump that can operate at low pressure-gradients, using a thin-plastic bellows and a novel passive valve switching mechanism that carries out the actuation.
skills:
  - 3D Modeling
  - FreeCAD
  - CNC Machining
  - Arduino Nano
  - Soldering
  - Power Electronics
  - Relays
  - Resistive Heating Wire

main-image: /pump_diagram_long.png
---

---

# Background

For my internship at Argonne Lab, I was working with Sanza Kazadi, who's startup was partnered with the lab. His company, Kazadi Enterprises had an existing "entro-chemical" system that he was developing to use for heat-pump applications, such as for AC, refrigeration, or heating. 

The entro-chemical system leverages properties of entropy and a difference in chemical potentials between concentrated, salt-water brine, and degassed, distilled water. When connected under a vacuum, the degassed water will boil and transfer heat along with water vapor to the brine side, in order to equalize the chemical potential. Both solutions must be degassed, as when the vacuum is pulled, any air still disolved in solution will then enter the atmosphere of the container and decrease the vacuum, or increase the air pressure.

## Entro-chemical Cell

A single entrochemical cell is a self-contained unit with the low and high concentration solutions, seperated by a thin, plastic wall, to allow for thermal conduction, and connected via PVC pipes to allow the water vapor to travel from the low to high concentration solution. In this configuration, shown below in the first diagram, the water vapor carries some latent heat with it, but this heat is then transferred back via conduction. By keeping the solutions at a constant temperature, it maximizes the rate of vapor flow rate, heat transfer, and potential pressure differential between the two solutions (specifically the partial pressure of each respective solution when it is isolated), for a single cell. Hypothetically, one could use additional cells under a more complex configuration, to raise the temperature of the low concentration side, and lower the temperature of the high concentration side, thus increasing the pressure gradients.

{% include figure.html images="entrochem_diagram.svg; entro-heatpump_diagram.svg" height=300 caption="Simplified diagrams of entro-chemical cell configurations. Not pictured here, are additional pipe connections to a vacuum pump, other cells, and insulated containers." sub_captions="Pressure-gradient generator; Heat pump chain configuration" %}

These cells are highly reconfigurable and can be chained together to amplify the effects. For example in the second diagram, the cells can be chained together to act as a heat pump by connecting the low concentration of one cell, to the high concentration, instead of connecting the pipes to its own adjacent solution within the same cell. A target insulated container can be connected at the either end to achieve the intended purpose of heating or cooling water.

# Pneumatic Pump

The main project goal of my internship was to find a way to extract some energy back from the system in order to increase efficiency, or find another use-case for the technology, that would allow for extracting energy from environmental heat. The proposed design was a pneumatic pump that uses a thin plastic bellows and a valve system to open and close the airways to the two solution sides. By switching between the two sides, the low concentration side inflates the bellows from boiling, and then the high concentration side deflates it by absorbing the water vapor. My task was to design a passive mechanism to automatically control toggling the valves. In addition, I improved the manufacturing technique for making the thin plastic bellows, allowing for increasing the area and volume, thus increasing the capacity for doing work.

{% include figure.html images="pump_diagram.png" height=400 caption="Diagram of pnsumatic pump design" %}

## Bellows & Custom Impulse Sealer

The previous design had a much smaller bellows, with a much more tedious and inconsistent manufacturing method. To generate enough force to power the switching mechanism, we needed to increase the area of the bellows.

{% include figure.html images="bellows.jpg" height=400 caption="Picture of bellows. New bellows is on the top, and old bellows is on the bottom." %}

In order to manufacture the bellows, I designed a custom impulse sealer, that can melt layers of thin plastic together in custom wire ring shapes. The bellows are manufactured by alternating between a smaller and larger concentric rings.

{% include figure.html images="impulse_top.jpg; impulse_wire_plate.jpg; impulse_bottom_plate.jpg" height=300 caption="Pictures of custum impulse sealer" sub_captions="Manual press stand, and circuitry wiring; Top wire plate; Bottom insulating silicone plate" %}

The impulse sealer is mounted on a manual drill press type stand, with a mix of hard-wired circuitry and alligator clips to easily switch between the two ring sizes. The circuitry is low-voltage so there is minimal danger of electrocution, but care was taken to mitigate burn and fire risks. The circuit uses a 555-timer, a relay, and power resistors for current limiting, to achieve the optimal melting temperature and time for the plastic. Insulating tape, and silicone mats were used as insulation.

## Valve Mechanism
The switching mechanism can be seen in the bottom section of Figure 2, which consists of a lever arm with two silicone-filled plugs that hang down from each side. The plugs each have a ferromagnetic screw through the center that aligns with the intake/outake pipes and is attracted to the disk magnets on the outside of the pipes. One side of the lever arm has a relatively weak spring that connects to the top of the bellows, such that when the bellows reach their maximum height the lever arm will switch, opening the outake pipe, and closing the intake, thus allowing the bellows to deflate and return to the original position. The weight of the plate at the top of the bellows, connected via the spring, pushes the lever arm back to its original position when it reaches the bottom, thus resetting the pump to its original state with the intake open, and outake closed. The mechanism could have used more fine-tuning, but still worked as a proof-of-concept prototype, as shown in the video below.

{% include video-figure.html images="pump_demo.png" videos="demo_vid.MOV" height=400 caption="Video demo of pump prototype" %}

