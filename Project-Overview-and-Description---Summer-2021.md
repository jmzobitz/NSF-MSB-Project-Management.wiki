In the summer of 2021 two undergraduate researchers will apply and analyze the flux gradient method to data collected from the [San Joaquin Experimental Range](https://www.neonscience.org/field-sites/sjer) in California.

# Site studied (SJER, JZ)

# Flux gradient method
The flux-gradient approach derives from the conservation of matter in one dimension (the depth from the surface _z_). When in steady-state for a given depth, the gradient of the flux _F_ equals the production from the soil. Fluxes are assumed to follow Fick’s law of diffusion: 

<a href="https://www.codecogs.com/eqnedit.php?latex=F&space;=&space;-&space;D_{S}&space;\cdot&space;\frac{dC}{dz}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?F&space;=&space;-&space;D_{S}&space;\cdot&space;\frac{dC}{dz}" title="F = - D_{S} \cdot \frac{dC}{dz}" /></a>

The diffusion coefficient D<sub>s</sub> is a function of soil physical properties, but can also vary temporally with changes in temperature, air pressure, and soil moisture. In addition to concentration profiles at a given depth, the diffusivity profile also needs to be determined. Different models for the diffusivity exist, but are generally parameterized by soil temperature, soil volumetric water content, atmospheric air pressure, and soil bulk density ([Millington and Shearer 1971](https://journals.lww.com/soilsci/Citation/1971/06000/DIFFUSION_IN_AGGREGATED_POROUS_MEDIA.7.aspx); [Moldrup et al. 1999](https://journals.lww.com/soilsci/Abstract/1999/02000/MODELING_DIFFUSION_AND_REACTION_IN_SOILS__VIII_.1.aspx)). All of these measurements are measured and available by NEON at the core terrestrial sites.

The gradient (dC/dz) is estimated from finite differences taken at different depths. The flux gradient method requires the diffusivity profile and the gradient at the soil surface, which can be limited by the soil gas sampling system. In practice, the surface flux can be extrapolated from flux calculations at different depths (see [Maier and Schack-Kirchner (2014)](https://linkinghub.elsevier.com/retrieve/pii/S0168192314000665) for a review of the flux-gradient method). 

# NEON data accessed (KO, LL)

* When you review the documentation for your NEON data product, provide a one paragraph summary of the data, along with the relative uncertainty.

**Pressure: **
**This document of data explains how pressure is measured with a digital barometer at a rate of 0.1Hz in order to calculate the one and thirty-minute averages of station pressure, pressure corrected to sea level, and pressure corrected to soil plot heights. The pressure is measured in units of kPa. The uncertainty is relative and associated with either individual pressure observations (measurement uncertainty) or mean pressure data products.**

**Volumetric water content:**
**This document of data is the explanation and process of converting sensor measurements using Sentek TriScan sensors at different depths to gather soil water content and water salinity. The sensors are set at multiple depths in all NEON soil plots and data is collected in one- and 30-minute time intervals for averages of soil water content and water salinity. Sensors collect data in percent units (𝜃%) for soil water content while water salinity is collected with a unitless volumetric ion content value (Si). The relative uncertainty is measurement uncertainty due to taking averages of 33 soil blocks and using the average as a constant value for calibration. **

**Temperature:**
**This document of data explains how soil temperature is measured by placing sensors at various depths throughout the soil in each soil plot. The sensors help provide one and thirty-minute averages of temperature. The temperature is measured in units of °C, and an equation is used to express temperature as a function of resistance (Ω). The uncertainty is relative and accounts for measurements of both the individual temp observations and time averaged mean measurements under non-controlled conditions.**

**CO2 at depth (concentration):**
**This document of data is the explanation and process of converting sensor measurements at different depths to gather soil CO2 concentration profiles. Three soil CO2 concentration sensors are set in each TIS soil plots at Neon Core and other terrestrial sites, which then has the sensors collect measurements at 10-second intervals and one- and 30- minute time intervals for averages of soil CO2. Sensor readings are converted to ppm from the unit μmol mol-1. The relative uncertainty is a combined measurement uncertainty, which comprises all the uncertainties of the input values: raw CO2, soil temperature, pressure at the soil surface, oxygen content, relative humidity, and calibration uncertainty. This uncertainty gives us a constant value of 0.007 unitless. **
