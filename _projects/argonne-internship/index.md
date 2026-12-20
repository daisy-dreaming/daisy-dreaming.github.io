---
layout: post
title: Low-Pressure-Gradient Pneumatic Pump
subtitle: SULI Internship | Argonne National Laboratory
description: I designed a pneumatic pump that can operate at low pressure-gradients, using a thin-plastic bellows and a novel passive valve switching mechanism that carries out the actuation.
skills:
  - 3D Modeling
  - FreeCAD
  - CNC Machining
  - Arduino Nano

main-image: /pump_diagram_long.png
---

---

# Background

For my internship at Argonne Lab, I was working with Sanza Kazadi, who's startup was partnered with the lab. His company, Kazadi Enterprises had an existing "entro-chemical" system that he was developing to use for heat-pump applications, such as for AC, refrigeration, or heating. 

The entro-chemical system leverages properties of entropy and a difference in chemical potentials between concentrated, salt-water brine, and degassed, distilled water. When connected under a vacuum, the degassed water will boil and transfer heat along with water vapor to the brine side, in order to equalize the chemical potential. Both solutions must be degassed, as when the vacuum is pulled, any air still disolved in solution will then enter the atmosphere of the container and decrease the vacuum, or increase the air pressure.

## Entro-chemical Cell
A single entrochemical cell is a self-contained unit with the low and high concentration solutions, seperated by a thin, plastic wall, to allow for thermal conduction, and connected via PVC pipes to allow the water vapor to travel from the low to high concentration solution. In this configuration, shown below in the first diagram, the water vapor carries some latent heat with it, but this heat is then transferred back via conduction. By keeping the solutions at a constant temperature, it maximizes the rate of vapor flow rate, heat transfer, and potential pressure differential between the two solutions (specifically the partial pressure of each respective solution when it is isolated), for a single cell. Hypothetically, one could use additional cells under a more complex configuration, to raise the temperature of the low concentration side, and lower the temperature of the high concentration side, thus increasing the pressure gradients.

{% include figure.html images="entrochem_diagram.svg; entro-heatpump_diagram.svg" height="300" caption="Simplified diagrams of entro-chemical cell configurations. Not pictured here, are additional pipe connections to a vacuum pump, other cells, and insulated containers." sub_captions="Pressure-gradient generator; Heat pump chain configuration" %}

These cells are highly reconfigurable and can be chained together to amplify the effects. For example in the second diagram, the cells can be chained together to act as a heat pump by connecting the low concentration of one cell, to the high concentration, instead of connecting the pipes to its own adjacent solution within the same cell. A target insulated container can be connected at the either end to achieve the intended purpose of heating or cooling water.

